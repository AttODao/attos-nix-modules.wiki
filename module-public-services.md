# public-services

FQDNをキーに公開サービスを登録する共通APIです。DNS・CNAME・Traefikを同じnamespaceから導出します。scope: NixOS（local Paseo・CC PocketはHM）。別のホスト台帳は使いません。

## Packageとバージョン

このmodule自体にpackageはありません。各サービスのpackage / OCI imageはそれぞれのページに記載しています。外部管理のcode-server / remote SSHは、そのbackendホストの管理・versionに従います。

## 設定項目

namespace: `modules.public-services."<FQDN>".<service>`。rootはattrs、既定 `{}`。

| 共通option | 型・既定値 | 説明 |
| --- | --- | --- |
| `enable` | bool、false | サービス登録を有効化 |
| `host` | null / 非空文字列、null | 実装の配置先`networking.hostName`。登録有効時に必須。同じregistryを配置先とgatewayへ読み込む |
| `deploy` | bool、通常true | `host`に一致するホストでlocal実装を有効化。falseならendpoint登録だけ |
| `private` | bool、通常false | そのサービスのgateway HTTP/TCP routeをallowlist対象にする。有効なサービスがすべてprivateのhostnameは公開CNAMEから除外。SSH・Hermes・MCSManager・[Attic](module-attic)は既定true |
| `privateExtraNetworks` | 非空文字列のlist、`[]` | private HTTP routeだけの追加許可IP/CIDR。非空なら`private = true`必須。TCPは変更しない |

Dockerサービス（AttOsHoYoDashboard・Karakeep・Open WebUI・Strata）とnativeのForgejo・Immich・Vaultwarden・OpenCloud・Jellyfin・SearXNG・Atticは`backendUrl`（null既定）を持ち、有効時に`http://<address>:<port>`（port明示）が必須です。gatewayのHTTP upstreamであると同時に、Dockerサービスでは所有OSがcontainerをpublishするaddress/port（`-p <address>:<port>:<containerPort>`）です。nativeサービスはこのaddress/portで直接listenし（Jellyfinはportの8096固定だけを検査し、listen addressは既存のJellyfin設定に従う）、`127.x`以外ならfirewallを宛先address・portだけ開けます（ForgejoはSSHの2222も同じaddressで開ける）。固定のOCI DNS名は使いません。native/guestのcode-server・Groupware・MCSManagerは独自の`backendUrl`を持ちます（MCSManagerは`daemonBackendUrl`も）。これらも、`backendUrl`を持つ全サービスと同じく有効時に到達可能なURLが必須です（共通のassertion）。local PaseoではHM側のproxy設定を使います。

| このmoduleで定義するservice固有option | 型・既定値 | 条件 |
| --- | --- | --- |
| `ssh.address` | null / 非空文字列、null | 有効時必須。local DNSのaddress |
| `ssh.user` | null / 非空文字列、null | [SSH client](module-ssh)有効時にFQDNのHost blockへ反映。ユーザー作成・権限付与はしない |
| `paseo.environmentFile` | null / runtime絶対path文字列、null | nullは各ユーザーの `~/paseo/daemon.env` |

`ccpocket`は[ccpocket](module-ccpocket)が型を定義します。同じhostnameの`ssh` recordが必須で、DNSの答えとbridgeのlisten addressに`ssh.address`を使います。

対応: [Attic](module-attic)、Forgejo、Immich、Karakeep、Vaultwarden、OpenCloud、MCSManager、Hermes、Jellyfin、Open WebUI、[Strata](module-strata)、SearXNG、Mailserver、Groupware、[Headscale](module-headscale)、Paseo、CC Pocket、SSH、code-server。その他のoptionはsidebarのサービスページを参照してください。各実体は以下の単独利用入口でも有効化できます。

## サービス別private HTTP追加許可

`modules.public-services."<FQDN>".<service>.privateExtraNetworks`は非空文字列のlist（既定`[]`）です。非空の指定には`private = true`が必須で、無効recordでもこの組み合わせを検査します。standaloneの`modules.<service>`にはありません。

Traefikは指定recordのprivate HTTP routeだけにhostname/service別の`ipAllowList`を生成し、許可範囲を`modules.traefik.privateNetworks ++ privateExtraNetworks`にします。追加指定のないrouteは従来の共通baselineを使い、他サービスやpublic routeは広げません。baselineの非空要件もなくなりません。MCSManagerの管理Webと`/daemon/`の両HTTP経路には同じ追加許可を使います。

```nix
modules.public-services."code.example.org".code-server = {
  enable = true;
  host = "development";
  deploy = false; # この例は管理外endpoint登録
  private = true;
  privateExtraNetworks = [ "192.168.50.0/24" ];
  backendUrl = "http://10.88.0.10:4444";
};
```

追加は**HTTPのみ**です。Forgejo SSHとmailのprivate TCP routeはglobalの`privateNetworks`だけを使い、UDP/game port・SSH endpointには適用しません。firewall開放・routing・proxy headerの信頼・アプリ認証を変更しません。gatewayから実際に見える送信元IP/CIDRをconsumerで指定します。

## localhost単独利用

`modules.<service>.enable = true`で同じ実装を起動します。公開recordは作らず、DNS・CNAME・Traefikも有効にしません。service固有の既存typed optionを共用し、`hostname`は既定`localhost`です。endpoint専用の`host/deploy/private/privateExtraNetworks/backendUrl/backendAddress`はありません。

```nix
modules.ollama.enable = true;
modules.vaultwarden = {
  enable = true;
  dataDir = "/srv/vaultwarden";
  environmentFile = "/run/secrets/vaultwarden.env";
};
```

| 単独module | localhost既定port |
| --- | --- |
| `forgejo` | HTTP3000、SSH2222 |
| `immich` | HTTP2283 |
| `karakeep` | HTTP3001 |
| `vaultwarden` | HTTP8000 |
| `opencloud` | HTTP9200 |
| `mcsmanager` | loopback web23333、daemon24444（`tcpPorts`/`udpPorts`はgateway転送用） |
| `hermes` | HTTP9119（`apiServerBackendUrl`指定時は`/api-server/`→8642） |
| `jellyfin` | HTTP8096 |
| `searxng` | HTTP8081 |
| `attic` | HTTP8080 |
| `strata` | HTTP8080（greeterか`strata-headless start`でon-demand起動） |
| `attos-hoyo-dashboard` | HTTP8082 |
| `ollama` | API11434、任意WebUI8080 |
| `code-server` | HTTP4444 |
| `mailserver` | loopbackの既存SMTP/IMAP/Sieve port |
| `groupware` | loopback nginx HTTP80、local Mailserver連携 |
| `headscale` | native `services.headscale`、HTTP8080 |
| `paseo` | 既存HM user daemon、127.0.0.1:6767 |
| `ccpocket` | HM user service、127.0.0.1:8765 |
| `ssh.server.enable` | loopback OpenSSH（`modules.ssh.enable`は既存clientのまま） |

- 同種の単独有効化＋同じOSの公開local配置は拒否します。remote recordやdeploy=false登録は単独配置と併用できます。
- OCIは通常Docker bridgeと127.0.0.1へのport publishを使い、DB/APIは内部のみです。native Forgejo・Immich・Vaultwarden・OpenCloud・SearXNGは127.0.0.1へbindします（Jellyfinは既存設定に従い、firewallは開けません）。WebUIだけはhost network＋loopback listenerでhostのloopback Ollamaへ接続します。
- dataDir/environmentFile/stateVersion/account/認証等の既存必須入力はcallerが供給します。secret生成やstate移行はしません。localhostでも認証は省略しません。
- WebUIの検索/TerminalとJellyfinのdownloaderは単独時に必須にしません。必要なら対応moduleを明示設定します。public branchの連携は変更しません。
- Mailserverは単独時にACMEを暗黙要求せず、native `mailserver.x509.certificateFile/privateKeyFile`をruntime pathで用意します。Groupwareにはこのlocal mail設定も必要です。TLS検証・credential保護は省略しません。
- port/package/listenやURLは既存の標準NixOS/OCI optionで調整でき、広告URLのportも合わせます。任意config/network passthroughは追加しません。

## 複数OSでの共通registry

物理ホスト・guestは同じnamespaceを読み込み、通常は`enable`と`host`だけで配置を決めます。
local判定は`enable && deploy && host == networking.hostName`です。
別ホストのrecordに`deploy = false`を付ける必要はありません。falseは管理外endpointの登録専用です。
`host`は実体が動くOS自身のhostnameで、SSH alias、親ホスト名、flakeのimage出力名ではありません。
保存先・runtime secret等のlocal必須値は所有OSだけで要求します。
Groupwareの暗黙Mailserver依存も同じhostを継承します。

## 設定例

共有moduleで実体を管理しないendpointを登録する例です。Traefik・DNS等は別途有効化します。
共有管理するguestならこの例の`deploy = false`を使わず、既定trueの同じregistryをguestとgatewayへ読み込ませます。guestのlocal必須入力も渡し、host一致で配置します。

```nix
{
  modules.public-services = {
    "code.example.org".code-server = {
      enable = true;
      host = "development";
      deploy = false;
      private = true;
      backendUrl = "http://10.88.0.10:4444";
    };
    "ssh.example.org".ssh = {
      enable = true;
      host = "development";
      deploy = false;
      address = "10.88.0.10";
      user = "operator";
    };
    "vault.example.org".vaultwarden = {
      enable = true;
      host = "app-host";
      deploy = false;
      backendUrl = "http://10.88.0.12:8000";
    };
  };
}
```

### サービスをlocal配置する例

共有moduleをimport済みのNixOS設定です。Vaultwardenはnative `services.vaultwarden`として`backendUrl`のaddress:portでlistenします。

```nix
{
  networking.hostName = "app-host";
  modules.public-services."vault.example.org".vaultwarden = {
    enable = true;
    host = "app-host";
    backendUrl = "http://10.250.0.2:8000"; # gatewayのupstream、app-hostのlisten先
    dataDir = "/srv/vaultwarden";
    environmentFile = "/run/secrets/vaultwarden.env";
  };
}
```

このregistryをgatewayにも読み込めます。`host`が異なるgatewayではVaultwarden service・保存先・秘密を要求せず、`backendUrl`をHTTP upstreamとして使用します。app-hostは`backendUrl`のaddress:portだけをfirewallで開けます。gatewayからの経路（routing等）はconsumerで用意し、[Traefik](module-traefik)・[DNS](module-dns)・[Cloudflare public CNAMEs](module-cloudflare-public-cnames)を別途有効化します。

package・保存layout等は[Vaultwarden](module-vaultwarden)および各サービスのページを参照してください。

## 設定の注意

- FQDNは小文字の有効なDNS label、各label最大63文字・全体最大253文字です。`private`はサービスごとに指定でき、同じhostnameでpublicとprivateを併用できます（例: Mailserverを公開したままGroupwareのWebだけprivate）。公開CNAMEは有効なpublicサービスが1つでもあれば作られます。
- 1 hostnameにつきHTTP backendは1つ。同じbackendUrlのpublic/private alias混在も拒否します。
- 既存unit/container名を保持するため、同じownerの同種localサービスは1件まで。remote登録は複数可です。
- `deploy = false` はlocal依存・unit・保存先・秘密を要求しません。ただしgateway/DNSに必要なendpoint値は設定してください。
- privateは認証そのものではありません。Traefikでは `privateNetworks` が必須です。
- SSHの`deploy = true`は[OpenSSH](module-openssh)を有効にします。`user`はclient設定用で、server側のユーザー作成・権限付与は行いません。portの調整は標準SSH client / OpenSSH optionを使います。
- code-serverの管理外endpoint登録だけなら`deploy = false`を明示します。
- HTTPS upstreamの証明書を検証します。`insecureSkipVerify`は公開optionではありません。
- local PaseoにはHMユーザーが正確に1名必要です。秘密pathはNixパスリテラルではなく文字列で指定します。

## サービス一覧（service-catalog）

`modules.service-catalog` は、registry の有効で `deploy = true` の項目から、hostname ごとに1つのサービス（題名・アイコンの種類・unit・許可する操作・probe・variant）を作ります。[HyperMonitor](module-hypermonitor) の `[[services]]` はこれから生成します。

- 各サービス種類の module が `catalog.nix` で `modules.service-catalog.kinds.<kind>` を1か所だけ宣言します。同じ hostname に複数の種類があれば（`mailserver` と `groupware` など）unit・操作・variant をまとめます。
- registry にない基盤の unit は `extraTargets` で足します。
- attos-deck-agent が有効なホストでは、そのホストが所有するサービスの unit に `status` と許可した操作を `units.<unit>.allow` として足します（`agentAllow`、既定 true）。手で allow を書く必要はありません。
- 評価 test `checks.service-catalog` が、registry に1件足すとサービスと allow が1つずつ増え、消すと戻ることを確かめます。

## option一覧

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.public-services.<name>.mailserver.accounts.<name>.aliases` | list of string | `[ ]` | List of additional mail addresses (aliases) that get routed to this account.<br><br>:::{admonition} Catch-all with sending permissions :class: tip Configure `@example.com` to create a catch-all for this domain that also allows sending from all addresses. :::  |
| `modules.public-services.<name>.mailserver.accounts.<name>.aliasesRegexp` | list of string | `[ ]` | Same as {option}`mailserver.accounts.<name>.aliases` but using PCRE (Perl compatible regex).  |
| `modules.public-services.<name>.mailserver.accounts.<name>.catchAll` | list of impossible (empty enum) | `[ ]` | For which domains should this account act as a catch all?<br><br>:::{warning} Does not allow sending from all addresses of these domains. Use {option}`mailserver.accounts.<name>.aliases` if that is required. :::  |
| `modules.public-services.<name>.mailserver.accounts.<name>.hashedPassword` | null or string | `null` | The hashed login password for this account.<br><br>Use `mkpasswd` to create password hashes: ``` nix-shell -p mkpasswd --run 'mkpasswd -s' ```<br><br>:::{note} This is a convenience option, when your threat model allows storing hashed secrets in the world-readable Nix store.<br><br>Passing the hash through {option}`mailserver.accounts.<name>.hashedPasswordFile` allows relying on filesystem discretionary access control as another security boundary. :::  |
| `modules.public-services.<name>.mailserver.accounts.<name>.hashedPasswordFile` | null or absolute path | `null` | The hashed login password for this account read from a file.<br><br>Use `mkpasswd to create password hashes: ``` nix-shell -p mkpasswd --run 'mkpasswd -s' ```  |
| `modules.public-services.<name>.mailserver.accounts.<name>.passwordFile` | null or path not in the Nix store | `null` | The plaintext login password for this account read from a file.<br><br>:::{note} The password is hashed before it is passed on to Dovecot. :::  |
| `modules.public-services.<name>.mailserver.accounts.<name>.quota` | null or string | `null` | The quota limit for this user.<br><br>The value is must use a size format like `500M`, `2G`, `10G`.<br><br>If unset, will fall back to {option}`mailserver.quota.defaults.perUser` if set.  |
| `modules.public-services.<name>.mailserver.accounts.<name>.sendOnly` | boolean | `false` | Specifies if the account should be a send-only account.<br><br>Emails sent to send-only accounts will be rejected with the reason configured in {option}`mailserver.accounts.<name>.sendOnlyRejectMessage`.  |
| `modules.public-services.<name>.mailserver.accounts.<name>.sendOnlyRejectMessage` | string | `"This account cannot receive emails."` | The message returned to the sender for a send-only account.<br><br>See {option}`mailserver.accounts.<name>.sendOnly`.  |
| `modules.public-services.<name>.mailserver.accounts.<name>.sieveScript` | null or strings concatenated with "\n" | `null` | Per-user sieve script.  |
| `modules.public-services.<name>.mailserver.dkimDomains.<name>.selectors.<name>.keyFile` | null or path not in the Nix store | `null` | Path to an existing DKIM private key file.<br><br>DKIM keys can be generated using `rspamadm dkim_keygen`.<br><br>This option is mutually exclusive with `keyType` and `keyLength`.  |
| `modules.public-services.<name>.mailserver.dkimDomains.<name>.selectors.<name>.keyLength` | null or signed integer | `null` | The key length used for generating this DKIM key.<br><br>Only applies for RSA keys, Ed25519 keys use a fixed key size.<br><br>This option is mutually exclusive with `keyFile`.  |
| `modules.public-services.<name>.mailserver.dkimDomains.<name>.selectors.<name>.keyType` | null or one of "rsa", "ed25519" | `null` | The key type used for generating this DKIM keypair.<br><br>:::{warning} Ed25519 DKIM keys are currently not recommended for sole use, as various DKIM validators out there lack support and consider the keypair invalid. :::<br><br>This option is mutually exclusive with `keyFile`.  |
| `modules.public-services.<name>.paseo.deploy` | boolean | `true` | Deploy on the owner host when enabled. False explicitly registers an externally managed endpoint without creating local dependencies or units. |
| `modules.public-services.<name>.paseo.enable` | boolean | `false` | Whether to enable the shared Paseo user daemon. |
| `modules.public-services.<name>.paseo.environmentFile` | null or string | `null` | Runtime environment file; null retains the existing per-user ~/paseo/daemon.env location. |
| `modules.public-services.<name>.paseo.host` | null or non-empty string | `null` | Owner's networking.hostName, required when enabled. Every fleet configuration imports the same registry; only this host deploys the service. |
| `modules.public-services.<name>.paseo.private` | boolean | `false` | Restrict this service's gateway HTTP/TCP routes to the configured private networks. The hostname is excluded from public CNAMEs only when every enabled service on it is private. |
| `modules.public-services.<name>.paseo.privateExtraNetworks` | list of non-empty string | `[ ]` | Additional source ranges admitted to this service's private HTTP gateway routes on top of modules.traefik.privateNetworks; requires private = true. Does not change TCP routes. |
| `modules.public-services.<name>.ssh.address` | null or non-empty string | `null` | Address that modules.dns and Headscale MagicDNS records return for this hostname; required when enabled. |
| `modules.public-services.<name>.ssh.deploy` | boolean | `true` | Deploy on the owner host when enabled. False explicitly registers an externally managed endpoint without creating local dependencies or units. |
| `modules.public-services.<name>.ssh.enable` | boolean | `false` | Whether to enable an SSH endpoint. |
| `modules.public-services.<name>.ssh.host` | null or non-empty string | `null` | Owner's networking.hostName, required when enabled. Every fleet configuration imports the same registry; only this host deploys the service. |
| `modules.public-services.<name>.ssh.private` | boolean | `true` | Keep this endpoint out of public CNAME records. |
| `modules.public-services.<name>.ssh.privateExtraNetworks` | list of non-empty string | `[ ]` | Additional source ranges admitted to this service's private HTTP gateway routes on top of modules.traefik.privateNetworks; requires private = true. Does not change TCP routes. |
| `modules.public-services.<name>.ssh.user` | null or non-empty string | `null` | SSH client login name; does not create a user or grant server access. |
| `modules.service-catalog.agentAllow` | boolean | `true` | Add `status` and the permitted operations of every catalogued unit owned by this host to the attos-deck-agent allow-list (when the agent is enabled). |
| `modules.service-catalog.extraTargets.*.host` | non-empty string | — | networking.hostName of the machine that runs the units (as `host` in the registry). |
| `modules.service-catalog.extraTargets.*.id` | string matching the pattern [A-Za-z0-9][A-Za-z0-9_.-]* | — | Unique service id (registry services use their hostname). |
| `modules.service-catalog.extraTargets.*.kind` | non-empty string | `"system"` | Icon kind for the dashboard. |
| `modules.service-catalog.extraTargets.*.ops` | list of (one of "start", "stop", "restart") | `[ "restart" ]` | Permitted operations on the units (and on the variants' units). |
| `modules.service-catalog.extraTargets.*.probe` | null or string matching the pattern https?://[^[:space:]]+ | `null` | Reachability check URL; null for none. |
| `modules.service-catalog.extraTargets.*.title` | non-empty string | — | Display title. |
| `modules.service-catalog.extraTargets.*.units` | list of string matching the pattern [A-Za-z0-9@_.:-]+\.(service\|socket\|timer\|target\|path\|mount) | `[ ]` | systemd units whose state the dashboard shows and that the permitted operations act on. |
| `modules.service-catalog.extraTargets.*.url` | null or string matching the pattern https?://[^[:space:]]+ | `null` | Link shown for the target; null for none. |
| `modules.service-catalog.extraTargets.*.variants.*.id` | string matching the pattern [A-Za-z0-9_.-]+ | — | Stable identifier the dashboard sends back when starting this variant. |
| `modules.service-catalog.extraTargets.*.variants.*.label` | non-empty string | — | Name shown in the start choice. |
| `modules.service-catalog.extraTargets.*.variants.*.unit` | string matching the pattern [A-Za-z0-9@_.:-]+\.(service\|socket\|timer\|target\|path\|mount) | — | Unit that runs this variant (at most one variant runs at a time). |
| `modules.service-catalog.kinds.<name>.<function body>.kind` | null or non-empty string | `null` | Icon kind for the dashboard; null uses the registry service kind name. |
| `modules.service-catalog.kinds.<name>.<function body>.ops` | list of (one of "start", "stop", "restart") | `[ "restart" ]` | Permitted operations on the units (and on the variants' units). |
| `modules.service-catalog.kinds.<name>.<function body>.order` | signed integer | `100` | When several kinds share one hostname they form one service: units, operations and variants are merged, and the title, icon and probe come from the kind with the lowest order. |
| `modules.service-catalog.kinds.<name>.<function body>.probe` | null or string matching the pattern /[^[:space:]]* | `"/"` | Path on https://&lt;hostname&gt; fetched as the reachability check (status and certificate); null for none. Ignored when the hostname has no HTTP route. |
| `modules.service-catalog.kinds.<name>.<function body>.title` | non-empty string | — | Display title. |
| `modules.service-catalog.kinds.<name>.<function body>.units` | list of string matching the pattern [A-Za-z0-9@_.:-]+\.(service\|socket\|timer\|target\|path\|mount) | `[ ]` | systemd units whose state the dashboard shows and that the permitted operations act on. |
| `modules.service-catalog.kinds.<name>.<function body>.variants.*.id` | string matching the pattern [A-Za-z0-9_.-]+ | — | Stable identifier the dashboard sends back when starting this variant. |
| `modules.service-catalog.kinds.<name>.<function body>.variants.*.label` | non-empty string | — | Name shown in the start choice. |
| `modules.service-catalog.kinds.<name>.<function body>.variants.*.unit` | string matching the pattern [A-Za-z0-9@_.:-]+\.(service\|socket\|timer\|target\|path\|mount) | — | Unit that runs this variant (at most one variant runs at a time). |

<!-- attos-options:end -->

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/public-services/default.nix)
- [lib.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/public-services/lib.nix)
