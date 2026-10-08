# karakeep

単独利用は `modules.karakeep.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gateway/Swarmを不要にします（localhost既定: 3001）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN/Swarm連携説明は公開record経由の場合です。

Karakeep・Meilisearch・ChromeをDockerで動かし、Webページの収集・全文検索・アーカイブを提供するNixOS専用moduleです。既存保存先・コンテナー用UID/GIDを利用側から受け取ります。私設bridgeのアドレスは実装内で固定します。ローカルでは[Docker](module-docker)・[Swarm](module-swarm)を自動有効化し、`attopkgs.karakeep-monolith`の静的binaryとホストのCJK fontをmountします。Home Manager設定はありません。

共有importは[共通設定](Home)、公開名・gatewayの規約は[公開サービス](module-public-services)を参照してください。

## Packageとバージョン

| 対象 | ソースの既定値 | 固定状況 |
| --- | --- | --- |
| `karakeep` | `ghcr.io/karakeep-app/karakeep:0.33.2` | version tag 0.33.2、digest未固定 |
| `karakeep-meilisearch` | `getmeili/meilisearch:v1.54.3@sha256:e68913ab7d6f5b159529e472cfd362ce3c741fafd3c127961b2142abbe41b3c9` | v1.54.3、digest固定 |
| `karakeep-chrome` | `ghcr.io/karakeep-app/karakeep-chrome:release` | floating tag、未固定 |
| `attopkgs.karakeep-monolith` | `pkgsStatic.monolith.overrideAttrs` + `karakeep-monolith.patch` | base version/sourceはホスト依存。derivation自身はversionを固定しない |
| Chromeの日本語font | `pkgs.noto-fonts-cjk-sans` | ホスト依存 |

Monolith・font・network scriptの`pkgs.docker`等は、利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）。package内コメントの「2.10.1」は固定version宣言ではありません。実際のbase versionは利用環境で評価し、patch適用・static buildも別途確認してください。

```sh
nix eval --impure --expr 'let pkgs = import <nixpkgs> {}; in { monolith = pkgs.pkgsStatic.monolith.version; font = pkgs.noto-fonts-cjk-sans.version; docker = pkgs.docker.version; }'
```

これはbase packageのversion評価です。overrideはversionを継承しますが、patchのビルド成功・install check実行を証明するものではありません。

MonolithのoverrideはSVGの`<use href="#…">`を保持し、archive内のfragment navigationを保存済みassetへ向ける修正です。`doInstallCheck = true`でSVG参照・外部参照・通常anchor・archive anchor・欠落target警告を検査します。`attopkgs`は共有基盤が供給し、利用側で手動の`callPackage`は不要です。

## 設定項目

ローカル配備は`enable && deploy && host == networking.hostName`のときだけです。別hostの登録や`deploy = false`では保存先・secret・ローカル依存を要求しません。各OSは同じ登録をimportし、通常は`deploy = true`のまま所有hostを選びます。`false`は管理外backendの登録用です。HTTP経路は内部の`http://karakeep:3000`で固定され、任意endpoint用の独自optionはありません。gatewayから同じ`traefik` overlay上のbackendに到達できる構成が前提です。
同種OCIサービスの内部名は共通なので、FQDNごとに別hostのbackendを分離する仕組みではありません。

すべて`modules.public-services."<FQDN>".karakeep`以下に指定します。`modules.karakeep.enable`というglobal aliasはありません。

| option | 型 | 既定値 | 用途・必須条件 |
| --- | --- | --- | --- |
| `enable` | bool | `false` | 公開サービス登録を有効化 |
| `deploy` | bool | `true` | 所有hostに配備（既定true）。`false`は登録のみ |
| `private` | bool | `false` | 公開CNAMEから除外、Traefik allowlist制限 |
| `host` | null またはnonEmptyStr | `null` | 有効時必須。配備所有者の`networking.hostName` |
| `dataDir` | null または絶対runtime path文字列 | `null` | ローカル必須。`data/`・`meilisearch/`を含むroot |
| `environmentFile` | null または絶対runtime path文字列 | `null` | ローカル必須。Karakeep・Meilisearch共用env。secret・任意の推論/embedding設定 |
| `dataUid` | null またはunsigned int（0以上） | `null` | ローカル必須。dataとMeilisearch directoryのowner |
| `dataGid` | null またはunsigned int（0以上） | `null` | ローカル必須。上記directoryのgroup |
| `environment` | string値のattrset | `{}` | 非秘密のinference/embedding endpoint・model等。共有既定より優先。credentialはenvironmentFileへ |

ローカル必須値は`enable && deploy && host == networking.hostName`の設定評価時に要求され、無効・remote時には要求されません。指定した値の型・path検査は無効時にも適用されます。私設bridgeは`172.20.0.0/24`・gateway `172.20.0.1`、Chromeは`172.20.0.3`です。LAN/VPN/他のDocker networkとの衝突は利用側で確認します。

関連する標準NixOS option:

- `virtualisation.oci-containers.containers.{karakeep,karakeep-meilisearch,karakeep-chrome}`の`image`、`environment`、`environmentFiles`、`cmd`、`extraOptions`、`volumes`、`networks`、`dependsOn`、`autoRemoveOnStop`等。本moduleの設定値は`mkDefault`で、通常代入による調整が可能です。`user`を追加する場合はimageと保存先ownerを揃えます。
- `systemd.tmpfiles.settings."10-karakeep".<path>.d.{mode,user,group}`も`mkDefault`。
- `systemd.services.{docker-network-karakeep,docker-karakeep,docker-karakeep-meilisearch,docker-karakeep-chrome}`、`virtualisation.docker.{dataRoot,autoPrune}`、`networking.firewall`。secret producerの順序・restart連携も標準systemd optionで設定します。

## 設定例

[共通設定](Home)をimport済みのNixOS設定です。[Swarm](module-swarm)が前提で、下例にはmanagerの必須入力も含めています。overlayとKarakeepのbridgeは異なる、他のLAN/VPN/Docker networkとも重複しないsubnetを使ってください。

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

  modules.public-services."keep.example.org".karakeep = {
    enable = true;
    host = "server";
    dataDir = "/srv/karakeep";
    environmentFile = "/run/secrets/karakeep.env";
    dataUid = 1000; # image内user/既存データに合わせる
    dataGid = 1000;
  };
}
```

利用側でruntime envに`NEXTAUTH_SECRET`、整合するMeilisearch認証（`MEILI_MASTER_KEY`等）、必要に応じて推論・embedding endpoint/model/credentialを用意します。moduleはこれらの内容を生成・検査せず、`OPENAI_API_KEY`・`OPENAI_BASE_URL`・`EMBEDDING_OPENAI_API_KEY`・`EMBEDDING_OPENAI_BASE_URL`・`INFERENCE_TEXT_MODEL`を固定しません。秘密をNix式へ記載しないでください。

Web公開には別途[Traefik](module-traefik)・DNS・証明書を[公開サービス](module-public-services)に従って設定します。このmoduleだけではgatewayは有効化されず、ホストへ3000を直接publishする設定もありません。

配備なしの登録だけなら保存先・secret・UID/GIDは不要です。内部backendへのoverlay経路は別途必要です。

```nix
modules.public-services."keep.example.org".karakeep = {
  enable = true;
  host = "app-node";
  deploy = false;
};
```

## 設定の注意

- runtime pathは引用符付き絶対文字列です。Nixパスリテラル、store内、colon・改行を含むpathは拒否します。復号・存在・権限・rotation後の再起動は利用側で管理します。unitの`RequiresMountsFor`は保存rootのみで、secret生成完了を保証しません。
- FQDNは小文字の有効なDNS labelで、無効時も検査されます。同じhostnameの有効サービスはvisibilityを一致させ、HTTP backendは1つにします。同じbackendへのpublic/private alias混在も不可です。private routeにはgatewayのallowlist設定が必要です。
- Karakeepのローカル配備は各所有hostで1件まで、remote登録は追加できます。`deploy = false`はlocal unit・保存先・secret・Monolith mount・Docker/Swarm依存を生成しません。
- 保存先は`${dataDir}/data:/data`と`${dataDir}/meilisearch:/meili_data`。rootは0755/root:root、子directoryは0755/`dataUid:dataGid`です。これらの数値はコンテナーの実行userを自動変更するoptionではありません。imageのuserまたは標準OCI `user`と合わせ、既存データ・バックアップを確認してください。
- Chromeには`--ip=172.20.0.3`を渡し、Karakeepは`http://172.20.0.3:9222`でDevToolsへ接続します。DevToolsはDNS名のHost headerを拒否するため固定IPを使用します。既存bridgeのsubnet/gatewayは再構成しません。既存networkの移行は利用側の別作業です。
- bridgeはcreate-onlyで、各コンテナー起動前にもinspectし、prune後の欠落を補います。Karakeepのみ`traefik` overlayにも接続し、Meilisearch/Chromeは私設bridgeのみです。ChromeのDevTools portを外部公開しないでください。
- `NEXTAUTH_URL`はFQDNからHTTPS URLへ導出、`MONOLITH_FRAGMENT_NAVIGATION_PREFIX`は同URLの`/api/assets/`。full-page archive・WAL・rate limitingを有効化、Monolith timeoutは300秒、crawler job timeoutは900秒、LOG_LEVELは`notice`です。公開`environment`で調整できます。秘密はruntime `environmentFile`に置きます。
- `:release`は未固定ですが`:latest`ではないため、共有Dockerのlatest向けactivation再起動の対象ではありません。image更新・rollbackは利用側で管理します。restart policyは3件とも`unless-stopped`、`autoRemoveOnStop = false`。
- Docker/Swarm依存の通常優先度`true`は通常優先度`false`と競合します。HMユーザーは不要です。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/karakeep/default.nix): 公開option・singleton検査・依存。
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/karakeep/nixos.nix): tmpfiles・network unit・OCI・Monolith/font mount。
- [ensure-network.sh](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/karakeep/ensure-network.sh)・[test-network.py](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/karakeep/test-network.py): fake Dockerで既存・新規・競合・失敗を検査。
- [共通networkテスト](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/forgejo/test-networks.py)。
- [packages/karakeep-monolith.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/karakeep-monolith.nix)・[patch](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/karakeep-monolith.patch): static overrideとinstall check。
- [packages/default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/default.nix): `attopkgs`への登録。
- [tests/public-apps-heavy.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/public-apps-heavy.nix): image・環境・mount・依存・上書き・remote分離・singleton・Monolith patch/version継承を評価。
- [tests/public-services.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/public-services.nix): 共通namespace・gateway制約。

評価・fake CLIテストは、Monolithの実ビルド・install check実行、OCI image起動、実ページ収集、外部推論APIの疎通を保証しません。consumerへの移行・rebuild・実機適用は別作業です。
