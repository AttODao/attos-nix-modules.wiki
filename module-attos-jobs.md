# attos-jobs

他のhostがこのhostで動かしている作業を、このhostの利用者が確かめて止めるためのmodule。対象はheavy job（`heavy run`で送られた評価・test）、Forgejo ActionsのjobのDocker container、remote login session（SSH、Hermes Bot Screen、SSH切断後に残ったprocess）と、指定したsystem unit（Strataのmodel等）。scopeはNixOS、`noctalia.enable`でHMのNoctalia設定にも入る。package実装は`packages/README.md`の`attos-jobs`を参照。

## option

| option | 型 | 既定 | 説明 |
| --- | --- | --- | --- |
| `modules.attos-jobs.enable` | bool | false | `attos-jobs` command、`attos-jobs-agent.service`、`/etc/attos-jobs/config.json`を入れる |
| `modules.attos-jobs.socketGroup` | null / 非空文字列 | null | 有効時必須。停止・受付停止を許す利用側の既存group（`/run/attos-jobs/control.sock`は0660）。一覧はgroup不要 |
| `modules.attos-jobs.units` | list of string | `[]` | 稼働中なら一覧に出し、停止できるsystem unit。strata moduleがmodel unitを足す |
| `modules.attos-jobs.pauseUnits` | list of string | Forgejo runnerが有効なら`[ "forgejo-runner-default.service" ]` | `pause`で止め、`resume`で起動するunit |
| `modules.attos-jobs.originNames` | attrs of string | `{}` | remote addressの表示名（例`{ "10.252.0.1" = "attofort"; }`） |
| `modules.attos-jobs.noctalia.enable` | bool | false | Noctaliaのbar widgetとpanelを入れる。`modules.noctalia`が必要 |

## 使い方

```sh
attos-jobs list                 # 一覧（ID・送信元・経過時間・メモリ・状態・内容）
attos-jobs list --json
attos-jobs stop heavy:37006     # IDを指定して停止
attos-jobs stop --all
attos-jobs pause                # 新しいheavy jobを断り、CI runnerを止める
attos-jobs resume
attos-jobs leave                # shutdown待ちの間に、local sessionを今すぐ終える
```

- 停止の仕方: heavyはjobのscope（`systemd-run --scope`）とheavy processへSIGTERMを送り、10秒で終わらなければ`cgroup.kill`する。送った側の`heavy run`は143（SIGTERM）か137で終わる。CIは`docker stop -t 10`で、runnerはjobを失敗として報告する。sessionは`loginctl terminate-session`。ただしSSH切断後に残ったprocessだけのsession（`State=closing`）はlogindが切断時に停止処理を済ませているため`terminate-session`が成功を返しても何も止めないので、そのsessionのscope（`session-<ID>.scope`）を`systemctl stop`する。unitは`systemctl stop`。
- 一覧から外すもの: heavyを含むsession（heavyの項目に含める）、15秒未満の短いremote session（`ssh host heavy status`等の確認）、local session。
- `pause`は`/run/attos-jobs/paused`と`/run/heavy/paused`を置き、`pauseUnits`を止める。heavyは新しいjobを75で断り、`heavy status --json`も75で終わるので、送る側の`heavy run --auto`は次のremoteかlocalへ回る。Forgejo runnerを止めると実行中のCI jobは中断され、新しいjobは他のrunnerが拾う。実行中のheavy jobは止めない（要るなら`stop`）。どちらも`/run`にあるので、rebootで解除される。agentの再起動（switch）では残る。

## Noctalia

`noctalia.enable`は、Noctaliaのpath source `attos`（Nix storeのplugin directory）にplugin `attos/jobs`を置き、barの右端（`end`の先頭）に`attos_jobs` widgetを足す。Noctaliaは`plugins.source`を明示すると既定のsource一覧を置き換えるので、`official`・`community`も同じ値で並べる。

- widget: 常に表示する。作業が無ければ薄いserver glyph、あれば件数とglyph（受付停止中は一時停止のglyph、shutdown待ちは赤）、agentの状態が読めなければ赤い`server-off`。tooltipに各項目。clickでpanel。
- panel: 項目ごとの「停止」（2回押しで実行）、「全部止める」、「受付を停止／再開」。
- shutdown: 電源オフ・再起動がremote作業を待ち始めると、pluginのserviceがpanelを開き、「全部止めて電源オフ」（`stop --all`）と「終わるまで待つ（今すぐログアウト）」（`leave`）を出す。local sessionが終わるまでの猶予は`modules.shutdown-hold.localSessionGrace`で決める。ログイン直後の20秒はpanelを自動では開かない（再ログインでshutdown-holdが待ちを取り消す間に出さないため）。
- pluginはstatus file（`/run/attos-jobs/status.json`）を数秒ごとに読むだけで、操作のときだけ`attos-jobs`を実行する。path sourceのpluginはNoctaliaの起動時に読み込まれるので、初回の適用後はNoctaliaの再起動（再ログイン）が要る。

## 動作

- `attos-jobs-agent.service`（root）が5秒ごとに、procfs（`heavy run`のprocessと`/run/heavy/owner`）、`loginctl`、`docker ps`（名前が`FORGEJO-ACTIONS-TASK-`・`GITEA-ACTIONS-TASK-`で始まるもの）、`systemctl show`（`units`）を読み、各scopeの`memory.current`と`PreparingForShutdown`を添えて`/run/attos-jobs/status.json`（0644）へ書く。
- `stop`・`pause`・`resume`・`leave`はsocketで受け、要求者をSO_PEERCREDでjournalへ記録する。`stop`のIDはその場で集め直した一覧と照合し、clientから受けた値でprocessやunitを選ばない。`leave`はshutdownが要求されているときだけ受け付ける。
- 権限: socketのgroupに入れたuserはroot相当の範囲（他userのprocess・Docker container・system unitの停止）を、この用途に限って使える。groupの追加は再ログインまで効かない。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/attos-jobs/default.nix): option。
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/attos-jobs/nixos.nix): agentの設定・service、Noctalia plugin directory。
- [noctalia/jobs](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/attos-jobs/noctalia/jobs): plugin（widget・panel・service）。
- [packages/by-name/at/attos-jobs](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/at/attos-jobs): agent・CLI。
