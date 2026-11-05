# heavy

メモリを多く使う処理（評価・build・test）を、hostごとに1本ずつ、メモリ上限付きで実行する。届けば大きいhost（remotes）へ作業dirを写して実行する。scopeはNixOSのみ、依存なし。package実装は`packages/README.md`の`heavy`を参照。

## option

| option | 型 | 既定 | 説明 |
| --- | --- | --- | --- |
| `modules.heavy.enable` | bool | false | `heavy` commandと`/etc/heavy/config.json`、`/run/heavy/{lock,owner}`（0666）を入れる。`/run/heavy/paused`（[attos-jobs](module-attos-jobs)の`pause`が置く）があればjobを受け付けない |
| `modules.heavy.memoryHigh` | `[0-9]+[KMGT]?\|infinity` | `4G` | local実行のscopeのMemoryHigh |
| `modules.heavy.memoryMax` | 同上 | `6G` | local実行のscopeのMemoryMax |
| `modules.heavy.remotes` | list of `{ name; ssh; }` | `[]` | `--auto`で順に試すhost。最初に届いたhostで実行する。remote側にもmoduleが要る |

## 使い方

```sh
heavy run -- nix flake check --no-build 'path:.'   # 届けばremote、届かなければlocal
heavy run --local -- nix build .#foo               # 成果物が手元に要るとき
HEAVY_HOST=local heavy run -- cargo test
heavy hosts                                         # 各hostの空きメモリと実行中の処理
```

- local実行: host共通のlockを待ち（`--no-wait`なら終了75）、自分の`oom_score_adj`を1000にしてから`systemd-run [--user] --scope -p MemoryHigh -p MemoryMax`で実行する。メモリが尽きたとき、kernelはdbus・user managerより先にこの処理を止める。
- remote実行: `.git`・`target`・`result`・`node_modules`・`.direnv`・`.devenv`を除いて`~/.cache/heavy/<送信元host>/<path>`へ写し、そこで`heavy run --local`する。成果物はremoteに残る。
- 受付停止: `/run/heavy/paused`があるhostでは`heavy run --local`がlock待ちの後も含めて75で終わり、`heavy status --json`も75で終わる。そのため送る側の`--auto`はそのhostを飛ばし、次のremoteかlocalで実行する。`heavy status`・`heavy hosts`は`paused (<理由>)`と表示する。
- 実行中のjobは、受け側hostの[attos-jobs](module-attos-jobs)で一覧・停止できる。停止されたjobは送った側で143（SIGTERM）か137で終わる。
- 終了コード: 処理のもの（signalは128+N）、2は使い方の誤り、75はlock保持中または受付停止中、255はSSHの失敗。

## 注意

- SSHは呼び出したuserの設定・鍵を使う。鍵の無いuserでは`--auto`がlocalへ戻る。
- nix-daemonが行うbuild自体はdaemonのcgroupで動くので、scopeの上限はclient側（評価）にだけ効く。daemon側の上限は利用側で`systemd.services.nix-daemon.serviceConfig`に置く。
