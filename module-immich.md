# immich

単独利用は `modules.immich.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gateway/Swarmを不要にします（localhost既定: 2283）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN/Swarm連携説明は公開record経由の場合です。

写真・動画管理のImmichを、server・machine-learning・PostgreSQL・Valkeyの4つのDockerコンテナーで動かすNixOS専用moduleです。既存の保存レイアウトを維持し、利用側から公開名・保存先・runtime envを受け取ります。Home Manager設定はなく、ローカル配備時は[Docker](module-docker)・[Swarm](module-swarm)を自動有効化します。

共有importは[共通設定](Home)、公開名とgatewayの設定は[公開サービス](module-public-services)を参照してください。

## Packageとバージョン

ホストのnative Immich packageではなく次のOCI imageを使用します。

| コンテナー | image（ソースの既定値） | 固定状況 |
| --- | --- | --- |
| `immich-server` | `ghcr.io/immich-app/immich-server:v3.2.4@sha256:d317916b28090c33eb36b308464ea391f8b7df1d850fcfea227a39ec879718c2` | v3.2.4、digest固定 |
| `immich-machine-learning` | `ghcr.io/immich-app/immich-machine-learning:v3.2.4@sha256:e16c2f166a8174901959fdf85e2e4c7bd1ebc4b37e0b6655de97c41408a260c4` | v3.2.4、digest固定 |
| `immich-database` | `ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0@sha256:bcf63357191b76a916ae5eb93464d65c07511da41e3bf7a8416db519b40b1c23` | PostgreSQL 14 / VectorChord 0.4.3 / pgvectors 0.2.0のtag、digest固定 |
| `immich-redis` | `docker.io/valkey/valkey:9.1.2@sha256:418652cfb58ef879d4978c33553735d7147016032d5aefaa14c828e611eb9dfd` | Valkey 9.1.2、digest固定（unit名はredisを維持） |

network scriptで使う`pkgs.docker`等は、利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）。ホストのversionは次のように評価できます。package versionの評価のみで、OCI起動の検証ではありません。

```sh
nix eval --impure --expr '(import <nixpkgs> {}).docker.version'
```

## 設定項目

ローカル配備は`enable && deploy && host == networking.hostName`のときだけです。別hostの登録や`deploy = false`では保存先・secret・ローカル依存を要求しません。各OSは同じ登録をimportし、通常は`deploy = true`のまま所有hostを選びます。`false`は管理外backendの登録用です。HTTP経路は内部の`http://immich-server:2283`で固定され、任意endpoint用の独自optionはありません。gatewayから同じ`traefik` overlay上のbackendに到達できる構成が前提です。
同種OCIサービスの内部名は共通なので、FQDNごとに別hostのbackendを分離する仕組みではありません。

全optionは`modules.public-services."<FQDN>".immich`以下です。`modules.immich.enable`というglobal aliasはありません。

| option | 型 | 既定値 | 用途・必須条件 |
| --- | --- | --- | --- |
| `enable` | bool | `false` | 公開サービス登録を有効化 |
| `deploy` | bool | `true` | 所有hostに配備（既定true）。`false`は登録のみ |
| `private` | bool | `false` | 公開CNAMEから除外し、Traefikでallowlist制限 |
| `host` | null またはnonEmptyStr | `null` | 有効時必須。配備所有者の`networking.hostName` |
| `dataDir` | null または絶対runtime path文字列 | `null` | `enable && deploy && host == networking.hostName`の評価時に必須。`library/postgres/redis/model-cache`のroot |
| `environmentFile` | null または絶対runtime path文字列 | `null` | `enable && deploy && host == networking.hostName`の評価時に必須。DB credential等のruntime env |

型・path検査は値を指定すれば無効時にも適用されます。ローカルでは標準OCI既定値を上書きしても、`dataDir`と`environmentFile`は引き続き必要です。remote登録ではどちらも要求せず、local unit・依存を生成しません。

関連する標準NixOS option:

- `virtualisation.oci-containers.containers.<上記コンテナー名>.{image,environmentFiles,volumes,networks,dependsOn,extraOptions,autoRemoveOnStop}`。本moduleの値は`mkDefault`なので通常代入で上書きできます。追加の`environment`・`user`・GPU/device設定等も標準optionで指定します。
- `systemd.tmpfiles.settings."10-immich".<path>.d.{mode,user,group}`は`mkDefault`。保存先のpermissionを調整できます。
- `systemd.services.{docker-network-immich,docker-immich-server,docker-immich-database,docker-immich-redis,docker-immich-machine-learning}`の順序・mount要件、`virtualisation.docker.{dataRoot,autoPrune}`、`networking.firewall`。

## 設定例

[共通設定](Home)の入口をimport済みとします。[Swarm](module-swarm)のrole・役割別入力が前提で、managerの必須入力を含めた例です。IPとnetworkはホスト・既存clusterに合わせます。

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

  modules.public-services."photos.example.org".immich = {
    enable = true;
    host = "server";
    dataDir = "/srv/immich";
    environmentFile = "/run/secrets/immich.env";
  };
}
```

runtime envは利用側で配置し、使用imageが要求するDB名・ユーザー・password・接続先等を整合させます。moduleはenvの内容を生成・検査しません。DBのnetwork aliasは`database`、Valkeyのaliasは`redis`です。認証情報をNix式やstoreへ埋め込まないでください。secret producerの起動順序も利用側の責務です。

Web公開には別途[Traefik](module-traefik)・DNS・証明書が必要です。[公開サービス](module-public-services)の設定を併用します。このmoduleだけではgatewayを有効化せず、ホストへ2283を直接publishする設定もありません。

配備なしの登録例（管理外backendが同じoverlayから到達できること）:

```nix
modules.public-services."photos.example.org".immich = {
  enable = true;
  host = "app-node";
  deploy = false;
};
```

## 設定の注意

- pathは`"/srv/immich"`のような絶対runtime文字列です。Nixパスリテラル、store内、colon・改行を含むpathは拒否されます。存在・権限・復号・rotation後のコンテナー再起動は利用側で管理します。
- FQDNは小文字の有効なDNS labelで、無効時も検査されます。同じhostnameの有効サービスはvisibilityを一致させ、HTTP backendは1件のみ。同一backendのpublic/private alias混在も不可です。`private`利用時はgatewayのallowlistも設定します。
- Immichのローカル配備は各所有hostで1件まで。remote登録は追加可能です。`deploy = false`でlocalコンテナー、network unit、tmpfiles、Docker/Swarm依存、必須secretは発生しません。
- mountは`library:/data`、`postgres:/var/lib/postgresql/data`、`redis:/data`、`model-cache:/cache`です（各pathの先頭は`dataDir`）。既定directoryはroot:rootで、redisは0700、その他は0755。既存DB・libraryのownershipを確認し、移行前のバックアップとversion間のDB migrationを別途計画してください。
- server・DB・machine-learningは同じ`environmentFile`を参照します。Valkeyは参照しません。DBには`--shm-size=128mb`を設定します。serverの`dependsOn`はDBとValkeyであり、machine-learningへの依存やアプリケーションのhealth/readiness保証ではありません。
- 私設bridge `immich`はcreate-onlyです。既存networkを再構成せず、各コンテナー起動前にもinspectしてprune後の欠落を補います。serverのみ`traefik` overlayにも接続します。restart policyは全4コンテナーで`unless-stopped`、`autoRemoveOnStop = false`です。
- `RequiresMountsFor`は保存rootを含みますが、Immich unitではenvファイルのsecret生成完了を保証しません。secret管理側の依存・restart連携を別途設定してください。
- GPU・hardware acceleration・unfree許可・追加library mountは利用側で管理します。Docker/Swarm依存の通常優先度`true`と通常優先度`false`は競合します。HMユーザーは不要です。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/immich/default.nix): 公開option・singleton検査・Docker/Swarm依存。
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/immich/nixos.nix): tmpfiles・network unit・4つのOCI定義。
- [ensure-network.sh](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/immich/ensure-network.sh)・[test-ensure-network.py](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/immich/test-ensure-network.py): fake Dockerで既存・作成・競合・失敗・prune後の再検査を確認。
- [共通networkテスト](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/forgejo/test-networks.py)。
- [tests/public-apps-heavy.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/public-apps-heavy.nix): image・mount・remote/無効時の分離・必須値・型・singleton・依存・標準optionの上書き等。
- [tests/public-services.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/public-services.nix): 共通namespace・gatewayの評価テスト。

評価・fake CLIテストの成功は、imageのbuild・実データ起動・写真処理・実機動作の保証ではありません。consumer移行・rebuild・適用は別作業です。
