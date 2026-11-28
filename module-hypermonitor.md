# HyperMonitor

ホスト・公開サービス・Forgejo/GitHub・AttOsHoYoDashboard・Hermes の状態をまとめて表示し、許可したサービス操作を行う dashboard（server と Web UI）です。公開サービス種類 `hypermonitor` として、`modules.public-services."<FQDN>".hypermonitor` で配備します（同じ option を持つ単独入口 `modules.hypermonitor` もあります。条件は[localhost単独利用](module-public-services#localhost単独利用)参照）。

**Scope:** NixOS のみ。Home Manager 設定はなく、Docker は使いません。

公開名と gateway の設定は[公開サービス](module-public-services)を参照してください。ふつうは `private = true` にして VPN からだけ使います。

## Package

Forgejo release（tag `server-vX.Y.Z`）の x86_64 Linux 向け static musl tarball を `attopkgs.hypermonitor` として使います（`bin/hypermonitor` と `share/hypermonitor/ui`）。
- version・取得URL・hash は `packages/by-name/hy/hypermonitor/package.nix` にあります。`update-packages` が release を更新します。
- source の build・test・release は [HyperMonitor repo](https://git.attodao.cc/AttODao/HyperMonitor) の CI で行います。設定の形と画面の仕様は、その repo の `docs/design.md` にあります。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.hypermonitor.agents.<name>.socket` | null or string | `null` | attos-deck-agent unix socket on the dashboard host itself. |
| `modules.hypermonitor.agents.<name>.ssh` | null or string matching the pattern [A-Za-z0-9_.-]+@[^[:space:]-][^[:space:]]* | `null` | user@address of the SSH account whose key is forced to `attos-deck-agent ssh` on another host. The dashboard's own key is generated in the state directory at first start and logged by the unit. |
| `modules.hypermonitor.ahd.tokenFile` | null or string | `null` | Runtime file with an AHD API token (scope run), passed with LoadCredential; null shows only the unauthenticated health. |
| `modules.hypermonitor.ahd.url` | string matching the pattern https?://[^[:space:]]+ | — | AttOsHoYoDashboard base URL. |
| `modules.hypermonitor.briefRetentionDays` | null or (positive integer, meaning &gt;0) | `null` | Days the ingested morning Briefs are kept; null keeps the server default (365). |
| `modules.hypermonitor.enable` | boolean | `false` | Whether to enable HyperMonitor dashboard (server and web UI). |
| `modules.hypermonitor.forgejo.owners` | list of non-empty string | `[ ]` | Users or organisations whose repositories are listed. |
| `modules.hypermonitor.forgejo.tokenFile` | null or string | `null` | Runtime token file passed with LoadCredential (never copied into the Nix store); null queries anonymously. |
| `modules.hypermonitor.forgejo.url` | string matching the pattern https?://[^[:space:]]+ | — | Forgejo base URL. |
| `modules.hypermonitor.forgejo.user` | non-empty string | — | User whose contributions, review requests and notifications are counted. |
| `modules.hypermonitor.github.publicOnly` | boolean | `true` | Only public repositories (results, notifications and CI of private ones are dropped). |
| `modules.hypermonitor.github.tokenFile` | null or string | `null` | Runtime token file passed with LoadCredential (never copied into the Nix store); null queries anonymously. |
| `modules.hypermonitor.github.user` | non-empty string | — | GitHub user or organisation. |
| `modules.hypermonitor.hermes.url` | string matching the pattern https?://[^[:space:]]+ | — | Hermes dashboard base URL (GET /api/status without authentication). |
| `modules.hypermonitor.hostname` | string matching the pattern [a-zA-Z0-9]([a-zA-Z0-9.-]*[a-zA-Z0-9])? | `"localhost"` | Hostname advertised by the standalone service; does not register DNS or a proxy route. |
| `modules.hypermonitor.hosts.*.agent` | null or string matching the pattern [A-Za-z0-9][A-Za-z0-9_.-]* | `null` | Agent (key of `agents`) for the host's units and power operations; null uses the agent of the same name when it exists. |
| `modules.hypermonitor.hosts.*.flake` | null or string matching the pattern [A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+ | `null` | owner/repo on the `forgejo` instance whose `main` the host's deployed configuration revision (from its report) is compared with. |
| `modules.hypermonitor.hosts.*.gpu` | boolean | `false` | Show the GPU metrics of the host. |
| `modules.hypermonitor.hosts.*.jobs` | null or string matching the pattern https?://[^[:space:]]+ | `null` | URL of the host's attos-jobs status (`modules.hypermonitor-power.publishJobs`): suspend and poweroff are refused while it lists work or a local login, or cannot be read. |
| `modules.hypermonitor.hosts.*.name` | string matching the pattern [A-Za-z0-9][A-Za-z0-9_.-]* | — | Host name as the dashboard shows it; Prometheus series carry it as the `host` label. |
| `modules.hypermonitor.hosts.*.optional` | boolean | `false` | A stopped host is shown as asleep instead of down (machines that are switched off on purpose). |
| `modules.hypermonitor.hosts.*.poweroffUnit` | null or string matching the pattern [A-Za-z0-9@_.:-]+\.service | `null` | Unit the host's agent starts to power the host off (`modules.hypermonitor-power` provides `hypermonitor-poweroff.service`). Needs `jobs`. |
| `modules.hypermonitor.hosts.*.report` | null or string matching the pattern https?://[^[:space:]]+ | `null` | URL of the host's host-report JSON (reboot required, Incus guests, deployed revision); null for none. |
| `modules.hypermonitor.hosts.*.suspendUnit` | null or string matching the pattern [A-Za-z0-9@_.:-]+\.service | `null` | Unit the host's agent starts to suspend the host (`modules.hypermonitor-power` on that host provides `hypermonitor-suspend.service`). Needs `jobs`. |
| `modules.hypermonitor.hosts.*.wol.broadcast` | string matching the pattern [^[:space:]]+:[0-9]+ | — | Broadcast address:port the dashboard host sends the packet to. |
| `modules.hypermonitor.hosts.*.wol.mac` | string matching the pattern ([0-9a-fA-F]{2}:){5}[0-9a-fA-F]{2} | — | MAC address for the Wake-on-LAN magic packet. |
| `modules.hypermonitor.ingestInterface` | null or non-empty string | `null` | Interface the bridges come in on: opens `ingestListen` in the nftables firewall for `ingestPeers` on it only; null opens nothing. |
| `modules.hypermonitor.ingestListen` | null or string matching the pattern [^[:space:]]+:[0-9]+ | `null` | address:port of the bridge-only listener (Hermes bridge); null for none. |
| `modules.hypermonitor.ingestPeers` | list of string matching the pattern [0-9a-fA-F.:]+ | `[ ]` | IP addresses of the bridges (modules.hypermonitor-bridge) that may call `ingestListen`; the server answers every other peer with 403. |
| `modules.hypermonitor.package` | null or package | `null` | HyperMonitor package (bin/hypermonitor and share/hypermonitor/ui); null uses attopkgs.hypermonitor. |
| `modules.hypermonitor.placement.<name>.agent` | null or string matching the pattern [A-Za-z0-9][A-Za-z0-9_.-]* | `null` | Agent that serves their units; null uses `host`. |
| `modules.hypermonitor.placement.<name>.host` | string matching the pattern [A-Za-z0-9][A-Za-z0-9_.-]* | — | Dashboard host the services of this registry owner are shown under. |
| `modules.hypermonitor.prometheusUrl` | null or string matching the pattern https?://[^[:space:]]+ | `null` | Prometheus base URL with node_exporter series labelled `host`; null leaves host metrics unconfigured. |
| `modules.hypermonitor.sessionIdleHours` | null or (positive integer, meaning &gt;0) | `null` | Hours without a request after which a login session ends; null keeps the server default (168). |
| `modules.hypermonitor.sessionMaxDays` | null or (positive integer, meaning &gt;0) | `null` | Days after login at which a session ends; null keeps the server default (30). |
| `modules.hypermonitor.stateDirectory` | string matching the pattern [a-z][a-z0-9-]* | `"hypermonitor"` | Name of the state directory under /var/lib (SQLite database, SSH key, agent host keys). |
| `modules.hypermonitor.trustedProxies` | list of non-empty string | `[ "127.0.0.1" "::1" ]` | Peers (plain IP addresses) whose X-Forwarded-For names the client; the same-host gateway by default. |
| `modules.public-services.<name>.hypermonitor.agents.<name>.socket` | null or string | `null` | attos-deck-agent unix socket on the dashboard host itself. |
| `modules.public-services.<name>.hypermonitor.agents.<name>.ssh` | null or string matching the pattern [A-Za-z0-9_.-]+@[^[:space:]-][^[:space:]]* | `null` | user@address of the SSH account whose key is forced to `attos-deck-agent ssh` on another host. The dashboard's own key is generated in the state directory at first start and logged by the unit. |
| `modules.public-services.<name>.hypermonitor.ahd.tokenFile` | null or string | `null` | Runtime file with an AHD API token (scope run), passed with LoadCredential; null shows only the unauthenticated health. |
| `modules.public-services.<name>.hypermonitor.ahd.url` | string matching the pattern https?://[^[:space:]]+ | — | AttOsHoYoDashboard base URL. |
| `modules.public-services.<name>.hypermonitor.backendUrl` | null or non-empty string | `null` | HTTP upstream reachable by the gateway, with an explicit port (for example http://10.250.0.2:3000); required when enabled. The owner publishes the service on this address and port. |
| `modules.public-services.<name>.hypermonitor.briefRetentionDays` | null or (positive integer, meaning &gt;0) | `null` | Days the ingested morning Briefs are kept; null keeps the server default (365). |
| `modules.public-services.<name>.hypermonitor.deploy` | boolean | `true` | Deploy on the owner host when enabled. False explicitly registers an externally managed endpoint without creating local dependencies or units. |
| `modules.public-services.<name>.hypermonitor.enable` | boolean | `false` | Whether to enable HyperMonitor dashboard (server and web UI). |
| `modules.public-services.<name>.hypermonitor.forgejo.owners` | list of non-empty string | `[ ]` | Users or organisations whose repositories are listed. |
| `modules.public-services.<name>.hypermonitor.forgejo.tokenFile` | null or string | `null` | Runtime token file passed with LoadCredential (never copied into the Nix store); null queries anonymously. |
| `modules.public-services.<name>.hypermonitor.forgejo.url` | string matching the pattern https?://[^[:space:]]+ | — | Forgejo base URL. |
| `modules.public-services.<name>.hypermonitor.forgejo.user` | non-empty string | — | User whose contributions, review requests and notifications are counted. |
| `modules.public-services.<name>.hypermonitor.github.publicOnly` | boolean | `true` | Only public repositories (results, notifications and CI of private ones are dropped). |
| `modules.public-services.<name>.hypermonitor.github.tokenFile` | null or string | `null` | Runtime token file passed with LoadCredential (never copied into the Nix store); null queries anonymously. |
| `modules.public-services.<name>.hypermonitor.github.user` | non-empty string | — | GitHub user or organisation. |
| `modules.public-services.<name>.hypermonitor.hermes.url` | string matching the pattern https?://[^[:space:]]+ | — | Hermes dashboard base URL (GET /api/status without authentication). |
| `modules.public-services.<name>.hypermonitor.host` | null or non-empty string | `null` | Owner's networking.hostName, required when enabled. Every fleet configuration imports the same registry; only this host deploys the service. |
| `modules.public-services.<name>.hypermonitor.hosts.*.agent` | null or string matching the pattern [A-Za-z0-9][A-Za-z0-9_.-]* | `null` | Agent (key of `agents`) for the host's units and power operations; null uses the agent of the same name when it exists. |
| `modules.public-services.<name>.hypermonitor.hosts.*.flake` | null or string matching the pattern [A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+ | `null` | owner/repo on the `forgejo` instance whose `main` the host's deployed configuration revision (from its report) is compared with. |
| `modules.public-services.<name>.hypermonitor.hosts.*.gpu` | boolean | `false` | Show the GPU metrics of the host. |
| `modules.public-services.<name>.hypermonitor.hosts.*.jobs` | null or string matching the pattern https?://[^[:space:]]+ | `null` | URL of the host's attos-jobs status (`modules.hypermonitor-power.publishJobs`): suspend and poweroff are refused while it lists work or a local login, or cannot be read. |
| `modules.public-services.<name>.hypermonitor.hosts.*.name` | string matching the pattern [A-Za-z0-9][A-Za-z0-9_.-]* | — | Host name as the dashboard shows it; Prometheus series carry it as the `host` label. |
| `modules.public-services.<name>.hypermonitor.hosts.*.optional` | boolean | `false` | A stopped host is shown as asleep instead of down (machines that are switched off on purpose). |
| `modules.public-services.<name>.hypermonitor.hosts.*.poweroffUnit` | null or string matching the pattern [A-Za-z0-9@_.:-]+\.service | `null` | Unit the host's agent starts to power the host off (`modules.hypermonitor-power` provides `hypermonitor-poweroff.service`). Needs `jobs`. |
| `modules.public-services.<name>.hypermonitor.hosts.*.report` | null or string matching the pattern https?://[^[:space:]]+ | `null` | URL of the host's host-report JSON (reboot required, Incus guests, deployed revision); null for none. |
| `modules.public-services.<name>.hypermonitor.hosts.*.suspendUnit` | null or string matching the pattern [A-Za-z0-9@_.:-]+\.service | `null` | Unit the host's agent starts to suspend the host (`modules.hypermonitor-power` on that host provides `hypermonitor-suspend.service`). Needs `jobs`. |
| `modules.public-services.<name>.hypermonitor.hosts.*.wol.broadcast` | string matching the pattern [^[:space:]]+:[0-9]+ | — | Broadcast address:port the dashboard host sends the packet to. |
| `modules.public-services.<name>.hypermonitor.hosts.*.wol.mac` | string matching the pattern ([0-9a-fA-F]{2}:){5}[0-9a-fA-F]{2} | — | MAC address for the Wake-on-LAN magic packet. |
| `modules.public-services.<name>.hypermonitor.ingestInterface` | null or non-empty string | `null` | Interface the bridges come in on: opens `ingestListen` in the nftables firewall for `ingestPeers` on it only; null opens nothing. |
| `modules.public-services.<name>.hypermonitor.ingestListen` | null or string matching the pattern [^[:space:]]+:[0-9]+ | `null` | address:port of the bridge-only listener (Hermes bridge); null for none. |
| `modules.public-services.<name>.hypermonitor.ingestPeers` | list of string matching the pattern [0-9a-fA-F.:]+ | `[ ]` | IP addresses of the bridges (modules.hypermonitor-bridge) that may call `ingestListen`; the server answers every other peer with 403. |
| `modules.public-services.<name>.hypermonitor.package` | null or package | `null` | HyperMonitor package (bin/hypermonitor and share/hypermonitor/ui); null uses attopkgs.hypermonitor. |
| `modules.public-services.<name>.hypermonitor.placement.<name>.agent` | null or string matching the pattern [A-Za-z0-9][A-Za-z0-9_.-]* | `null` | Agent that serves their units; null uses `host`. |
| `modules.public-services.<name>.hypermonitor.placement.<name>.host` | string matching the pattern [A-Za-z0-9][A-Za-z0-9_.-]* | — | Dashboard host the services of this registry owner are shown under. |
| `modules.public-services.<name>.hypermonitor.private` | boolean | `false` | Restrict this service's gateway HTTP/TCP routes to the configured private networks. The hostname is excluded from public CNAMEs only when every enabled service on it is private. |
| `modules.public-services.<name>.hypermonitor.privateExtraNetworks` | list of non-empty string | `[ ]` | Additional source ranges admitted to this service's private HTTP gateway routes on top of modules.traefik.privateNetworks; requires private = true. Does not change TCP routes. |
| `modules.public-services.<name>.hypermonitor.prometheusUrl` | null or string matching the pattern https?://[^[:space:]]+ | `null` | Prometheus base URL with node_exporter series labelled `host`; null leaves host metrics unconfigured. |
| `modules.public-services.<name>.hypermonitor.sessionIdleHours` | null or (positive integer, meaning &gt;0) | `null` | Hours without a request after which a login session ends; null keeps the server default (168). |
| `modules.public-services.<name>.hypermonitor.sessionMaxDays` | null or (positive integer, meaning &gt;0) | `null` | Days after login at which a session ends; null keeps the server default (30). |
| `modules.public-services.<name>.hypermonitor.stateDirectory` | string matching the pattern [a-z][a-z0-9-]* | `"hypermonitor"` | Name of the state directory under /var/lib (SQLite database, SSH key, agent host keys). |
| `modules.public-services.<name>.hypermonitor.trustedProxies` | list of non-empty string | `[ "127.0.0.1" "::1" ]` | Peers (plain IP addresses) whose X-Forwarded-For names the client; the same-host gateway by default. |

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
- ホストのスリープ・シャットダウンは、そのホストの [HyperMonitor power](module-hypermonitor-power) の unit を start します。`hosts.*.jobs`（attos-jobs の状態）が必須で、作業かローカルの login がある・読めない間は server が断ります。
- サービスは初回起動時に `<state directory>/ssh/id_ed25519` を作り、起動のたびに公開鍵を `journalctl -u hypermonitor` に `hypermonitor SSH public key: …` として出します。
- 利用側は、その公開鍵を各 agent ホストの `attos-deck` account の `authorizedKeys` に、attos-deck の鍵の隣に足します。state directory を消したときだけやり直します。

## 利用側が用意するもの

- registry の項目（`host`・`private`・`backendUrl = "http://127.0.0.1:<port>"`）と、所有ホストの `hosts`・`agents`・情報源（`prometheusUrl`・`forgejo`・`github`・`ahd`・`hermes`）。
- 各ホストの host-report を公開すると、再起動の要否・Incus guest・動いている設定の revision（`flake` の `main` との差）が出ます。
- Forgejo・GitHub の token に通知の scope が無いと、通知の数だけが不明になります（他は表示します）。

## Brief と bridge（ingest）

- `ingestListen` は bridge 専用の listener です（UI とは別、session なし）。server は `ingestPeers` の address にだけ答え、他は 403 にします。
- `ingestInterface` を書くと、その interface から来る `ingestPeers` にだけ、nftables の input で `ingestListen` の port を開けます（`networking.nftables` が必要）。
- 送り元のホストでは [HyperMonitor bridge](module-hypermonitor-bridge) を有効にします。届いた朝の Brief は SQLite に日付ごとに保存し、`briefRetentionDays`（既定 365）より古い日付は消します。
- 評価 test `checks.hypermonitor-ingest` が、生成した設定の `ingest_listen`・`ingest_peers`・`brief.retention_days` と firewall の rule を確かめます。
