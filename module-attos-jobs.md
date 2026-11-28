# attos-jobs

他のhostがこのhostで動かしている作業を、このhostの利用者が確かめて止めるためのmodule。対象はheavy job（`heavy run`で送られた評価・test）、Forgejo ActionsのjobのDocker container、remote login session（SSH、Hermes Bot Screen、SSH切断後に残ったprocess）と、指定したsystem unit（Strataのmodel等）。scopeはNixOS、`noctalia.enable`でHMのNoctalia設定にも入る。package実装は`packages/README.md`の`attos-jobs`を参照。

## option

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.attos-jobs.enable` | boolean | `false` | Whether to enable attos-jobs, a root agent and CLI that list and stop the work other hosts run here (heavy jobs, Forgejo Actions job containers, remote login sessions, selected units). |
| `modules.attos-jobs.noctalia.enable` | boolean | `false` | Whether to enable the attos-jobs Noctalia bar widget and panel (needs modules.noctalia); the panel also opens when a shutdown waits for remote work. |
| `modules.attos-jobs.originNames` | attribute set of non-empty string | `{ }` | Display names for the remote addresses of login sessions. |
| `modules.attos-jobs.pauseUnits` | list of non-empty string | `lib.optional config.modules.forgejo-actions-runner.enable "forgejo-runner-default.service"` | Units stopped by `attos-jobs pause` and started by `resume`, so this host takes no new jobs. Stopping the Forgejo runner cancels the CI job it is running; another runner picks up new jobs. |
| `modules.attos-jobs.socketGroup` | null or non-empty string | `null` | Existing consumer group whose members may stop items, pause and resume through /run/attos-jobs/control.sock; required when enabled. Listing needs no group: the status file is world-readable. |
| `modules.attos-jobs.units` | list of non-empty string | `[ ]` | System units shown (while active) and stoppable as remote work. The strata module adds its model units. |

<!-- attos-options:end -->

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

- `attos-jobs-agent.service`（root）が5秒ごとに、procfs（`heavy run`のprocessと`/run/heavy/owner`）、`loginctl`、`docker ps`（名前が`FORGEJO-ACTIONS-TASK-`・`GITEA-ACTIONS-TASK-`で始まるもの）、`systemctl show`（`units`）を読み、各scopeの`memory.current`と`PreparingForShutdown`を添えて`/run/attos-jobs/status.json`（0644）へ書く。0.2.0から`localSessions`にclosingでないローカルのuser session（seat・tty・type・desktop・開始時刻）も入る。作業ではないので停止の対象ではなく、[HyperMonitor power](module-hypermonitor-power)のようにホストを止める側が「人がいる」と判断するのに使う。
- `stop`・`pause`・`resume`・`leave`はsocketで受け、要求者をSO_PEERCREDでjournalへ記録する。`stop`のIDはその場で集め直した一覧と照合し、clientから受けた値でprocessやunitを選ばない。`leave`はshutdownが要求されているときだけ受け付ける。
- 権限: socketのgroupに入れたuserはroot相当の範囲（他userのprocess・Docker container・system unitの停止）を、この用途に限って使える。groupの追加は再ログインまで効かない。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/attos-jobs/default.nix): option。
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/attos-jobs/nixos.nix): agentの設定・service、Noctalia plugin directory。
- [noctalia/jobs](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/attos-jobs/noctalia/jobs): plugin（widget・panel・service）。
- [packages/by-name/at/attos-jobs](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/at/attos-jobs): agent・CLI。
