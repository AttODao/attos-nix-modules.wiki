# opencloud

単独利用は `modules.opencloud.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gatewayを不要にします（localhost既定: 9200）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN連携説明は公開record経由の場合です。

OpenCloud serverを標準NixOS `services.opencloud`（native systemd）で動かすNixOS専用moduleです。公開URLは登録したFQDNから導出し、利用側が指定する保存root内の既存`config/`・`data/`を維持します。Dockerは使いません。Home Manager設定やログインユーザー作成はなく、デスクトップ用の[OpenCloud client](module-opencloud-client)とは別機能です。

## Packageとバージョン

既定packageは`attopkgs.opencloud`（rolling release）で、`services.opencloud.package`で変更できます。利用ホストのnixpkgsの`opencloud`が9.0.0未満の間は、そのnixpkgsの`generic.nix`で9.0.0（web assetsはupstreamが同梱する版）を組み、9.0.0以上になったらnixpkgsの`pkgs.opencloud`をそのまま使います。versionとhashは共有repoの`packages/by-name/op/opencloud/package.nix`を参照してください。既存dataを作ったrolling版より古いversion（production版を含む）へ戻さないよう、nixpkgsの更新・固定時にversionを確認します。

8.x から 9.x への更新では、8.x の`opencloud.yaml`のまま起動し、guest linkは無効のままです。thumbnailのcacheは`<dataDir>/data/thumbnails/cache`へ移り、旧`thumbnails/files`は使われなくなります（起動確認後に削除できます）。`opencloud.yaml`にthumbnail設定を書いている場合は`webdav: thumbnails:`へ移し、`GRAPH_SPACES_DEFAULT_QUOTA`は`OC_SPACES_DEFAULT_QUOTA`へ改名します。guest linkを使う場合は、upstreamの[9.x upgrade手順](https://docs.opencloud.eu/docs/next/admin/maintenance/upgrade/upgrade-9.x.x)どおり`opencloud init --diff`のpatchを`config/opencloud.yaml`へ当て、`OC_ENABLE_GUEST_LINKS=true`とSMTPを設定します。

## 設定項目

ローカル配備は`enable && deploy && host == networking.hostName`のときだけです。別hostの登録や`deploy = false`では保存先・secret・ローカル依存を要求しません。各OSは同じ登録をimportし、通常は`deploy = true`のまま所有hostを選びます。`false`は管理外backendの登録用です。有効な公開登録では`backendUrl = "http://<address>:<port>"`（port明示）が必須です。gatewayのHTTP upstreamであり、所有hostのOpenCloudはこの`<address>:<port>`でlistenします。

すべて`modules.public-services."<FQDN>".opencloud`以下に指定します。

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.opencloud.dataDir` | null or string | `null` | Service root holding config/ (opencloud.yaml, used as OC_CONFIG_DIR) and data/ (the state directory); required when deployed locally. |
| `modules.opencloud.enable` | boolean | `false` | Whether to enable OpenCloud server. |
| `modules.opencloud.environmentFile` | null or string | `null` | Runtime environment file for OpenCloud with its credentials (for example the initial admin password); required when deployed locally. |
| `modules.opencloud.hostname` | string matching the pattern [a-zA-Z0-9]([a-zA-Z0-9.-]*[a-zA-Z0-9])? | `"localhost"` | Hostname advertised by the standalone service; does not register DNS or a proxy route. |
| `modules.public-services.<name>.opencloud.backendUrl` | null or non-empty string | `null` | HTTP upstream reachable by the gateway, with an explicit port (for example http://10.250.0.2:3000); required when enabled. The owner publishes the service on this address and port. |
| `modules.public-services.<name>.opencloud.dataDir` | null or string | `null` | Service root holding config/ (opencloud.yaml, used as OC_CONFIG_DIR) and data/ (the state directory); required when deployed locally. |
| `modules.public-services.<name>.opencloud.deploy` | boolean | `true` | Deploy on the owner host when enabled. False explicitly registers an externally managed endpoint without creating local dependencies or units. |
| `modules.public-services.<name>.opencloud.enable` | boolean | `false` | Whether to enable OpenCloud server. |
| `modules.public-services.<name>.opencloud.environmentFile` | null or string | `null` | Runtime environment file for OpenCloud with its credentials (for example the initial admin password); required when deployed locally. |
| `modules.public-services.<name>.opencloud.host` | null or non-empty string | `null` | Owner's networking.hostName, required when enabled. Every fleet configuration imports the same registry; only this host deploys the service. |
| `modules.public-services.<name>.opencloud.private` | boolean | `false` | Restrict this service's gateway HTTP/TCP routes to the configured private networks. The hostname is excluded from public CNAMEs only when every enabled service on it is private. |
| `modules.public-services.<name>.opencloud.privateExtraNetworks` | list of non-empty string | `[ ]` | Additional source ranges admitted to this service's private HTTP gateway routes on top of modules.traefik.privateNetworks; requires private = true. Does not change TCP routes. |

<!-- attos-options:end -->

指定した値の型・path検査は無効時も適用されます。

関連する標準NixOS option:

- `services.opencloud.{package,environment,settings,user,group}`。本moduleの`environment`値は`mkDefault`なので通常代入で上書きできます。
- `systemd.services.{opencloud,opencloud-init-config}`、`networking.firewall`。

## 設定例

```nix
{ ... }:
{
  networking.hostName = "server"; # hostと一致させる

  modules.public-services."cloud.example.org".opencloud = {
    enable = true;
    host = "server";
    backendUrl = "http://10.250.0.2:9200";
    dataDir = "/srv/opencloud";
    environmentFile = "/run/secrets/opencloud.env";
  };

  # 公開shareにpasswordを必須とする任意の調整
  services.opencloud.environment.OC_SHARING_PUBLIC_SHARE_MUST_HAVE_PASSWORD = "true";
}
```

Web公開には別途[Traefik](module-traefik)・DNS・証明書を[公開サービス](module-public-services)に従って設定してください。このmoduleだけではgatewayを有効化しません。公開時は`backendUrl`のaddress:port、単独時は`127.0.0.1:9200`でlistenします。

remote登録だけの場合:

```nix
modules.public-services."cloud.example.org".opencloud = {
  enable = true;
  host = "app-node";
  deploy = false;
  backendUrl = "http://10.0.0.20:9200";
};
```

## 設定の注意

- `dataDir/environmentFile`は引用符付き絶対runtime文字列です。Nixパスリテラル、store内、colon・改行入りのpathは拒否されます。
- FQDNは小文字の有効なDNS labelで指定し、無効時も検査されます。同じhostnameのHTTP backendは1つにします。同一backendのpublic/private alias混在も不可です。private routeにはgatewayのallowlist設定が必要です。
- OpenCloudのローカル配備は各所有hostで1件まで、remote登録は追加可能です。`deploy = false`は保存先・secret・local unitを要求しません。
- `stateDir`は`${dataDir}/data`、`OC_CONFIG_DIR`は`${dataDir}/config`（既存`opencloud.yaml`を使い、`/etc/opencloud`は使いません）。tmpfilesはrootを0755/root:root、`config/`を0700/opencloud:opencloudにします。既存データ内部の再帰的ownership修正やmigrationは行わないため、所有者は`services.opencloud.user`（既定`opencloud`）に合わせます。
- 既定`OC_URL`は登録FQDNのHTTPS URL、`PROXY_TLS = "false"`でgateway側のTLS終端を想定し、`OC_INSECURE = "false"`で証明書検証を維持します。既定`OC_SHARING_PUBLIC_SHARE_MUST_HAVE_PASSWORD = "false"`です。
- 公開時、`backendUrl`のaddressが`127.x`以外なら、firewallはそのaddress宛てのportだけを開けます。`opencloud`は`network-online.target`の後に起動し、`opencloud`・`opencloud-init-config`は保存rootのmountを待ちます。`RequiresMountsFor`はenv pathも含みますが、secret生成の完了は別途管理します。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/opencloud/default.nix): 公開option・singleton検査、`services.opencloud`設定、tmpfiles、mount要件、firewall。
