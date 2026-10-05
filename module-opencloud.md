# opencloud

OpenCloud serverをDockerで動かすNixOS専用moduleです。公開URLは登録したFQDNから導出し、利用側が指定する保存root内の既存`config/`・`data/`を維持します。ローカル配備では[Docker](module-docker)・[Swarm](module-swarm)を自動有効化します。Home Manager設定やログインユーザー作成はなく、デスクトップ用の[OpenCloud client](module-opencloud-client)とは別機能です。

**公開状態:** 作業ツリーの新規module（本体未コミット）。

このページは現在の作業ツリーを記録しています。mainソースリンクは本体のcommit・pushまで利用できません。共有moduleの入口は[共通設定](Home)、公開名・gatewayの仕組みは[公開サービス](module-public-services)を参照してください。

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

すべて`modules.public-services."<FQDN>".opencloud`以下に指定します。`modules.opencloud.enable`というglobal aliasはありません。

| option | 型 | 既定値 | 用途・必須条件 |
| --- | --- | --- | --- |
| `enable` | bool | `false` | 公開サービス登録を有効化 |
| `deploy` | bool | `true` | ローカル配備。`false`はremote登録のみ |
| `private` | bool | `false` | 公開CNAMEから除外し、Traefikでallowlist制限 |
| `backendUrl` | nonEmptyStr | `"http://opencloud:9200"` | 有効な登録時にHTTP(S) URL検査。remoteでは到達可能な接続先を明示 |
| `dataDir` | null または絶対runtime path文字列 | `null` | `enable && deploy`の評価時に必須。`config/`・`data/`を含む保存root |
| `environmentFile` | null または絶対runtime path文字列 | `null` | `enable && deploy`の評価時に必須。credential等のruntime env |
| `uid` | null またはunsigned int（0以上） | `null` | `enable && deploy`の評価時に必須。directory ownerとコンテナー実行UID |
| `gid` | null またはunsigned int（0以上） | `null` | `enable && deploy`の評価時に必須。directory groupとコンテナー実行GID |

指定した値の型・path検査は無効時も適用されます。無効または`deploy = false`では保存先・secret・UID/GIDは不要で、local unit・依存も生成しません。

関連する標準NixOS option:

- `virtualisation.oci-containers.containers.opencloud.{image,pull,user,environment}`は`mkDefault`で通常代入による変更が可能です。既定userは`"${uid}:${gid}"`。
- 同コンテナーの`entrypoint`、`cmd`、`environmentFiles`、`volumes`、`networks`、`extraOptions`、`autoRemoveOnStop`は通常優先度です。list型への通常代入は置換ではなく結合になる場合があるため、完全に置き換えるなら必要性を確認して`lib.mkForce`を使います。
- `systemd.services.{opencloud-prepare,docker-opencloud}`、`systemd.tmpfiles.rules`、`virtualisation.docker.{dataRoot,autoPrune}`、`networking.firewall`。保存先の準備scriptもownershipを設定するので、tmpfilesだけ変更しても起動時には元のuid/gid/modeで準備されます。

## 設定例

[共通設定](Home)の入口をimport済みのNixOS設定です。[Swarm](module-swarm)のrole・役割別入力が前提で、下例にはmanagerの必須入力も含みます。IP・subnet・UID/GIDは既存ホストに合わせます。

```nix
{ ... }:
{
  modules.swarm = {
    role = "manager";
    advertiseAddress = "10.250.0.1";
    networkSubnet = "10.251.0.0/24";
    networkGateway = "10.251.0.1";
  };

  modules.public-services."cloud.example.org".opencloud = {
    enable = true;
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
  deploy = false;
  backendUrl = "http://10.250.0.2:9200"; # remote側で公開済みのendpoint
};
```

## 設定の注意

- `dataDir/environmentFile`は引用符付き絶対runtime文字列です。Nixパスリテラル、store内、colon・改行入りのpathは拒否されます。存在・復号・permission・secret producerとの順序・rotation後の再起動は利用側が管理します。
- FQDNは小文字の有効なDNS labelで指定し、無効時も検査されます。同じhostnameの有効サービスはvisibilityを一致させ、HTTP backendは1つにします。同一backendのpublic/private alias混在も不可です。private routeにはgatewayのallowlist設定が必要です。
- ローカル配備はOpenCloud全体で1件まで、remote登録は追加可能です。`deploy = false`は保存先・secret・UID/GID・local unit・Docker/Swarm依存を要求しません。URLはTraefikから到達できる値にし、Docker loopbackとnative hostの接続先を混同しないでください。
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
