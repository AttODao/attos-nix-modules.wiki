# vaultwarden

単独利用は `modules.vaultwarden.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gatewayを不要にします（localhost既定: 8000）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN連携説明は公開record経由の場合です。

Bitwarden互換のパスワード管理サーバーを標準NixOS `services.vaultwarden`（native systemd）で動かします。NixOS scopeのみで、Home Managerユーザーは不要です。Dockerは使いません。入口のimportは[共通設定](Home)、hostname・proxy・DNSの連携は[公開サービス](module-public-services)を参照してください。

## Packageとバージョン

| 対象 | sourceの既定値 | 固定状況 |
| --- | --- | --- |
| Vaultwarden | 利用ホストのnixpkgsの`pkgs.vaultwarden`（`services.vaultwarden.package`） | 利用側のlockに従う |

既存DBを作ったversionより古いVaultwardenへ戻さないよう、nixpkgsの更新・固定時にversionを確認します。

## 設定項目

ローカル配備は`enable && deploy && host == networking.hostName`のときだけです。別hostの登録や`deploy = false`では保存先・secret・ローカル依存を要求しません。各OSは同じ登録をimportし、通常は`deploy = true`のまま所有hostを選びます。`false`は管理外backendの登録用です。有効な公開登録では`backendUrl = "http://<address>:<port>"`（port明示）が必須です。gatewayのHTTP upstreamであり、所有hostのVaultwardenはこの`<address>:<port>`でlistenします（`ROCKET_ADDRESS`・`ROCKET_PORT`）。

公開時は`modules.public-services."<FQDN>".vaultwarden`内に指定します。

| option | 型 | 既定値 | 必須条件・意味 |
| --- | --- | --- | --- |
| `enable` | `bool` | `false` | このhostnameへの登録を有効化 |
| `deploy` | `bool` | `true` | 所有hostに配備（既定true）。`false`は登録のみ |
| `private` | `bool` | `false` | 公開CNAMEから除外し、Traefikのallowlistで制限 |
| `host` | `nullOr nonEmptyStr` | `null` | 有効時必須。配備所有者の`networking.hostName` |
| `dataDir` | `nullOr absolutePath文字列` | `null` | local配置時必須。`vw-data`を含むroot |
| `environmentFile` | `nullOr absolutePath文字列` | `null` | local配置時必須。credential・mail設定のruntime env |
| `signupsAllowed` | `bool` | `false` | password自己登録の許可。falseではsignup domain whitelistも空にする（environmentFileは生成した設定の後に読まれるため、そこで指定した値が優先） |
| `extraHosts` | hostname→非空address文字列のattrset | `{}` | hostの`networking.hosts`（`/etc/hosts`）へ追加するmapping。SMTPの専用リンク等 |
| `backendUrl` | `nullOr nonEmptyStr` | `null` | 公開登録のみ、有効時必須。`http://<address>:<port>`形式のgateway upstreamかつ所有hostのlisten先 |

local必須値は`enable && deploy && host == networking.hostName`の設定評価時に要求され、無効時・remote登録時には要求されません。ただし指定した値の型検査は無効時にも適用されます。`absolutePath`は引用符付き絶対文字列で、Nix path literal、store内、colon、改行を拒否します。ファイルの存在・内容・権限は実行時にconsumerが用意します。

関連する標準optionは`services.vaultwarden.{package,config,environmentFile}`、`systemd.services.vaultwarden`、`networking.firewall`です。`config`の既定は`DATA_FOLDER = "<dataDir>/vw-data"`、`ROCKET_ADDRESS`/`ROCKET_PORT`（`backendUrl`から導出、単独時`127.0.0.1:8000`）、`CONFIG_FILE = "/dev/null/config.json"`、`DOMAIN`（公開時`https://<FQDN>`、単独時`http://<hostname>:8000`）、`SIGNUPS_ALLOWED = <signupsAllowed>`、false時は`SIGNUPS_DOMAINS_WHITELIST = ""`。各値は`mkDefault`で、通常代入で置換できます。

## 設定例

```nix
{
  networking.hostName = "server"; # hostと一致させる
  modules.public-services."vault.example.org".vaultwarden = {
    enable = true;
    host = "server";
    backendUrl = "http://10.250.0.2:8000";
    dataDir = "/srv/vaultwarden";
    environmentFile = "/run/secrets/vaultwarden.env";
  };
}
```

HTTPS公開には別途[Traefik](module-traefik)、DNS/CNAME連携には[公開サービス](module-public-services)のgateway設定が必要です。このmodule単独では公開listenerを作りません。

remoteの登録だけを行うgatewayでは、保存先・secretはこのサービスからは要求されません（gateway自身の依存は別です）。

```nix
modules.public-services."vault.example.org".vaultwarden = {
  enable = true;
  host = "app-node";
  deploy = false;
  backendUrl = "http://10.0.0.20:8000";
};
```

## 設定の注意

- local配置は各所有host・サービス種別で1件のみ。追加hostnameは`deploy = false`で登録します。FQDNは小文字の有効なDNS labelにします。同じhostnameのHTTP backendの重複・public/private alias制約は[公開サービス](module-public-services)に従います。
- データは`${dataDir}/vw-data`（`DATA_FOLDER`）です。tmpfilesはrootを0755/root:root、`vw-data`を0700/vaultwarden:vaultwardenにします（中身の再帰的なowner修正はしません）。unitには`vw-data`を`ReadWritePaths`として渡します。
- `RequiresMountsFor`は保存rootとenv pathを含みますが、secret producerの完了は保証しません。生成順序とrotation時のrestartを利用側で設定してください。
- SMTP等の固定host mappingはconsumerが`extraHosts."mail.example.org" = "10.250.0.2";`で選択します。host全体の`/etc/hosts`へ入るため、同じhostの他プロセスにも見えます。
- 公開時、`backendUrl`のaddressが`127.x`以外なら、firewallはそのaddress宛てのportだけを開けます。`private = true`はTraefik側の制限です。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/vaultwarden/default.nix): 公開option、singleton、tmpfiles、`services.vaultwarden`設定、hosts、firewall、unit依存を実装。
- [公開サービス共通lib](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/public-services/lib.nix): runtime path・local/remote選択・backend firewall。
- 設定はNixと`environmentFile`だけが正です。`CONFIG_FILE`を読み書きできないpathに向けるため、既存の`vw-data/config.json`は読まれず、adminパネルの設定保存は失敗します（ユーザー管理・招待などの操作は使えます）。adminパネルで保存した設定（SMTP等）は、`config.json`のkeyを大文字化した環境変数名（例: `smtp_host` → `SMTP_HOST`）で`environmentFile`へ移してください。
