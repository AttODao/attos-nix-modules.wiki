# searxng

複数の検索エンジンをまとめるSearXNGをDocker OCI containerとして配置します。NixOS scopeのみ、HMユーザー不要です。local配置では[Docker](module-docker)・[Swarm](module-swarm)を自動有効化します。[Open WebUI](module-open-webui)のweb searchからも利用できます。importは[共通設定](Home)、公開経路は[公開サービス](module-public-services)を参照してください。

**公開状態:** 作業ツリーの新規module（本体未コミット）。

現在の作業ツリーを記載しています。`git ls-tree HEAD modules/searxng/default.nix`に登録はなく、mainのsourceリンクは本体のcommit・pushまで利用できません。

## Packageとバージョン

| 対象 | sourceの既定値 | 固定状況 |
| --- | --- | --- |
| SearXNG OCI | `searxng/searxng:2026.10.4-d48c4b555` | version tag指定、digest未指定 |
| Docker・YAML生成等のホストpackage | 利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない） | 利用側のlockに従う |

nativeの`pkgs.searxng` / `services.searx`は使いません。imageは`lib.mkDefault`で上書き可能です。ホストDocker版の確認例（`HOST`を置換）:

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.pkgs.docker.version'
```

## 設定項目

namespaceは`modules.public-services."<FQDN>".searxng`です。globalな`modules.searxng.enable`はありません。

| option | 型 | 既定値 | 必須条件・意味 |
| --- | --- | --- | --- |
| `enable` | `bool` | `false` | hostname登録を有効化 |
| `deploy` | `bool` | `true` | `enable && deploy`でlocal配置、`false`ならremote登録のみ |
| `private` | `bool` | `false` | 公開CNAME除外・Traefik allowlist |
| `backendUrl` | `nonEmptyStr` | `"http://searxng:8080"` | Traefikから到達できるHTTP(S) URL。remote時は明示 |
| `environmentFile` | `nullOr absolutePath文字列` | `null` | local配置時必須。runtimeの`SEARXNG_SECRET`を供給 |

local必須値は`enable && deploy`の設定評価時に要求され、無効時・remote登録時には要求されません。指定した値の型検査は無効時にも適用されます。runtime pathは引用符付き絶対文字列とし、Nix path literal・store内・colon・改行は拒否されます。env内容や存在は評価時には読みません。

関連する標準optionは`virtualisation.oci-containers.containers.searxng.{image,environment,environmentFiles,volumes,extraOptions}`と`systemd.services.docker-searxng`。container environmentの既定値は以下です（いずれも`mkDefault`）。

- `FORCE_OWNERSHIP = "false"`
- `SEARXNG_BASE_URL = "https://<FQDN>/"`
- `SEARXNG_BIND_ADDRESS = "0.0.0.0"`、`SEARXNG_PORT = "8080"`
- `SEARXNG_LIMITER = "false"`、`SEARXNG_SETTINGS_PATH = "/etc/searxng/settings.yml"`

独自の`settings` optionはありません。生成YAMLそのものを置き換える場合、通常優先度で設定された標準`volumes`等とのmergeを確認し、必要に応じて`lib.mkForce`で差し替えます。

## 設定例

[共通設定](Home)をimport済みのNixOS設定です。local配置には[Swarm](module-swarm)のrole別入力が必要です。以下のmanagerアドレス・subnetは利用ホストに合わせて変更してください。

```nix
{
  modules.swarm = {
    role = "manager";
    advertiseAddress = "10.250.0.1";
    networkSubnet = "10.251.0.0/24";
    networkGateway = "10.251.0.1";
  };
  modules.public-services."search.example.org".searxng = {
    enable = true;
    private = true;
    environmentFile = "/run/secrets/searxng.env";
  };
}
```

`/run/secrets/searxng.env`には安全に生成した`SEARXNG_SECRET`を実行前に配置します。秘密はNix文字列や`writeText`に入れません。公開には別途[Traefik](module-traefik)の設定が必要で、上例のprivate routeには`modules.traefik.privateNetworks`の非空allowlistが必要です。

remote検索サーバーをgatewayやOpen WebUIに登録する例:

```nix
modules.public-services."search.example.org".searxng = {
  enable = true;
  deploy = false;
  backendUrl = "https://search-backend.example.org";
};
```

remote登録はlocal container・Swarm依存・env要求を作りません。Open WebUIが`searxngUrl`未指定なら、有効なSearXNG登録がちょうど1件の場合に`backendUrl`へ`/search`を付けて使用します。

## 設定の注意

- local配置は1件まで。hostnameは小文字の有効なFQDNとし、visibility・同一HTTP backend・aliasの制約は[公開サービス](module-public-services)に従います。
- YAMLはstore内へ生成しread-only mountします。秘密を含めず、`server.secret_key`のplaceholderはruntimeの`SEARXNG_SECRET`で置換する前提です。env未供給でも評価だけでは内容不足を検出できません。
- YAMLの既定はinstance名`AttODao Search`、debug無効、safe search 1、autocomplete空、言語`all`、出力`html`・`json`、image proxy有効、limiter無効です。Torを用意しないため`ahmia`・`torch` engineを除外します。JSON検索はOpen WebUI連携にも必要です。
- limiterが既定無効なので、internetへ公開する場合はproxy側のアクセス制御・rate limitも検討してください。`private`はTraefikの制限であり、container直通経路を防ぐfirewallではありません。
- `traefik` overlayに接続し`docker-network-traefik.service`後に起動します。設定YAMLの変更は`restartTriggers`へ反映されます。同じenv pathの秘密rotationはsecret producerとの順序・restartをconsumerが管理します。
- containerは`autoRemoveOnStop = false`、`--restart=unless-stopped`、capabilitiesを全drop後`CHOWN`・`SETGID`・`SETUID`・`DAC_OVERRIDE`のみ追加し、`no-new-privileges`を使用します。独自のdataDirや永続データvolumeはありません。
- 依存enableの通常優先度`false`は競合します。Swarm通信のLAN-only許可、保存先・権限・秘密の供給と実機確認はconsumerの責務です。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/searxng/default.nix): option・YAML生成・OCI・unit設定。
- [public-services/lib.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/public-services/lib.nix): local/remote選択・runtime path型。
- [public-apps.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/public-apps.nix): image、env、YAML restart trigger、remote検索連携と標準option上書きの評価。
- [public-services.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/public-services.nix): gatewayのprivate route・CNAME・重複制約。

評価手順は[共通設定](Home)参照。評価成功はimageのbuildや実検索・proxy到達性を保証しません。
