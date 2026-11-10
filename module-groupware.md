# groupware

単独利用は `modules.groupware.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gatewayを不要にします（localhost既定: 80）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN連携説明は公開record経由の場合です。

Roundcube WebmailとRadicale（CalDAV/CardDAV）をnative NixOSサービスで構成する。RoundcubeにCardDAV pluginと接続設定を組み込み、Radicaleは同じMailserverのIMAPログインで認証する。Home Manager設定・Docker依存はなく、HMユーザーなしで使える。有効なlocal [Mailserver](module-mailserver)が必要。Roundcubeの標準module経由でnginx・PHP-FPM、既定ではlocal PostgreSQLも有効になる。hostnameの規則は[公開サービス](module-public-services)を参照。

## Packageとバージョン

- `pkgs.roundcube.withPlugins`でCardDAV pluginを追加し、共有生成の`plugins/carddav/config.inc.php`をoverlayする。Radicale・nginx・PHPもnative packageを使う。独自の取得version固定・OCI image・`attopkgs`はない。
- **利用ホストのnixpkgsに依存**。
- 依存Mailserverのupstream module revisionは[Mailserver](module-mailserver)を参照。

## 設定項目

公開登録は`modules.public-services."<FQDN>".groupware`以下。単独入口`modules.groupware`は`host`/`deploy`/`private`/`backendUrl`を持たず`hostname`（既定`"localhost"`）を持ち、単独の`modules.mailserver.enable`を通常優先度で有効化する（mailserver側の入力は`modules.mailserver`に渡す）。nginx vhostは`127.0.0.1:80`で待ち受ける。「local」は`enable = true; deploy = true;`かつ`host == networking.hostName`のとき。

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.groupware.dataDir` | null or string | `null` | Consumer-owned Radicale data directory for collections. |
| `modules.groupware.enable` | boolean | `false` | Whether to enable shared Roundcube and Radicale groupware. |
| `modules.groupware.hostname` | string matching the pattern [a-zA-Z0-9]([a-zA-Z0-9.-]*[a-zA-Z0-9])? | `"localhost"` | Hostname advertised by the standalone service; does not register DNS or a proxy route. |
| `modules.groupware.productName` | non-empty string | `"Mail"` | Roundcube product name displayed in the web interface. |
| `modules.public-services.<name>.groupware.backendUrl` | null or non-empty string | `null` | HTTP upstream of this host's nginx (Roundcube and /radicale/) reachable by the gateway, for example http://10.0.0.2:80; required when enabled. nginx keeps its native listen addresses (all addresses); the consumer admits the gateway to that port in its own firewall. |
| `modules.public-services.<name>.groupware.dataDir` | null or string | `null` | Consumer-owned Radicale data directory for collections. |
| `modules.public-services.<name>.groupware.deploy` | boolean | `true` | Deploy on the owner host when enabled. False explicitly registers an externally managed endpoint without creating local dependencies or units. |
| `modules.public-services.<name>.groupware.enable` | boolean | `false` | Whether to enable shared Roundcube and Radicale groupware. |
| `modules.public-services.<name>.groupware.host` | null or non-empty string | `null` | Owner's networking.hostName, required when enabled. Every fleet configuration imports the same registry; only this host deploys the service. |
| `modules.public-services.<name>.groupware.private` | boolean | `false` | Restrict this service's gateway HTTP/TCP routes to the configured private networks. The hostname is excluded from public CNAMEs only when every enabled service on it is private. |
| `modules.public-services.<name>.groupware.privateExtraNetworks` | list of non-empty string | `[ ]` | Additional source ranges admitted to this service's private HTTP gateway routes on top of modules.traefik.privateNetworks; requires private = true. Does not change TCP routes. |
| `modules.public-services.<name>.groupware.productName` | non-empty string | `"Mail"` | Roundcube product name displayed in the web interface. |

<!-- attos-options:end -->

runtime pathは`"/srv/groupware"`のような文字列を使う。Nix path・store内・colon・改行は禁止。型は無効な項目を含め常に検査されるが、local必須値はlocal構成の評価時に必要。

関連する標準option:

- `services.roundcube.{hostName,package,plugins,extraConfig}`: 共有既定は登録FQDN、CardDAV設定入りpackage、`[ "carddav" ]`。IMAP `ssl://<FQDN>:993`、SMTP `tls://<FQDN>:587`、ログイン名/パスワードを利用。
- `services.roundcube.database.{host,username,dbname,passwordFile}`: 標準既定の`host = "localhost"`ではPostgreSQLを自動有効化し、peer認証で接続する。remote DBではdatabase/user/権限を利用側で用意し、`.pgpass`形式のruntime `passwordFile`文字列を渡す（inline `password`は使わない）。`services.postgresql`と`services.phpfpm.pools.roundcube`も標準調整先。
- `services.nginx.virtualHosts."<FQDN>"`: RoundcubeのvhostにDAV locationを追加する。`forceSSL` / `enableACME`は共有の強めの既定値false（優先度900）。通常代入で変更可能。
- `services.radicale.{user,group,settings,rights}`: 認証は`auth.type = "imap"`。同一hostのDovecotへloopback（`127.0.0.1:143`、`imap_security = "none"`）で接続し、`cache_logins = true`（Radicale既定の期限: 成功15秒・失敗90秒）。いずれも`mkDefault`。collection保存先は`<dataDir>/collections`。共有rightsは認証ユーザーにroot一覧参照、自分のprincipalのRW、配下collectionのrwを付与。listener等はnative標準optionで調整する。
- `mailserver.accounts`: DAVのログイン名・passwordはmail accountのIMAPログインと同じ。メール側の入力は[Mailserver](module-mailserver)の公開namespaceに置く。

## 設定例

native HTTPS構成例。Groupwareが同じnamespaceのmailserverを有効化し、`host`を既定として継承するため、そのlocal必須入力もすべて渡す。Traefikは使わず、native nginxの証明書設定を明示する。

```nix
{ ... }:
{
  modules.public-services."mail.example.org" = {
    groupware = {
      enable = true;
      host = "mailhost"; # 所有OSのnetworking.hostName
      dataDir = "/srv/groupware";
    };
    mailserver = {
      domains = [ "example.org" ];
      accounts."alice@example.org" = {
        hashedPasswordFile = "/run/secrets/mail-alice-bcrypt";
        aliases = [ "postmaster@example.org" ];
      };
      stateVersion = 5; # 新規例。既存stateでは既存の値を維持
      dataDir = "/srv/mail";
      dkimDomains."example.org".selectors.mail.keyFile =
        "/run/secrets/mail-dkim";
    };
  };
  security.acme = {
    acceptTerms = true;
    defaults.email = "ops@example.org";
    certs."mail.example.org" = {
      group = "nginx"; # native nginxにも証明書の読取を許可
      dnsProvider = "cloudflare";
      credentialFiles.CF_DNS_API_TOKEN_FILE =
        "/run/secrets/cloudflare-token";
    };
  };
  services.nginx.virtualHosts."mail.example.org" = {
    forceSSL = true;
    # 上で宣言したDNS-01証明書を使用（nginxのHTTP-01発行とは併用しない）
    useACMEHost = "mail.example.org";
  };
  networking.firewall.allowedTCPPorts = [ 80 443 25 143 465 587 993 4190 ];
}
```

local Groupwareの依存先は同じFQDN・同じ所有OSのmailserverに限る。別namespaceや別ホストを選択する独自optionはない。メール証明書は標準`mailserver.x509.useACMEHost`で選び、既定はこのFQDN（[Mailserver](module-mailserver)参照）。

共有moduleで管理しないHTTP endpointをTraefik gatewayに登録する例（gatewayの[Traefik](module-traefik)設定は別途必要）。共有管理するGroupware OSなら`deploy`を既定trueにし、local入力を含む同じregistryを全OSへ読み込む。非所有OSではhost不一致で実体が作られない:

```nix
modules.public-services."webmail.example.org".groupware = {
  enable = true;
  host = "mailhost";
  deploy = false;
  backendUrl = "http://10.250.0.2:80";
};
```

native nginxへ元のhostnameのHost headerが届くことも確認する。有効な登録には、gatewayから到達可能な`backendUrl`が常に必要。コンテナの`127.0.0.1`はnativeホストではない。

## 設定の注意

- サービスごとのlocal deploymentは1件まで。FQDNは小文字の有効なDNS label。`private`は同一FQDNのmailserverと別に指定できる。1 hostnameにHTTP backendは1つ、同じbackendのpublic/private alias混在は不可。
- 同じregistryを全OSでimportし、所有OSだけをlocal deploymentする。他OSの登録や`deploy = false`はlocalの保存先・secretを要求しない。
- 同一hostname mailserverへの自動enableは`groupware.enable && groupware.deploy`時の通常優先度の代入。`host`は`mkDefault`で継承するが、明示overrideして別OSへ分離したlocal Groupwareは拒否する。利用側の`mailserver.enable = false`等と競合する。mailserverの保存先・account・ACME等が不要になるわけではない。
- DAV認証は都度MailserverのIMAP（Dovecot）ログインに委ねる。mail側のpassword変更は再生成・再起動なしで反映される（login cacheの期限内は前の結果）。Mailserver停止中はDAVへログインできない。公開FQDNはgatewayを指し同一hostから到達できないことがあるため、loopbackを使う（Dovecotはloopbackでの平文loginを許可し、資格情報はhost外へ出ない。Radicaleは起動時に"INSECURE"警告を出す）。hash方式の制約はMailserver側に従う。
- `sendOnly = true`のaccountもIMAPログインできるため、DAVへもログインできる（以前のhtpasswd生成では除外していた）。DAVを使わせないaccountは標準`services.radicale.rights`で制限する。
- `dataDir`はRadicale用のみ。Roundcubeの`/var/lib/roundcube`（des_key等）やPostgreSQLのstateはnative標準moduleの保存先であり、この値へ移動しない。
- 元のmail hash・collectionは上書きしない。collectionsはRadicale user/groupの0750。旧版が生成した`<dataDir>/secrets/users`は使われず、自動削除もしない。
- nginxは`/.well-known/carddav`・`/.well-known/caldav`を`/radicale/`へredirectし、`/radicale/`を`http://127.0.0.1:5232/`へproxyする。Roundcube CardDAV discoveryは`https://<FQDN>/`。HTTPS終端とRadicale listenerを独自変更する場合は両方を合わせる。
- remote登録はlocal mailserver・Roundcube・Radicaleを作らない。`private`はnative listenerを自動遮断しない。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/groupware/default.nix): 公開option、同一FQDNのmailserver依存、local target検査。
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/groupware/nixos.nix): Roundcube package overlay、nginx DAV proxy、Radicale設定（IMAP認証）。
