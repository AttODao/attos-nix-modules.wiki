# heavy

メモリを多く使う処理（評価・build・test）を、hostごとに1本ずつ、メモリ上限付きで実行する。届けば大きいhost（remotes）へ作業dirを写して実行する。scopeはNixOSのみ、依存なし。package実装は`packages/README.md`の`heavy`を参照。

## option

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.heavy.enable` | boolean | `false` | Whether to enable the heavy command: per-host serialization and memory limits for heavy jobs, with dispatch to a larger host. |
| `modules.heavy.memoryHigh` | string matching the pattern [0-9]+[KMGT]?\|infinity | `"4G"` | MemoryHigh of the scope that runs a local heavy job. |
| `modules.heavy.memoryMax` | string matching the pattern [0-9]+[KMGT]?\|infinity | `"6G"` | MemoryMax of the scope that runs a local heavy job. |
| `modules.heavy.pruneAfterDays` | unsigned integer, meaning &gt;=0 | `14` | Days after which a copy that clients unpacked into `~/.cache/heavy/<client host>/` on this host for a remote run is deleted, counted from the last run that used it (the copy directory's ctime; every remote run replaces the copy). A daily user timer (`heavy-prune.timer`, every user with a `~/.cache/heavy`) runs `heavy prune`, which keeps the copy of the job running at that moment; it is also the default of `heavy prune --days`. `0` disables the timer and the default.  |
| `modules.heavy.remotes.*.name` | string matching the pattern [a-z0-9][a-z0-9-]* | — | Name used by --remote and HEAVY_HOST. |
| `modules.heavy.remotes.*.ssh` | non-empty string | — | SSH destination; the calling user's SSH configuration and keys are used. |

<!-- attos-options:end -->

## 使い方

```sh
heavy run -- nix flake check --no-build 'path:.'   # 届けばremote、届かなければlocal
heavy run --local -- nix build .#foo               # 成果物が手元に要るとき
HEAVY_HOST=local heavy run -- cargo test
heavy hosts                                         # 各hostの空きメモリと実行中の処理
```

- local実行: host共通のlockを待ち（`--no-wait`なら終了75）、自分の`oom_score_adj`を1000にしてから`systemd-run [--user] --scope -p MemoryHigh -p MemoryMax`で実行する。メモリが尽きたとき、kernelはdbus・user managerより先にこの処理を止める。
- remote実行: `.git`・`target`・`result`・`node_modules`・`.direnv`・`.devenv`を除いて`~/.cache/heavy/<送信元host>/<path>`へ写し、そこで`heavy run --local`する。写しはrunごとに消して作り直すので、成果物は同じdirからの次のrunまでremoteに残る。
- 写しの掃除: 受け側では日次のuser timer `heavy-prune.timer`（`~/.cache/heavy`があるuserだけ、`Persistent=true`、Nice 19・IO idle）が`heavy prune`を実行し、`pruneAfterDays`日（既定14）どのrunにも使われなかった写しを消す。最後の利用は写しのdirのctimeで見る（tarがmtimeを送信元の値に戻すため）。lock保持中のjobの写しは残し、symlinkは辿らない。`heavy prune -n`で消える対象を一覧でき、`--days N`で日数を変えられる。`pruneAfterDays = 0`でtimerを止める。SSHだけで入るuser（hermes）はlingerしないので、timerはそのuserがloginしている間に動き、溜まった実行は次のloginで取り戻す。
- 受付停止: `/run/heavy/paused`があるhostでは`heavy run --local`がlock待ちの後も含めて75で終わり、`heavy status --json`も75で終わる。そのため送る側の`--auto`はそのhostを飛ばし、次のremoteかlocalで実行する。`heavy status`・`heavy hosts`は`paused (<理由>)`と表示する。
- 実行中のjobは、受け側hostの[attos-jobs](module-attos-jobs)で一覧・停止できる。停止されたjobは送った側で143（SIGTERM）か137で終わる。
- 終了コード: 処理のもの（signalは128+N）、2は使い方の誤り、75はlock保持中または受付停止中、255はSSHの失敗。

## 注意

- SSHは呼び出したuserの設定・鍵を使う。鍵の無いuserでは`--auto`がlocalへ戻る。
- nix-daemonが行うbuild自体はdaemonのcgroupで動くので、scopeの上限はclient側（評価）にだけ効く。daemon側の上限は利用側で`systemd.services.nix-daemon.serviceConfig`に置く。
