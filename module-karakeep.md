# karakeep

単独利用は `modules.karakeep.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gateway/Swarmを不要にします（localhost既定: 3001）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN/Swarm連携説明は公開record経由の場合です。

Karakeep・Meilisearch・ChromeをDockerで動かし、Webページの収集・全文検索・アーカイブを提供するNixOS専用moduleです。既存保存先・コンテナー用UID/GIDを利用側から受け取ります。私設bridgeのアドレスは実装内で固定します。ローカルでは[Docker](module-docker)（公開record経由では[Swarm](module-swarm)も）を自動有効化し、`attopkgs.karakeep-monolith`の静的binaryとホストのCJK fontをmountします。Home Manager設定はありません。

## Packageとバージョン

| 対象 | ソースの既定値 | 固定状況 |
| --- | --- | --- |
| `karakeep` | `ghcr.io/karakeep-app/karakeep:0.34.0@sha256:151cdd6b5f2e21635645983e126f411675bfa35becb02c028c1a727f45f899c6` | 0.34.0、digest固定 |
| `karakeep-meilisearch` | `getmeili/meilisearch:v1.55.0@sha256:ff546679970126f8822e15d1b6a06bfbff1f2ce2e43f810cfb5258012f92de5c` | v1.55.0、digest固定 |
| `karakeep-chrome` | `ghcr.io/karakeep-app/karakeep-chrome:release@sha256:c51a8c8e6c3c1040a50fa0ecfd0b2fc298401b4229262636552458151f6f18fa` | version tagなし、digest固定（Chrome 154.0.8037.57） |
| `attopkgs.karakeep-monolith` | `pkgsStatic.monolith.overrideAttrs` + `karakeep-monolith.patch` | base version/sourceはホスト依存。derivation自身はversionを固定しない |
| Chromeの日本語font | `pkgs.noto-fonts-cjk-sans` | ホスト依存 |

package内コメントの「2.10.1」は固定version宣言ではありません。

MonolithのoverrideはSVGの`<use href="#…">`を保持し、archive内のfragment navigationを保存済みassetへ向ける修正です。`doInstallCheck = true`でSVG参照・外部参照・通常anchor・archive anchor・欠落target警告を検査します。`attopkgs`は共有基盤が供給し、利用側で手動の`callPackage`は不要です。

## 設定項目

ローカル配備は`enable && deploy && host == networking.hostName`のときだけです。別hostの登録や`deploy = false`では保存先・secret・ローカル依存を要求しません。各OSは同じ登録をimportし、通常は`deploy = true`のまま所有hostを選びます。`false`は管理外backendの登録用です。HTTP upstreamは`backendUrl = null`なら内部の`http://karakeep:3000`で、gatewayが同じ`backend-karakeep` overlayへ参加する構成が前提です。`deploy = false`の登録では`backendUrl`が必須です。
同種OCIサービスの内部名は共通なので、FQDNごとに別hostのbackendを分離する仕組みではありません。

すべて`modules.public-services."<FQDN>".karakeep`以下に指定します。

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
| `backendUrl` | null またはnonEmptyStr | `null` | 明示HTTP(S) upstream。`deploy = false`時必須、nullは内部OCI DNS |

指定した値の型・path検査は無効時にも適用されます。私設bridgeは`172.20.0.0/16`・gateway `172.20.0.1`、Chromeは`172.20.0.3`です。LAN/VPN/他のDocker networkとの衝突は利用側で確認します。

関連する標準NixOS option:

- `virtualisation.oci-containers.containers.{karakeep,karakeep-meilisearch,karakeep-chrome}`の`image`、`environment`、`environmentFiles`、`cmd`、`extraOptions`、`volumes`、`networks`、`dependsOn`、`autoRemoveOnStop`等。本moduleの設定値は`mkDefault`で、通常代入による調整が可能です。`user`を追加する場合はimageと保存先ownerを揃えます。
- `systemd.tmpfiles.settings."10-karakeep".<path>.d.{mode,user,group}`も`mkDefault`。
- `systemd.services.{docker-network-karakeep,docker-karakeep,docker-karakeep-meilisearch,docker-karakeep-chrome}`、`virtualisation.docker.{dataRoot,autoPrune}`、`networking.firewall`。

## 設定例

[Swarm](module-swarm)が前提で、下例にはmanagerの必須入力も含めています。overlayとKarakeepのbridgeは異なる、他のLAN/VPN/Docker networkとも重複しないsubnetを使ってください。

```nix
{ ... }:
{
  networking.hostName = "server"; # hostと一致させる
  modules.swarm = {
    role = "manager";
    advertiseAddress = "10.250.0.1";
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

利用側でruntime envに`NEXTAUTH_SECRET`、整合するMeilisearch認証（`MEILI_MASTER_KEY`等）、必要に応じて推論・embedding endpoint/model/credentialを用意します。moduleはこれらの内容を生成・検査せず、`OPENAI_API_KEY`・`OPENAI_BASE_URL`・`EMBEDDING_OPENAI_API_KEY`・`EMBEDDING_OPENAI_BASE_URL`・`INFERENCE_TEXT_MODEL`を固定しません。

Web公開には別途[Traefik](module-traefik)・DNS・証明書を[公開サービス](module-public-services)に従って設定します。このmoduleだけではgatewayは有効化されず、公開時はホストへportを直接publishしません（単独時のみ`127.0.0.1:3001`）。

配備なしの登録だけなら保存先・secret・UID/GIDは不要です。gatewayから到達できる`backendUrl`が必要です。

```nix
modules.public-services."keep.example.org".karakeep = {
  enable = true;
  host = "app-node";
  deploy = false;
  backendUrl = "http://10.0.0.20:3000";
};
```

## 設定の注意

- runtime pathは引用符付き絶対文字列です。Nixパスリテラル、store内、colon・改行を含むpathは拒否します。unitの`RequiresMountsFor`は保存rootのみで、secret生成完了を保証しません。
- FQDNは小文字の有効なDNS labelで、無効時も検査されます。同じhostnameの有効サービスはvisibilityを一致させ、HTTP backendは1つにします。同じbackendへのpublic/private alias混在も不可です。private routeにはgatewayのallowlist設定が必要です。
- Karakeepのローカル配備は各所有hostで1件まで、remote登録は追加できます。`deploy = false`はlocal unit・保存先・secret・Monolith mount・Docker/Swarm依存を生成しません。
- 保存先は`${dataDir}/data:/data`と`${dataDir}/meilisearch:/meili_data`。rootは0755/root:root、子directoryは0755/`dataUid:dataGid`です。これらの数値はコンテナーの実行userを自動変更するoptionではありません。imageのuserまたは標準OCI `user`と合わせます。
- Meilisearchには`MEILI_UPGRADE_DB=true`（`mkDefault`）を渡し、image更新時に旧versionのDBをdumpなしで移行します。移行はatomicではなく、旧versionへ戻せないため、更新前に`meilisearch/`をsnapshotするか、失敗時は削除してKarakeep管理画面から再indexします。
- Chromeには`--ip=172.20.0.3`を渡し、Karakeepは`http://172.20.0.3:9222`でDevToolsへ接続します。DevToolsはDNS名のHost headerを拒否するため固定IPを使用します。既存bridgeのsubnet/gatewayは再構成しません。
- bridgeはcreate-onlyで、各コンテナー起動前にもinspectし、prune後の欠落を補います。Karakeepのみ`backend-karakeep` overlay（単独時`local-services` bridge）にも接続し、Meilisearch/Chromeは私設bridgeのみです。ChromeのDevTools portを外部公開しないでください。
- `NEXTAUTH_URL`はFQDNからHTTPS URLへ導出、`MONOLITH_FRAGMENT_NAVIGATION_PREFIX`は同URLの`/api/assets/`。full-page archive・WAL・rate limitingを有効化、Monolith timeoutは300秒、crawler job timeoutは900秒、LOG_LEVELは`notice`です。公開`environment`で調整できます。
- 3 imageともdigest固定で、共有Dockerのlatest向けactivation再起動の対象ではありません。Chrome更新はdigestを明示的に差し替えます。restart policyは3件とも`unless-stopped`、`autoRemoveOnStop = false`。
- Docker/Swarm依存の通常優先度`true`は通常優先度`false`と競合します。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/karakeep/default.nix): 公開option・singleton検査・依存。
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/karakeep/nixos.nix): tmpfiles・network unit・OCI・Monolith/font mount。
- bridge `karakeep` は共有[Docker](module-docker)の`modules.docker.networks`で作成・検査します。既存bridgeのIPAMが`172.20.0.0/16`・gateway `172.20.0.1`と異なる場合は再作成せず起動を失敗させます。
- [packages/by-name/ka/karakeep-monolith/package.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/ka/karakeep-monolith/package.nix)・[patch](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/ka/karakeep-monolith/karakeep-monolith.patch): static overrideとinstall check。
- [packages/default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/default.nix): `attopkgs`へのby-name自動登録。
