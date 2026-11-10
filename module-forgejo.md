# forgejo

単独利用は `modules.forgejo.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gatewayを不要にします（localhost既定: 3000（SSH2222））。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN連携説明は公開record経由の場合です。

Forgejoを標準NixOS `services.forgejo`（native systemd）で動かすNixOS専用moduleです。DBは同じhostのPostgreSQLをUNIX socket経由で使います（`database.createDatabase = true`）。Webの公開名・SMTP設定と既存データの保存先を利用側から受け取り、Home Managerの設定やログインユーザーの作成は行いません。Dockerは使いません。

公開名・DNS・gatewayの仕組みは[公開サービス](module-public-services)を参照してください。

## Packageとバージョン

既定packageは利用ホストのnixpkgsの`pkgs.forgejo`（現行release。LTSの`forgejo-lts`ではありません）で、`services.forgejo.package`で変更できます。DBは利用ホストの`services.postgresql`の既定versionです。既存dataを作ったversionより古いForgejoへ戻すとDBを壊すため、nixpkgsを更新・固定するときはversionを確認します。

## 設定項目

ローカル配備は`enable && deploy && host == networking.hostName`のときだけです。別hostの登録や`deploy = false`では保存先・ローカル依存を要求しません。各OSは同じ登録をimportし、通常は`deploy = true`のまま所有hostを選びます。`false`は管理外backendの登録用です。有効な公開登録では`backendUrl = "http://<address>:<port>"`（port明示）が必須です。gatewayのHTTP upstreamであり、所有hostのForgejoはこの`<address>:<port>`でlistenします。

公開登録は`modules.public-services."<FQDN>".forgejo`以下に指定します。単独入口`modules.forgejo`は`host`/`deploy`/`private`/`backendUrl`を持たず、代わりに`hostname`（既定`"localhost"`）を持ちます。同じOSで単独入口と公開local配備は併用できません。

「ローカル必須」は前述のローカル配備条件を満たす設定評価時に必要な値です。`enable = false`または`deploy = false`では要求しません。ただし、指定した値の型・runtime path検査は無効時も適用されます。

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.forgejo.dataDir` | null or string | `null` | Persistent service root keeping the official image layout: forgejo/gitea (app data), forgejo/git (repositories, LFS) and forgejo/ssh (host keys). |
| `modules.forgejo.enable` | boolean | `false` | Whether to enable shared Forgejo service. |
| `modules.forgejo.hostname` | string matching the pattern [a-zA-Z0-9]([a-zA-Z0-9.-]*[a-zA-Z0-9])? | `"localhost"` | Hostname advertised by the standalone service; does not register DNS or a proxy route. |
| `modules.forgejo.mailAddress` | null or non-empty string | `null` | Forgejo sender and envelope-from address. |
| `modules.forgejo.mailHost` | null or non-empty string | `null` | SMTP server hostname (port 587, STARTTLS); authentication goes through services.forgejo.settings.mailer.USER and services.forgejo.secrets.mailer.PASSWD. |
| `modules.forgejo.trustedProxies` | list of non-empty string | `[ "127.0.0.0/8" "::1/128" ]` | IP addresses or CIDR ranges whose X-Forwarded-* headers Forgejo trusts (REVERSE_PROXY_TRUSTED_PROXIES). A public owner lists the gateway address that connects to backendUrl; the loopback default trusts nothing else. |
| `modules.public-services.<name>.forgejo.backendUrl` | null or non-empty string | `null` | HTTP upstream reachable by the gateway, with an explicit port (for example http://10.250.0.2:3000); required when enabled. The owner publishes the service on this address and port. |
| `modules.public-services.<name>.forgejo.dataDir` | null or string | `null` | Persistent service root keeping the official image layout: forgejo/gitea (app data), forgejo/git (repositories, LFS) and forgejo/ssh (host keys). |
| `modules.public-services.<name>.forgejo.deploy` | boolean | `true` | Deploy on the owner host when enabled. False explicitly registers an externally managed endpoint without creating local dependencies or units. |
| `modules.public-services.<name>.forgejo.enable` | boolean | `false` | Whether to enable shared Forgejo service. |
| `modules.public-services.<name>.forgejo.host` | null or non-empty string | `null` | Owner's networking.hostName, required when enabled. Every fleet configuration imports the same registry; only this host deploys the service. |
| `modules.public-services.<name>.forgejo.mailAddress` | null or non-empty string | `null` | Forgejo sender and envelope-from address. |
| `modules.public-services.<name>.forgejo.mailHost` | null or non-empty string | `null` | SMTP server hostname (port 587, STARTTLS); authentication goes through services.forgejo.settings.mailer.USER and services.forgejo.secrets.mailer.PASSWD. |
| `modules.public-services.<name>.forgejo.private` | boolean | `false` | Restrict this service's gateway HTTP/TCP routes to the configured private networks. The hostname is excluded from public CNAMEs only when every enabled service on it is private. |
| `modules.public-services.<name>.forgejo.privateExtraNetworks` | list of non-empty string | `[ ]` | Additional source ranges admitted to this service's private HTTP gateway routes on top of modules.traefik.privateNetworks; requires private = true. Does not change TCP routes. |
| `modules.public-services.<name>.forgejo.sshAddresses` | list of non-empty string | `[ ]` | Gateway IP addresses on which Traefik publishes Forgejo SSH port 22; empty publishes on all addresses. Local DNS then returns only the ingress addresses in this list for the hostname. |
| `modules.public-services.<name>.forgejo.trustedProxies` | list of non-empty string | `[ "127.0.0.0/8" "::1/128" ]` | IP addresses or CIDR ranges whose X-Forwarded-* headers Forgejo trusts (REVERSE_PROXY_TRUSTED_PROXIES). A public owner lists the gateway address that connects to backendUrl; the loopback default trusts nothing else. |

<!-- attos-options:end -->

単独入口では`mailAddress`/`mailHost`はどちらかを指定した場合だけ必須（未指定ならmailer無効）、SSHは`127.0.0.1:2222`、Webは`127.0.0.1:3000`です。

hostname/IP/mailの個別optionはnonEmptyStrであり、内容の妥当性を保証するvalidatorではありません。

関連する標準NixOS option:

- `services.forgejo.settings.*`: 本moduleの`server`・`security`・`actions`・`mailer`の値は`mkDefault`なので通常代入で上書きできます。APP_NAME・登録可否・OpenIDなどinstall時に決める設定は利用側で指定します。
- SMTP認証は`services.forgejo.settings.mailer.USER`と`services.forgejo.secrets.mailer.PASSWD`（runtime file path）で渡します。
- `services.forgejo.{package,user,group}`、`services.postgresql.{package,dataDir}`、`systemd.services.forgejo`、`networking.firewall`、`services.openssh.listenAddresses`など。

## 設定例

```nix
{ ... }:
{
  networking.hostName = "server"; # hostと一致させる

  modules.public-services."forge.example.org".forgejo = {
    enable = true;
    host = "server";
    backendUrl = "http://10.250.0.2:3000"; # SSHは10.250.0.2:2222
    dataDir = "/srv/forgejo";
    mailAddress = "forge@example.org";
    mailHost = "mail.example.org";
    sshAddresses = [ "203.0.113.10" ]; # 任意。gatewayのaddress
  };

  # 任意。SMTP認証
  services.forgejo.settings.mailer.USER = "forge@example.org";
  services.forgejo.secrets.mailer.PASSWD = "/run/secrets/forgejo-mail-password";
}
```

Web公開には別途[Traefik](module-traefik)・DNS・証明書を[公開サービス](module-public-services)に従って設定します。このmoduleだけではgatewayを有効化しません。

gatewayで配備なしの登録を行う場合は、保存先を指定せず、gatewayから到達可能な`backendUrl`を指定します。

```nix
modules.public-services."forge.example.org".forgejo = {
  enable = true;
  host = "app-node";
  deploy = false;
  backendUrl = "http://10.250.0.2:3000";
};
```

## 設定の注意

- `dataDir`は引用符付き絶対runtime文字列です。Nixパスリテラル、Nix store内、colon、改行を含むpathは拒否します。
- FQDNは小文字の有効なDNS labelで指定します。無効なhostnameは無効サービスでも拒否されます。同じhostnameのHTTP backendは1つにします。同じbackendのpublic/private alias混在も不可です。
- Forgejoのローカル配備は各所有hostで1件まで。remote登録は追加できます。`deploy = false`はlocal unit・保存先を作りません。
- WebとSSHは同じFQDNです（`DOMAIN`・`SSH_DOMAIN`ともFQDN、案内portは22）。公開時、所有hostはForgejo内蔵SSH server（`BUILTIN_SSH_SERVER_USER = "git"`）を`<backendUrl address>:2222`でlistenさせ、[Traefik](module-traefik)がTCP 22で受けてそこへ中継します。`private`はHTTPと共通で、trueならSSHもgatewayのallowlist対象です。gateway上の同じ22を使うsshdとは`sshAddresses`でaddressを分けます（指定addressだけで待ち受け、firewallはそのdestination addressだけ許可します）。`deploy = false`の登録も`backendUrl`のaddressの2222へ中継します。Traefikは素のTCP中継なのでForgejoから見た接続元はTraefikです。rate limit等は利用側のfirewallで行います。
- 公開時、`backendUrl`のaddressが`127.x`以外なら、firewallはそのaddress宛てのHTTP portと2222だけを開けます。unitは`network-online.target`の後に起動します。
- 保存レイアウトは公式imageと同じです。`${dataDir}/forgejo/gitea`が`stateDir`（`APP_DATA_PATH`）、repositoryは`${dataDir}/forgejo/git/repositories`、LFSは`${dataDir}/forgejo/git/lfs`、SSH host keyは`${dataDir}/forgejo/ssh/ssh_host_{ed25519,rsa,ecdsa}_key`です。所有者は`services.forgejo.user`（既定`forgejo`）です。データの削除や移行は行いません。
- `SECRET_KEY`・`INTERNAL_TOKEN`・`JWT_SECRET`・`LFS_JWT_SECRET`は`${stateDir}/custom/conf/{secret_key,internal_token,oauth2_jwt_secret,lfs_jwt_secret}`から読みます。無い場合はupstream moduleが生成するため、既存instanceの値を使うには先に配置します。
- PostgreSQLのdatabase・roleはupstream moduleが作成し、peer認証で接続します（DB passwordは不要）。PostgreSQLの保存先は利用側の`services.postgresql.dataDir`で選びます。同じhostのImmichと同じPostgreSQLを共有します。
- SMTPは`smtp+starttls`・587、Actionsは有効で既定URLは`https://data.forgejo.org`、`OFFLINE_MODE = true`、reverse proxyの`X-Forwarded-*`を1段trustします。[Actions runner](module-forgejo-actions-runner)は別moduleであり自動配備されません。
- HMユーザーなしでも利用できます。

`privateExtraNetworks`は[公開サービスAPI](module-public-services)の共通optionです。Forgejo Webのprivate HTTPだけに追加許可を与え、SSHのprivate TCP allowlistはglobalの`modules.traefik.privateNetworks`だけを使います。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/forgejo/default.nix): 全公開option、singleton検査、`services.forgejo`設定、mount要件、firewall。
