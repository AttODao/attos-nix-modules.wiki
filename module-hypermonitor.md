# HyperMonitor

ホスト・公開サービス・Forgejo/GitHub・AttOsHoYoDashboard・Hermes の状態をまとめて表示し、許可したサービス操作を行う dashboard（server と Web UI）です。公開サービス種類 `hypermonitor` として、`modules.public-services."<FQDN>".hypermonitor` で配備します。

**Scope:** NixOS のみ。Home Manager 設定はなく、Docker は使いません。

公開名と gateway の設定は[公開サービス](module-public-services)を参照してください。ふつうは `private = true` にして VPN からだけ使います。

## Package

Forgejo release（tag `server-vX.Y.Z`）の x86_64 Linux 向け static musl tarball を `attopkgs.hypermonitor` として使います（`bin/hypermonitor` と `share/hypermonitor/ui`）。
- version・取得URL・hash は `packages/by-name/hy/hypermonitor/package.nix` にあります。`update-packages` が release を更新します。
- source の build・test・release は [HyperMonitor repo](https://git.attodao.cc/AttODao/HyperMonitor) の CI で行います。設定の形と画面の仕様は、その repo の `docs/design.md` にあります。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-options:end -->

生成されるもの:
- `config.toml`（HyperMonitor の設定）を option から生成し、build 時に `hypermonitor check-config` で検証します。同じファイルを `/etc/hypermonitor/config.toml` にも置きます（`passwd` で使います）。
- `[[services]]` は registry から生成します（下の「サービス一覧」）。HyperMonitor の repo を変えずに、registry の追加・削除だけでサービスが増減します。
- unit `hypermonitor.service`：専用の system user `hypermonitor`、`StateDirectory`（0700、既定 `/var/lib/hypermonitor`）、hardening（`ProtectSystem=strict` など）。同じホストに attos-deck-agent があれば、その socket group に入ります。
- token などの秘密は path だけを option に書き、`LoadCredential` で渡します（`/run/credentials/hypermonitor.service/<名前>`）。値は Nix store に入りません。

パスワード: 配備したホストで次を実行します（初回は state directory を作るため、サービスを1回起動してから）。

```sh
sudo hypermonitor passwd --config /etc/hypermonitor/config.toml
```

## サービス一覧と agent の許可リスト

サービスの一覧は [公開サービス](module-public-services) の `modules.service-catalog` が作ります。
- 各サービス種類の module が `catalog.nix` に1か所だけ宣言します（題名・アイコンの種類・systemd unit・許可する操作 start／stop／restart・probe・variant）。Strata は `models` ごとの unit を variant にします。
- registry にない基盤の unit（Traefik など）は `modules.service-catalog.extraTargets` で足します。
- 同じ宣言から、サービスを所有するホストの attos-deck-agent の `units.<unit>.allow`（`status` と許可した操作）も生成します（`modules.service-catalog.agentAllow`、既定 true）。
- 評価 test `checks.service-catalog` が、registry に1件足すと `[[services]]` と allow が1つずつ増えることを確かめます。

## 遠隔の agent と SSH 鍵

- 他のホストの操作は、attos-deck と同じ `attos-deck` SSH account（鍵に `restrict,command="…attos-deck-agent ssh"`）を使います。
- サービスは初回起動時に `<state directory>/ssh/id_ed25519` を作り、起動のたびに公開鍵を `journalctl -u hypermonitor` に `hypermonitor SSH public key: …` として出します。
- 利用側は、その公開鍵を各 agent ホストの `attos-deck` account の `authorizedKeys` に、attos-deck の鍵の隣に足します。state directory を消したときだけやり直します。

## 利用側が用意するもの

- registry の項目（`host`・`private`・`backendUrl = "http://127.0.0.1:<port>"`）と、所有ホストの `hosts`・`agents`・情報源（`prometheusUrl`・`forgejo`・`github`・`ahd`・`hermes`）。
- 各ホストの host-report を公開すると、再起動の要否・Incus guest・動いている設定の revision（`flake` の `main` との差）が出ます。
- Forgejo・GitHub の token に通知の scope が無いと、通知の数だけが不明になります（他は表示します）。
