# opencloud

単独利用は `modules.opencloud.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gateway/Swarmを不要にします（localhost既定: 9200）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN/Swarm連携説明は公開record経由の場合です。

OpenCloud serverをDockerで動かすNixOS専用moduleです。公開URLは登録したFQDNから導出し、利用側が指定する保存root内の既存`config/`・`data/`を維持します。ローカル配備では[Docker](module-docker)（公開record経由では[Swarm](module-swarm)も）を自動有効化します。Home Manager設定やログインユーザー作成はなく、デスクトップ用の[OpenCloud client](module-opencloud-client)とは別機能です。

## Packageとバージョン

| 対象 | ソースの既定値 | 固定状況 |
| --- | --- | --- |
| `opencloud`コンテナー | `opencloudeu/opencloud-rolling:8.1.0@sha256:8fc64ca861739cc62095cd558814f2eba6a90acf5998d884e439b33a47875da8` | 8.1.0、tag・digest固定 |

更新時はversionとregistry index digestを一緒に差し替えます。imageは標準OCI optionで上書き可能です。既定`pull = "always"`です。固定tagのため共有Dockerの`:latest`向けactivation再起動の対象ではありません。

## 設定項目

ローカル配備は`enable && deploy && host == networking.hostName`のときだけです。別hostの登録や`deploy = false`では保存先・secret・ローカル依存を要求しません。各OSは同じ登録をimportし、通常は`deploy = true`のまま所有hostを選びます。`false`は管理外backendの登録用です。HTTP upstreamは`backendUrl = null`なら内部の`http://opencloud:9200`で、gatewayが同じ`backend-opencloud` overlayへ参加する構成が前提です。`deploy = false`の登録では`backendUrl`が必須です。
同種OCIサービスの内部名は共通なので、FQDNごとに別hostのbackendを分離する仕組みではありません。

すべて`modules.public-services."<FQDN>".opencloud`以下に指定します。

| option | 型 | 既定値 | 用途・必須条件 |
| --- | --- | --- | --- |
| `enable` | bool | `false` | 公開サービス登録を有効化 |
| `deploy` | bool | `true` | 所有hostに配備（既定true）。`false`は登録のみ |
| `private` | bool | `false` | 公開CNAMEから除外し、Traefikでallowlist制限 |
| `host` | null またはnonEmptyStr | `null` | 有効時必須。配備所有者の`networking.hostName` |
| `dataDir` | null または絶対runtime path文字列 | `null` | `enable && deploy && host == networking.hostName`の評価時に必須。`config/`・`data/`を含む保存root |
| `environmentFile` | null または絶対runtime path文字列 | `null` | `enable && deploy && host == networking.hostName`の評価時に必須。credential等のruntime env |
| `uid` | null またはunsigned int（0以上） | `null` | `enable && deploy && host == networking.hostName`の評価時に必須。directory ownerとコンテナー実行UID |
| `gid` | null またはunsigned int（0以上） | `null` | `enable && deploy && host == networking.hostName`の評価時に必須。directory groupとコンテナー実行GID |
| `backendUrl` | null またはnonEmptyStr | `null` | 明示HTTP(S) upstream。`deploy = false`時必須、nullは内部OCI DNS |

指定した値の型・path検査は無効時も適用されます。

関連する標準NixOS option:

- `virtualisation.oci-containers.containers.opencloud`の`image`、`pull`、`user`、environment各値、`entrypoint`、`cmd`、`environmentFiles`、`volumes`、`networks`、`extraOptions`、`autoRemoveOnStop`はフィールドごとに`mkDefault`です。既定userは`"${uid}:${gid}"`。必要な依存enable・unit順序/mount要件は保持します。
- `systemd.services.{opencloud-prepare,docker-opencloud}`、`systemd.tmpfiles.rules`、`virtualisation.docker.{dataRoot,autoPrune}`、`networking.firewall`。`opencloud-prepare`は保存rootのmount後に同じtmpfiles rulesを`systemd-tmpfiles --create --prefix=<root>`で再適用するだけなので、uid/gid/modeはtmpfiles rulesが正です。

## 設定例

[Swarm](module-swarm)のrole・役割別入力が前提で、下例にはmanagerの必須入力も含みます。

```nix
{ ... }:
{
  networking.hostName = "server"; # hostと一致させる
  modules.swarm = {
    role = "manager";
    advertiseAddress = "10.250.0.1";
  };

  modules.public-services."cloud.example.org".opencloud = {
    enable = true;
    host = "server";
    dataDir = "/srv/opencloud";
    environmentFile = "/run/secrets/opencloud.env";
    uid = 1400;
    gid = 1400;
  };

  # 公開shareにpasswordを必須とする任意の調整
  virtualisation.oci-containers.containers.opencloud.environment
    .OC_SHARING_PUBLIC_SHARE_MUST_HAVE_PASSWORD = "true";
}
```

Web公開には別途[Traefik](module-traefik)・DNS・証明書を[公開サービス](module-public-services)に従って設定してください。このmoduleだけではgatewayを有効化せず、公開時は9200をホストに直接publishしません（単独時のみ`127.0.0.1:9200`）。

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
- FQDNは小文字の有効なDNS labelで指定し、無効時も検査されます。同じhostnameの有効サービスはvisibilityを一致させ、HTTP backendは1つにします。同一backendのpublic/private alias混在も不可です。private routeにはgatewayのallowlist設定が必要です。
- OpenCloudのローカル配備は各所有hostで1件まで、remote登録は追加可能です。`deploy = false`は保存先・secret・UID/GID・local unit・Docker/Swarm依存を要求しません。
- rootは0700/root:root、`config/`と`data/`は0700/指定uid:gidです。tmpfiles rules（boot時と、mount後の`opencloud-prepare`による再適用）がdirectoryを準備します。既存データ内部の再帰的ownership修正やmigrationは行いません。
- mountは`${dataDir}/config:/etc/opencloud`、`${dataDir}/data:/var/lib/opencloud`、localtimeのread-only mount。コンテナーは`/bin/sh -c`で`printf 'no\n' | opencloud init || true; exec opencloud server`を実行します。非対話初期化で既存設定の上書きを断りますが、initの失敗も無視するためserver起動成功を保証しません。
- 既定`OC_URL`は登録FQDNのHTTPS URL、`PROXY_HTTP_ADDR = "0.0.0.0:9200"`、`PROXY_TLS = "false"`でgateway側のTLS終端を想定します。`OC_CONFIG_DIR = "/etc/opencloud"`、`OC_DATA_DIR = "/var/lib/opencloud"`、timezoneは`Asia/Tokyo`。
- 既定`OC_SHARING_PUBLIC_SHARE_MUST_HAVE_PASSWORD = "false"`です。`PROXY_TLS = false`は内部HTTPの設定であり、証明書検証を無効化するoptionはこのmoduleにありません。
- コンテナーは`backend-opencloud` overlay（単独時`local-services` bridge）へ接続し、networkとprepare unitを`wants/after`で待ちます（`requires`による成功保証ではありません）。`RequiresMountsFor`は保存rootとenv pathを含みますが、secret生成の完了は別途管理します。restart policyは`always`、`autoRemoveOnStop = false`。
- Docker autoPruneは共有既定weeklyです。Docker/Swarm依存の通常優先度`true`は通常優先度`false`と競合します。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/opencloud/default.nix): 公開option・singleton検査・依存、tmpfiles rulesと再適用unit、OCI定義。
