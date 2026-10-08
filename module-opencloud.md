# opencloud

単独利用は `modules.opencloud.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gateway/Swarmを不要にします（localhost既定: 9200）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN/Swarm連携説明は公開record経由の場合です。

OpenCloud serverをDockerで動かすNixOS専用moduleです。公開URLは登録したFQDNから導出し、利用側が指定する保存root内の既存`config/`・`data/`を維持します。ローカル配備では[Docker](module-docker)・[Swarm](module-swarm)を自動有効化します。Home Manager設定やログインユーザー作成はなく、デスクトップ用の[OpenCloud client](module-opencloud-client)とは別機能です。

共有moduleの入口は[共通設定](Home)、公開名・gatewayの仕組みは[公開サービス](module-public-services)を参照してください。

## Packageとバージョン

| 対象 | ソースの既定値 | 固定状況 |
| --- | --- | --- |
| `opencloud`コンテナー | `opencloudeu/opencloud-rolling:latest` | rollingのfloating tag、未固定。digest指定なし |
| directory準備 | `pkgs.coreutils` | ホスト依存 |
| Docker実行基盤 | `pkgs.docker`等 | ホスト依存 |

ホストpackageは、利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）。image内のOpenCloud versionは`latest`からは特定できません。ホスト側のpackage versionは利用環境で評価できます。

```sh
nix eval --impure --expr 'let pkgs = import <nixpkgs> {}; in { docker = pkgs.docker.version; coreutils = pkgs.coreutils.version; }'
```

この評価はホストpackageだけが対象で、pullしたimageの実体や実機動作の確認ではありません。imageは標準OCI optionで固定tag/digestへ上書き可能です。既定`pull = "always"`で、共有Docker設定はactivation時に稼働中の`:latest` unitだけを`try-restart`します。

## 設定項目

ローカル配備は`enable && deploy && host == networking.hostName`のときだけです。別hostの登録や`deploy = false`では保存先・secret・ローカル依存を要求しません。各OSは同じ登録をimportし、通常は`deploy = true`のまま所有hostを選びます。`false`は管理外backendの登録用です。HTTP経路は内部の`http://opencloud:9200`で固定され、任意endpoint用の独自optionはありません。gatewayから同じ`traefik` overlay上のbackendに到達できる構成が前提です。
同種OCIサービスの内部名は共通なので、FQDNごとに別hostのbackendを分離する仕組みではありません。

すべて`modules.public-services."<FQDN>".opencloud`以下に指定します。`modules.opencloud.enable`というglobal aliasはありません。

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

指定した値の型・path検査は無効時も適用されます。無効または`deploy = false`では保存先・secret・UID/GIDは不要で、local unit・依存も生成しません。

関連する標準NixOS option:

- `virtualisation.oci-containers.containers.opencloud`の`image`、`pull`、`user`、environment各値、`entrypoint`、`cmd`、`environmentFiles`、`volumes`、`networks`、`extraOptions`、`autoRemoveOnStop`はフィールドごとに`mkDefault`です。通常代入でscalar/listの既定値を置換でき、container全体のwrapperや`mkForce`は不要です。既定userは`"${uid}:${gid}"`。必要な依存enable・unit順序/mount要件は保持します。
- `systemd.services.{opencloud-prepare,docker-opencloud}`、`systemd.tmpfiles.rules`、`virtualisation.docker.{dataRoot,autoPrune}`、`networking.firewall`。保存先の準備scriptもownershipを設定するので、tmpfilesだけ変更しても起動時には元のuid/gid/modeで準備されます。

## 設定例

[共通設定](Home)の入口をimport済みのNixOS設定です。[Swarm](module-swarm)のrole・役割別入力が前提で、下例にはmanagerの必須入力も含みます。IP・subnet・UID/GIDは既存ホストに合わせます。

```nix
{ ... }:
{
  networking.hostName = "server"; # hostと一致させる
  modules.swarm = {
    role = "manager";
    advertiseAddress = "10.250.0.1";
    networkSubnet = "10.251.0.0/24";
    networkGateway = "10.251.0.1";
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

credentialと初期化に必要なenvは利用側のsecret管理で起動前に配置します。秘密の内容はNix式に記述せず、既存config・ユーザー・データの移行と保護も利用側で行います。Web公開には別途[Traefik](module-traefik)・DNS・証明書を[公開サービス](module-public-services)に従って設定してください。このmoduleだけではgatewayを有効化せず、9200をホストに直接publishする設定もありません。

remote登録だけの場合:

```nix
modules.public-services."cloud.example.org".opencloud = {
  enable = true;
  host = "app-node";
  deploy = false;
};
```

## 設定の注意

- `dataDir/environmentFile`は引用符付き絶対runtime文字列です。Nixパスリテラル、store内、colon・改行入りのpathは拒否されます。存在・復号・permission・secret producerとの順序・rotation後の再起動は利用側が管理します。
- FQDNは小文字の有効なDNS labelで指定し、無効時も検査されます。同じhostnameの有効サービスはvisibilityを一致させ、HTTP backendは1つにします。同一backendのpublic/private alias混在も不可です。private routeにはgatewayのallowlist設定が必要です。
- OpenCloudのローカル配備は各所有hostで1件まで、remote登録は追加可能です。`deploy = false`は保存先・secret・UID/GID・local unit・Docker/Swarm依存を要求しません。
- rootは0700/root:root、`config/`と`data/`は0700/指定uid:gidです。tmpfilesと`opencloud-prepare`がdirectoryを準備します。既存データ内部の再帰的ownership修正やmigrationは行いません。変更前にバックアップ・imageの実行user・親directoryのアクセスを確認します。
- mountは`${dataDir}/config:/etc/opencloud`、`${dataDir}/data:/var/lib/opencloud`、localtimeのread-only mount。コンテナーは`/bin/sh -c`で`printf 'no\n' | opencloud init || true; exec opencloud server`を実行します。非対話初期化で既存設定の上書きを断りますが、initの失敗も無視するためserver起動成功を保証しません。
- 既定`OC_URL`は登録FQDNのHTTPS URL、`PROXY_HTTP_ADDR = "0.0.0.0:9200"`、`PROXY_TLS = "false"`でgateway側のTLS終端を想定します。`OC_CONFIG_DIR = "/etc/opencloud"`、`OC_DATA_DIR = "/var/lib/opencloud"`、timezoneは`Asia/Tokyo`。
- 既定`OC_SHARING_PUBLIC_SHARE_MUST_HAVE_PASSWORD = "false"`です。共有linkのpolicyは利用側で検討してください。`PROXY_TLS = false`は内部HTTPの設定であり、証明書検証を無効化するoptionはこのmoduleにありません。
- コンテナーは`traefik` overlayへ接続し、networkとprepare unitを`wants/after`で待ちます（`requires`による成功保証ではありません）。`RequiresMountsFor`は保存rootとenv pathを含みますが、secret生成の完了は別途管理します。restart policyは`always`、`autoRemoveOnStop = false`。
- rolling `latest`はactivationで更新され得ます。DB/config互換性・rollbackを事前に確認してください。Docker autoPruneは共有既定weeklyです。Docker/Swarm依存の通常優先度`true`は通常優先度`false`と競合し、HMユーザーは不要です。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/opencloud/default.nix): 公開option・singleton検査・依存、tmpfiles/prepare unit、OCI定義。
- [tests/public-apps.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/public-apps.nix): image/pull/user/mount/command、標準environmentの上書き、remote/無効時の分離、headless利用、必須値を評価。
- [tests/public-services.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/public-services.nix): hostname・HTTP route・visibility・latest activation等の共通評価テスト。

評価成功はimageのbuild・初期化成功・既存データでの起動・共有linkの実機動作を保証しません。consumer移行・rebuild・実機適用は別作業です。
