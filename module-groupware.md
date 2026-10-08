# groupware

単独利用は `modules.groupware.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gateway/Swarmを不要にします（localhost既定: 80）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN/Swarm連携説明は公開record経由の場合です。

Roundcube WebmailとRadicale（CalDAV/CardDAV）をnative NixOSサービスで構成する。RoundcubeにCardDAV pluginと接続設定を組み込み、メールaccountのruntime bcrypt hashからRadicale認証を生成する。Home Manager設定・Docker依存はなく、HMユーザーなしで使える。有効なlocal [Mailserver](module-mailserver)が必要。Roundcubeの標準module経由でnginx・PHP-FPM、既定ではlocal PostgreSQLも有効になる。共有importは[共通設定](Home)、hostnameの規則は[公開サービス](module-public-services)を参照。

## Packageとバージョン

- `pkgs.roundcube.withPlugins`でCardDAV pluginを追加し、共有生成の`plugins/carddav/config.inc.php`をoverlayする。Radicale・nginx・PHP・認証生成用Pythonもnative packageを使う。独自の取得version固定・OCI image・`attopkgs`はない。
- **利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）**。執筆時のホスト`<nixpkgs>`（`lib.version = "26.11pre-git"`）の参考値: Roundcube `1.7.4`、CardDAV plugin `5.1.3`、Radicale `3.8.0`、nginx `1.30.5`、PHP `8.4.26`、Python `3.14.7`。利用先の値や標準override後の値とは区別する。
- 依存Mailserverのupstream module revisionは[Mailserver](module-mailserver)を参照。メールdaemonのversionも利用ホスト側に依存する。

```sh
nix-instantiate --eval --strict --json --expr '
  let p = import <nixpkgs> {}; in
  { roundcube = p.roundcube.version;
    carddav = p.roundcubePlugins.carddav.version;
    radicale = p.radicale.version; nginx = p.nginx.version; }'
```

## 設定項目

すべて`modules.public-services."<FQDN>".groupware`以下。globalな`modules.groupware.enable`はない。「local」は`enable = true; deploy = true;`かつ`host == networking.hostName`のとき。

| 項目 | 型 | 既定値 | 用途・必須条件 |
| --- | --- | --- | --- |
| `enable` | bool | `false` | 登録・有効化 |
| `host` | null または 非空文字列 | `null` | 有効時必須。サービスを所有するOSの`networking.hostName` |
| `deploy` | bool | `true` | `false`は管理外endpoint登録のみ。local依存・secret・保存先は不要 |
| `private` | bool | `false` | 公開CNAMEから除外。gateway HTTP allowlist。backendへの直接アクセス制限は別途必要 |
| `backendUrl` | null または 非空文字列 | `null` | Traefik有効時の有効な登録に必須。gatewayから到達可能なnative nginxのHTTP(S) URL |
| `dataDir` | null または runtime絶対パス文字列 | `null` | local必須。`collections`・`secrets/users`のroot |
| `productName` | 非空文字列 | `"Mail"` | Roundcubeの表示名。PHP文字列として安全にescapeして生成 |

runtime pathは`"/srv/groupware"`のような文字列を使う。Nix path・store内・colon・改行は禁止。型は無効な項目を含め常に検査されるが、local必須値はlocal構成の評価時に必要。

関連する標準option:

- `services.roundcube.{hostName,package,plugins,extraConfig}`: 共有既定は登録FQDN、CardDAV設定入りpackage、`[ "carddav" ]`。IMAP `ssl://<FQDN>:993`、SMTP `tls://<FQDN>:587`、ログイン名/パスワードを利用。
- `services.roundcube.database.{host,username,dbname,passwordFile}`: 標準既定の`host = "localhost"`ではPostgreSQLを自動有効化し、peer認証で接続する。remote DBではdatabase/user/権限を利用側で用意し、`.pgpass`形式のruntime `passwordFile`文字列を渡す（inline `password`は使わない）。`services.postgresql`と`services.phpfpm.pools.roundcube`も標準調整先。
- `services.nginx.virtualHosts."<FQDN>"`: RoundcubeのvhostにDAV locationを追加する。`forceSSL` / `enableACME`は共有の強めの既定値false（優先度900）。通常代入で変更可能。nginxのlisten address・portとfirewallは利用側。
- `services.radicale.{user,group,settings,rights}`: 認証はhtpasswd/bcrypt、`<dataDir>/secrets/users`、collection保存先は`<dataDir>/collections`。共有rightsは認証ユーザーにroot一覧参照、自分のprincipalのRW、配下collectionのrwを付与。listener等はnative標準optionで調整する。
- `mailserver.accounts`: 受信account（`sendOnly = false`）すべてにruntimeの`hashedPasswordFile`が必要。メール側の入力は[Mailserver](module-mailserver)の公開namespaceに置く。
- `systemd.services.{radicale-users,radicale}`: secret producerとの起動順・rotation時の再実行/再起動を利用側で調整する。

## 設定例

[共通設定](Home)をimport済みのNixOSホストに追加するnative HTTPS構成例。Groupwareが同じnamespaceのmailserverを有効化し、`host`を既定として継承するため、そのlocal必須入力もすべて渡す。Traefikは使わず、native nginxの証明書設定を明示する。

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
      stateVersion = 5; # 新規例。既存stateは従来の値・移行手順を確認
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

secret管理でbcrypt hash、DKIM private key、Cloudflare tokenをruntimeに配置し、起動前の供給と読取権限を用意する。bcrypt hashの内容やtokenをNix式に書かない。DNS/MXや送信環境、hardware・NixOS stateVersion等は利用側。

local Groupwareの依存先は同じFQDN・同じ所有OSのmailserverに限る。別namespaceや別ホストを選択する独自optionはない。メール証明書は標準`mailserver.x509.useACMEHost`で選び、既定はこのFQDN（[Mailserver](module-mailserver)参照）。

共有moduleで管理しないHTTP endpointをTraefik gatewayに登録する例（gatewayの[Traefik](module-traefik)・[Swarm](module-swarm)設定は別途必要）。共有管理するGroupware OSなら`deploy`を既定trueにし、local入力を含む同じregistryを全OSへ読み込む。非所有OSではhost不一致で実体が作られない:

```nix
modules.public-services."webmail.example.org".groupware = {
  enable = true;
  host = "mailhost";
  deploy = false;
  backendUrl = "http://10.250.0.2:80";
};
```

native nginxへ元のhostnameのHost headerが届くことも確認する。Traefik有効時はlocal登録にも到達可能な`backendUrl`が必要。コンテナの`127.0.0.1`はnativeホストではない。

## 設定の注意

- サービスごとのlocal deploymentは1件まで。FQDNは小文字の有効なDNS label。同一FQDNの有効なmailserver等と`private`を一致させる。1 hostnameにHTTP backendは1つ、同じbackendのpublic/private alias混在は不可。
- 同じregistryを全OSでimportし、所有OSだけをlocal deploymentする。他OSの登録や`deploy = false`はlocalの保存先・secretを要求しない。
- 同一hostname mailserverへの自動enableは`groupware.enable && groupware.deploy`時の通常優先度の代入。`host`は`mkDefault`で継承するが、明示overrideして別OSへ分離したlocal Groupwareは拒否する。利用側の`mailserver.enable = false`等と競合する。mailserverの保存先・account・ACME等が不要になるわけではない。
- Radicale auth生成は全入力を検査してからatomic交換する。対応hashは`$2a$` / `$2b$` / `$2y$`のbcrypt（cost 04–31）、末尾改行は任意。account名のcolon・改行・NULは不可。plain password fileのみや他方式のhashでは受信accountのDAV認証は構成できない。
- `dataDir`はRadicale用のみ。Roundcubeの`/var/lib/roundcube`（des_key等）やPostgreSQLのstateはnative標準moduleの保存先であり、この値へ移動しない。バックアップ・移行時はメール/Radicale/DB/Roundcubeのstateをそれぞれ確認する。
- 元のmail hash・collectionは上書きしない。生成authは`<dataDir>/secrets/users`（root所有、Radicale group、0640）。secret directoryは0750、collectionsはRadicale user/groupの0750。既存データのownership・mountは利用側で確認する。
- `radicale-users.service`が`radicale.service`より先に認証を生成する。同一pathのsecret rotationだけでは再実行を保証しない。secret管理のrestartUnitsやunit順序を設定する。
- nginxは`/.well-known/carddav`・`/.well-known/caldav`を`/radicale/`へredirectし、`/radicale/`を`http://127.0.0.1:5232/`へproxyする。Roundcube CardDAV discoveryは`https://<FQDN>/`。HTTPS終端とRadicale listenerを独自変更する場合は両方を合わせる。
- remote登録はlocal mailserver・Roundcube・Radicaleを作らない。`private`はnative listenerを自動遮断しない。TLS・backend firewall・account rotation・既存stateでの起動は実環境で検証する。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/groupware/default.nix): 公開option、同一FQDNのmailserver依存、local target検査。
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/groupware/nixos.nix): Roundcube package overlay、nginx DAV proxy、Radicale設定・unit。
- [radicale-users.py](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/groupware/radicale-users.py): runtime bcrypt検査・atomic auth生成。
- [test-radicale-users.py](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/groupware/test-radicale-users.py): file mode・group・不正入力時の既存auth保持。
- [server-mail.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/server-mail.nix): 同一namespaceの依存・不正target、local/remote、保存先・unit評価。
