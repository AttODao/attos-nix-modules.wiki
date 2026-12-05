# traefik

[公開サービスAPI](module-public-services)からHTTP/HTTPSと、MCSManager game port（TCP/UDP）・mail（TCP）・Forgejo SSH（TCP 22）のgatewayを生成します。scope: NixOS。標準`services.traefik`（native systemd service）を使い、Dockerは不要です。

## Packageとバージョン

| package | バージョン |
| --- | --- |
| `services.traefik.package`（既定`pkgs.traefik`） | 利用ホストのnixpkgsに追従 |

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.traefik.accessLog.enable` | boolean | `false` | Whether to enable minimal JSON access logs for the gateway. |
| `modules.traefik.accessLog.rotate` | positive integer, meaning &gt;0 | `7` | Number of daily access log archives retained, in addition to the current file. |
| `modules.traefik.certificateDomains.*.main` | non-empty string | — | Consumer-owned ACME certificate domain. |
| `modules.traefik.certificateDomains.*.sans` | list of non-empty string | `[ ]` | Additional names, including wildcard SANs if needed. |
| `modules.traefik.enable` | boolean | `false` | Whether to enable shared Traefik gateway generated from public-services. |
| `modules.traefik.environmentFile` | null or string | `null` | Runtime environment file containing CLOUDFLARE_API_TOKEN for the DNS-01 wildcard certificates; required when enabled. ACME state stays in services.traefik.dataDir. |
| `modules.traefik.fail2ban.enable` | boolean | `false` | Whether to enable host-wide bans for verified Web login failure signatures (requires accessLog.enable). |
| `modules.traefik.listenServices` | list of string matching the pattern [^[:space:]/]+\.service | `[ ]` | Network setup services pulled in and ordered before Traefik, for listeners bound to addresses those services create. |
| `modules.traefik.privateNetworks` | list of non-empty string | `[ ]` | Consumer-owned IP ranges allowed to access private HTTP/TCP services; required when private routes are registered. |
| `modules.traefik.readTimeout` | null or non-empty string | `null` | Maximum time the HTTPS entrypoint (websecure) spends reading a whole request, including its body (Traefik `respondingTimeouts.readTimeout`, e.g. `"15m"`). Null keeps Traefik's default of 60 seconds, which aborts slower uploads (large binary cache pushes, media uploads) with 499/504. A longer value also gives slow clients more time, so raise it only as far as the uploads need. |

<!-- attos-options:end -->

runtime pathには引用符付きの絶対文字列を使い、Nix path・store内・colon・改行は渡しません。HTTP upstreamは各登録の`backendUrl`です。Docker・nativeのHTTPサービス（Forgejo・Immich・Vaultwarden・OpenCloud・Jellyfin・SearXNG等）は有効時に`http://<address>:<port>`形式の`backendUrl`が必須で、所有OSはそのaddress/portでlisten（Dockerはcontainerをpublish）します。native Groupware / code-server / MCSManagerも到達可能な`backendUrl`を指定します（MCSManagerは`daemonBackendUrl`・game用`backendAddress`も）。登録には共通の`enable`（既定false）、`host`（有効時必須）、`deploy`（既定true）、`private`（既定false）を使い、`enable && deploy && host == networking.hostName`のOSだけがlocal実体を作ります。gatewayは配備先にかかわらず有効な全登録を参照します。

Forgejo SSHはTCP 22で受け、Forgejoの`backendUrl`のaddressの2222へ転送します。`sshAddresses`を指定するとaddressごとにentrypointを作ってそのaddressだけでlistenし、`[]`なら全addressでlistenします。

## サービス別private HTTP追加許可

公開recordの`privateExtraNetworks`（既定`[]`）で、そのサービスのprivate HTTPだけに送信元IP/CIDRを追加できます。非空なら`private = true`必須です。`privateNetworks ++ privateExtraNetworks`を使うhostname/service別middlewareを作り、他routeとglobal baselineは変更しません。MCSManager管理Webと`/daemon/`、Hermesのdashboardと`/api-server/`は同じ追加許可を使います。globalの`privateNetworks`は引き続き非空必須です。

Forgejo SSH・mailのprivate TCP routeはglobalのみ、game TCP/UDPやendpoint-only SSHも変更しません。firewall・routing・proxy headerの信頼・認証の代わりにはなりません。設定例・型は[公開サービスAPI](module-public-services#サービス別private-http追加許可)を参照してください。

## 設定例

```nix
{
  modules.public-services."code.example.org".code-server = {
    enable = true;
    host = "development"; # backendを所有するOS
    deploy = false; # この例は管理外endpoint登録のみ
    private = true;
    privateExtraNetworks = [ "192.168.50.0/24" ]; # このHTTPサービスだけに追加
    backendUrl = "http://10.88.0.10:4444";
  };
  modules.traefik = {
    enable = true;
    environmentFile = "/run/secrets/cloudflare.env";
    privateNetworks = [ "10.252.0.0/24" ];
    certificateDomains = [ { main = "example.org"; sans = [ "*.example.org" ]; } ];
  };
}
```

## 設定の注意

- static設定は`services.traefik.staticConfigFile`、dynamic設定は`/etc/traefik/dynamic.yml`（file provider、watch有効）に生成します。HTTPはHTTPSへredirect、証明書はCloudflare DNS-01です。
- unitは`traefik.service`です。`environmentFile`の`CLOUDFLARE_API_TOKEN`を、起動wrapper（`ExecStart`）が`CF_DNS_API_TOKEN`としてexportします。tokenはファイルへ書き出しません。同じwrapperが`CLOUDFLARE_TTL`と`CF_TTL`をunsetします。DDNSと共有するenv fileにCloudflareの自動TTL（1）があると、legoがそれをchallenge用TXT recordのTTLとして読み、120未満を拒否して証明書の更新が`invalid TTL`で失敗するためです。
- 証明書stateは `${services.traefik.dataDir}/acme-wildcard.json`（既定`/var/lib/traefik`）です。再発行を避けるため既存ファイルを保持してください。
- 80/443と、address限定でない登録TCP/UDP listener（mail/MCSManager game/Forgejo SSH）のfirewallを全体で開きます。address限定listener（Forgejo `sshAddresses`）はそのdestination addressだけを許可し（nftablesは`extraInputRules`、iptablesは`extraCommands`）、同じportの他addressのhost listener（sshd等）を露出しません。Traefikはnixpkgsのunitの既定どおり`network-online.target`後に起動し、address限定listenerのaddressを作るunit（`systemd-networkd.service`等）は`listenServices`でwants/afterへ足します。
- Traefikはhost上で動くため、`backendUrl`の127.0.0.1はgateway host自身です。別OSのbackendはgatewayから到達できるaddressを指定してください。backend側のfirewallは利用側で管理します。
- 同じlistenerの複数backend/visibility、transport内port重複を拒否します。MCSManagerの管理UIはprivate必須で`backendUrl`・`daemonBackendUrl`が必要です（`/daemon/`はprefixを保持してdaemonへ転送）。管理portをgame portとして公開できません。game TCP/UDP listenerは`private`に関係なくallowlistなしで公開され、VPN-only game ingressはconsumerで管理します。mail TCP listenerはmail登録の`private`に従います。
- privateはIP allowlistであって認証ではありません。
- HTTPS upstreamの証明書を検証します。公開registryに`insecureSkipVerify` optionはありません。

## Access logとfail2ban

両方ともopt-inです。入口のgatewayだけで有効にします。

```nix
{
  modules.traefik.accessLog.enable = true;
  modules.traefik.fail2ban.enable = true;
  # consumerが実際のproxy接続元・管理端末を必要最小限のIP/CIDRで列挙する。
  services.fail2ban.ignoreIP = [ "192.0.2.10/32" "10.10.0.0/24" ];
  # 標準optionで通常代入できる。共有moduleにjail設定の独自APIはない。
  services.fail2ban.jails.traefik-auth.settings.maxretry = 10;
}
```

`/var/log/traefik/access.log`はJSON形式で、`ClientHost`・`DownstreamStatus`・`RequestHost`・`RequestMethod`・`RequestPath`・`RouterName`とlogrusの`time`（付随する`level`・`msg`）だけを残します。headers・query parameters・bodyを保存しません。pathやIPも個人情報になり得るため、directoryは0700、fileは0600（traefik所有）です。systemdの`LogsDirectory`とtmpfilesで初回起動時から書込先を用意します。logrotateは日次、既定7 archive＋現行file、圧縮（直前世代は遅延圧縮）で、USR1によりTraefikがfileを開き直します。低traffic時は空fileをrotationしないため、日数による厳密な削除保証ではありません。

jailは`services.fail2ban`を有効にし、fileをpollingします。公開registryの有効HTTP routeからhostnameごとにfilterを生成し、method=`POST`・path・statusに加えて`RouterName=<hostname>@file`も照合します。未登録/無効なサービスや他hostnameの401/403は数えません。対応routeがなければjailは無効です。既定は10分に10回で1時間、再犯時は延長（最大1日）。全port・protocolを遮断するNixOSのbackend別allports action（`protocol=all`）を使い、HTTP(S)・mail・Forgejo SSH等の入口を一括して拒否します。UDP listenerも対象です。各settingsは`mkDefault`なので標準optionで調整できます。filter変更もfail2banのrestart triggerに含まれます。

### 対応する署名と根拠

採用package/versionは利用ホストの`flake.lock`を参照します。以下の上流実装のroute・失敗分岐・HTTP mappingを確認した署名だけを含めます。

| service | POST path / status | 上流実装 |
| --- | --- | --- |
| Forgejo | `/user/login` / 200 | [router](https://codeberg.org/forgejo/forgejo/src/branch/forgejo/routers/web/web.go)、[SignInPost](https://codeberg.org/forgejo/forgejo/src/branch/forgejo/routers/web/auth/auth.go)・[RenderWithErr](https://codeberg.org/forgejo/forgejo/src/branch/forgejo/services/context/context_response.go)：認証失敗はformを再描画、通常成功・2FAへの遷移はredirect。form検証や禁止accountの再描画も含む |
| Immich | `/api/auth/login` / 401 | [controller](https://github.com/immich-app/immich/blob/main/server/src/controllers/auth.controller.ts)、[AuthService.login](https://github.com/immich-app/immich/blob/main/server/src/services/auth.service.ts)：不一致はUnauthorizedException、[OpenAPI](https://github.com/immich-app/immich/blob/main/open-api/immich-openapi-specs.json)のserver prefixは`/api` |
| Jellyfin | `/Users/AuthenticateByName`（大小文字非区別） / 401 | [UserController](https://github.com/jellyfin/jellyfin/blob/master/Jellyfin.Api/Controllers/UserController.cs)、[SessionManager](https://github.com/jellyfin/jellyfin/blob/master/Emby.Server.Implementations/Session/SessionManager.cs)：不一致はAuthenticationException、[ExceptionMiddleware](https://github.com/jellyfin/jellyfin/blob/master/Jellyfin.Api/Middleware/ExceptionMiddleware.cs)が401へ変換 |
| AttOTube | `/api/v1/auth/login` / 401 | [HTTP route](https://git.attodao.cc/AttODao/AttOTube/src/branch/main/crates/server/src/http.rs)、[login](https://git.attodao.cc/AttODao/AttOTube/src/branch/main/crates/server/src/http_auth.rs)：パスワード違いだけが401（`Origin` 違いは403で数えない）、[API](https://git.attodao.cc/AttODao/AttOTube/src/branch/main/docs/api.md) |
| AttOsHoYoDashboard | `/api/v1/auth/login` / 401 | [HTTP route](https://git.attodao.cc/AttODao/AttOsHoYoDashboard/src/branch/main/src/dashboard/http/auth.rs)、[accounts.login](https://git.attodao.cc/AttODao/AttOsHoYoDashboard/src/branch/main/src/dashboard/auth/accounts.rs)、[HTTP response](https://git.attodao.cc/AttODao/AttOsHoYoDashboard/src/branch/main/src/dashboard/http/response.rs)：不一致はUnauthorized→401 |

Vaultwardenの`POST /identity/connect/token` / 400は**不採用**です。[identity.rs](https://github.com/dani-garcia/vaultwarden/blob/main/src/api/identity.rs)ではpassword失敗だけでなく、正常な2FA challenge（`Two factor required`）やrefresh token失効も同じstatusになるため、access logだけでは区別できません。Roundcube/groupware・OpenCloud・Karakeep・MCSManagerなどは認証失敗を安全に区別できる署名が未確認のため含めません。一般の401/403、通常GET、期限切れsession等を包括するfilterは作りません。path別prefixや上流login仕様を変更した場合は署名の再確認が必要です。

JSONのkey順は[Traefikのlogrus.JSONFormatter](https://github.com/traefik/traefik/blob/master/pkg/middlewares/accesslog/logger.go)→[logrusのencoding/json encoder](https://github.com/sirupsen/logrus/blob/master/json_formatter.go)→[Goのmap key sort](https://pkg.go.dev/encoding/json#Marshal)に依存します。filterは保持fieldの順序と境界を固定し、ban対象は先頭の`ClientHost`にあるIP literalだけです。headerからの偽装を防ぐため、Traefikの`forwardedHeaders.insecure`や広い`trustedIPs`を有効にしないでください。

### 運用上の制約

- NATを共有する利用者もIP単位でまとめてbanされます。proxy/CDNの背後に置く場合はClientHostの信頼境界と実IPを別途確認してください。
- backendのTCP接続元にはgatewayのIPだけが見えます。backendでgatewayをbanすると全利用者を遮断するため、consumerのignoreIPへ必ず必要なproxy送信元を入れます。共有moduleは機器固有IPを既定にしません。
- mail（SASL/IMAP等）やForgejo SSHの認証失敗はHTTP access logに出ず、TCP中継で実IPも失われます。PROXY protocol等を双方で設計しない限り、このjailでは検出できません。Web失敗によるIP banはこれらのTCP listenerにも効きます。
- mail登録の`smtpProxyProtocol = true`では、port 25のTCP serviceだけがserversTransport `proxy-protocol-v2`（PROXY protocol v2）を使い、backendのPostfixへ元の送信元IPを渡します（[mailserver](module-mailserver)）。
- 保存先・fail2ban設定の評価とサンプルregex検証は、実機のban/unban・rotation・login動作を保証しません。適用後に各動作を確認してください。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/traefik/default.nix)
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/traefik/nixos.nix)
- [access-log.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/traefik/access-log.nix)
- [fail2ban.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/traefik/fail2ban.nix)
