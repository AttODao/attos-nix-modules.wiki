# vaultwarden

単独利用は `modules.vaultwarden.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gateway/Swarmを不要にします（localhost既定: 8000）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN/Swarm連携説明は公開record経由の場合です。

Bitwarden互換のパスワード管理サーバーをDocker OCI containerとして配置します。NixOS scopeのみで、Home Managerユーザーは不要です。local deploymentで[Docker](module-docker)・[Swarm](module-swarm)を自動有効化します。入口のimportは[共通設定](Home)、hostname・proxy・DNSの連携は[公開サービス](module-public-services)を参照してください。

## Packageとバージョン

| 対象 | sourceの既定値 | 固定状況 |
| --- | --- | --- |
| Vaultwarden OCI | `vaultwarden/server:latest` | 未固定（floating tag）、`pull = "always"` |
| Docker・systemd等のホストpackage | 利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない） | 利用側のlockに従う |

OCIのimageは`lib.mkDefault`で、標準optionから上書きできます。利用ホストのDocker版の確認例（`HOST`を置換）:

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.pkgs.docker.version'
```

## 設定項目

ローカル配備は`enable && deploy && host == networking.hostName`のときだけです。別hostの登録や`deploy = false`では保存先・secret・ローカル依存を要求しません。各OSは同じ登録をimportし、通常は`deploy = true`のまま所有hostを選びます。`false`は管理外backendの登録用です。HTTP経路は内部の`http://vaultwarden:80`で固定され、任意endpoint用の独自optionはありません。gatewayから同じ`traefik` overlay上のbackendに到達できる構成が前提です。
同種OCIサービスの内部名は共通なので、FQDNごとに別hostのbackendを分離する仕組みではありません。

すべて`modules.public-services."<FQDN>".vaultwarden`内に指定します。`modules.vaultwarden.enable`というglobal optionはありません。

| option | 型 | 既定値 | 必須条件・意味 |
| --- | --- | --- | --- |
| `enable` | `bool` | `false` | このhostnameへの登録を有効化 |
| `deploy` | `bool` | `true` | 所有hostに配備（既定true）。`false`は登録のみ |
| `private` | `bool` | `false` | 公開CNAMEから除外し、Traefikのallowlistで制限 |
| `host` | `nullOr nonEmptyStr` | `null` | 有効時必須。配備所有者の`networking.hostName` |
| `dataDir` | `nullOr absolutePath文字列` | `null` | local配置時必須。既存`vw-data`を含むroot |
| `environmentFile` | `nullOr absolutePath文字列` | `null` | local配置時必須。credential・mail設定のruntime env |
| `extraHosts` | hostname→非空address文字列のattrset | `{}` | containerの追加host mapping。SMTPの専用リンク等 |

local必須値は`enable && deploy && host == networking.hostName`の設定評価時に要求され、無効時・remote登録時には要求されません。ただし指定した値の型検査は無効時にも適用されます。`absolutePath`は引用符付き絶対文字列で、Nix path literal、store内、colon、改行を拒否します。ファイルの存在・内容・権限は実行時にconsumerが用意します。

関連する標準optionは`virtualisation.oci-containers.containers.vaultwarden.{image,pull,environment,environmentFiles,volumes,extraOptions}`、`virtualisation.docker.{dataRoot,autoPrune}`、`systemd.services.docker-vaultwarden`です。`environment.TZ`の既定は`"Asia/Tokyo"`。OCIの各既定値（`autoRemoveOnStop`・listを含む）はフィールドごとの`mkDefault`で、通常代入で置換できます。必要な依存enable・unit順序/mount要件は保持します。

## 設定例

[共通設定](Home)の共有moduleをimport済みのNixOS設定です。local配置には[Swarm](module-swarm)のrole別入力が必要です。以下はmanagerの例で、アドレス・subnetはホストのネットワークに合わせて置換します。

```nix
{
  networking.hostName = "server"; # hostと一致させる
  modules.swarm = {
    role = "manager";
    advertiseAddress = "10.250.0.1";
    networkSubnet = "10.251.0.0/24";
    networkGateway = "10.251.0.1";
  };
  modules.public-services."vault.example.org".vaultwarden = {
    enable = true;
    host = "server";
    dataDir = "/srv/vaultwarden";
    environmentFile = "/run/secrets/vaultwarden.env";
  };
}
```

実行前にenvを安全に配置し、必要なVaultwardenの設定を供給してください。HTTPS公開には別途[Traefik](module-traefik)、DNS/CNAME連携には[公開サービス](module-public-services)のgateway設定が必要です。このmodule単独では公開listenerを作りません。

remoteの登録だけを行うgatewayでは、保存先・secret・Swarm入力はこのサービスからは要求されません（gateway自身の依存は別です）。

```nix
modules.public-services."vault.example.org".vaultwarden = {
  enable = true;
  host = "app-node";
  deploy = false;
};
```

## 設定の注意

- local配置は各所有host・サービス種別で1件のみ。追加hostnameは`deploy = false`で登録します。FQDNは小文字の有効なDNS labelにします。同じhostnameのvisibility統一、HTTP backendの重複・public/private alias制約は[公開サービス](module-public-services)に従います。
- `dataDir`そのものではなく`${dataDir}/vw-data`がcontainerの`/data`です。rootは0755、`vw-data`は0700、root所有で作成されます。既存データ・認証・backup・ownershipの移行はconsumerの責務です。
- secretをNix式へ埋め込まず、envはruntimeファイルで供給します。`RequiresMountsFor`はsecret producerの完了を保証しません。生成順序とrotation時のrestartを利用側で設定してください。
- `:latest`は未固定です。Docker共通設定はactivation時に稼働中unitのみ`try-restart`し、再起動時にpullします。週次pruneも既定有効です。再現性・更新検証が必要ならimageをversion/digestで固定してください。
- SMTP等の固定host mappingはconsumerが`extraHosts."mail.example.org"="10.250.0.2";`で選択します。共有側で`--add-host`へ変換し、restart設定を保持します。秘密の値を指定するoptionではありません。
- containerは`traefik` overlayへ接続し、`--restart=unless-stopped`、`autoRemoveOnStop = false`を使用します。native NixOSの`services.vaultwarden`は有効化しません。
- `private = true`はTraefik側の制限です。直接backendへ届く経路のfirewall、Swarm通信のLAN-only許可、管理権限はconsumerが管理します。依存のenableを通常代入で`false`にすると競合します。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/vaultwarden/default.nix): 公開option、singleton、tmpfiles、OCI・unit依存を実装。
- [公開サービス共通lib](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/public-services/lib.nix): runtime path・local/remote選択。
- [Docker実装](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/docker/nixos.nix): latest更新・prune。
- [public-apps評価テスト](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/public-apps.nix): image、保存先、secret、remote時の依存抑制、必須値・singletonを検証。

評価手順は[共通設定](Home)参照。評価成功だけではimageのbuild・実機での起動や既存データの移行成功を保証しません。
