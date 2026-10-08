# searxng

単独利用は `modules.searxng.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gateway/Swarmを不要にします（localhost既定: 8081）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN/Swarm連携説明は公開record経由の場合です。

複数の検索エンジンをまとめるSearXNGをDocker OCI containerとして配置します。NixOS scopeのみ、HMユーザー不要です。local配置では[Docker](module-docker)・[Swarm](module-swarm)を自動有効化します。[Open WebUI](module-open-webui)のweb searchからも利用できます。importは[共通設定](Home)、公開経路は[公開サービス](module-public-services)を参照してください。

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

ローカル配備は`enable && deploy && host == networking.hostName`のときだけです。別hostの登録や`deploy = false`では保存先・secret・ローカル依存を要求しません。各OSは同じ登録をimportし、通常は`deploy = true`のまま所有hostを選びます。`false`は管理外backendの登録用です。HTTP経路は内部の`http://searxng:8080`で固定され、任意endpoint用の独自optionはありません。gatewayから同じ`traefik` overlay上のbackendに到達できる構成が前提です。
同種OCIサービスの内部名は共通なので、FQDNごとに別hostのbackendを分離する仕組みではありません。

namespaceは`modules.public-services."<FQDN>".searxng`です。globalな`modules.searxng.enable`はありません。

| option | 型 | 既定値 | 必須条件・意味 |
| --- | --- | --- | --- |
| `enable` | `bool` | `false` | hostname登録を有効化 |
| `deploy` | `bool` | `true` | 所有hostに配備（既定true）。`false`は登録のみ |
| `private` | `bool` | `false` | 公開CNAME除外・Traefik allowlist |
| `host` | `nullOr nonEmptyStr` | `null` | 有効時必須。配備所有者の`networking.hostName` |
| `environmentFile` | `nullOr absolutePath文字列` | `null` | local配置時必須。runtimeの`SEARXNG_SECRET`を供給 |

local必須値は`enable && deploy && host == networking.hostName`の設定評価時に要求され、無効時・remote登録時には要求されません。指定した値の型検査は無効時にも適用されます。runtime pathは引用符付き絶対文字列とし、Nix path literal・store内・colon・改行は拒否されます。env内容や存在は評価時には読みません。

関連する標準optionは`virtualisation.oci-containers.containers.searxng.{image,environment,environmentFiles,volumes,extraOptions}`と`systemd.services.docker-searxng`。container environmentの既定値は以下です（いずれも`mkDefault`）。

- `FORCE_OWNERSHIP = "false"`
- `SEARXNG_BASE_URL = "https://<FQDN>/"`
- `SEARXNG_BIND_ADDRESS = "0.0.0.0"`、`SEARXNG_PORT = "8080"`
- `SEARXNG_LIMITER = "false"`、`SEARXNG_SETTINGS_PATH = "/etc/searxng/settings.yml"`

独自の`settings` optionはありません。生成YAMLそのものを置き換える場合は標準`volumes`を通常代入します。OCIの各既定値（list・`autoRemoveOnStop`を含む）はフィールドごとの`mkDefault`で、listは置換されます。必要な依存enable・unit順序/mount要件は保持します。

## 設定例

[共通設定](Home)をimport済みのNixOS設定です。local配置には[Swarm](module-swarm)のrole別入力が必要です。以下のmanagerアドレス・subnetは利用ホストに合わせて変更してください。

```nix
{
  networking.hostName = "server"; # hostと一致させる
  modules.swarm = {
    role = "manager";
    advertiseAddress = "10.250.0.1";
    networkSubnet = "10.251.0.0/24";
    networkGateway = "10.251.0.1";
  };
  modules.public-services."search.example.org".searxng = {
    enable = true;
    host = "server";
    private = true;
    environmentFile = "/run/secrets/searxng.env";
  };
}
```

`/run/secrets/searxng.env`には安全に生成した`SEARXNG_SECRET`を実行前に配置します。秘密はNix文字列や`writeText`に入れません。公開には別途[Traefik](module-traefik)の設定が必要で、上例のprivate routeには`modules.traefik.privateNetworks`の非空allowlistが必要です。

別hostの検索サービスを配備なしで登録する例（同じoverlay内のbackendへの到達性が必要）:

```nix
modules.public-services."search.example.org".searxng = {
  enable = true;
  host = "app-node";
  deploy = false;
};
```

別hostの登録はlocal container・Swarm依存・env要求を作りません。local Open WebUIは有効なSearXNG登録を必要とし、検索URLは固定の`http://searxng:8080/search`です。登録だけでは検索containerやネットワーク経路を用意しません。

## 設定の注意

- local配置は各所有hostで1件まで。hostnameは小文字の有効なFQDNとし、visibility・同一HTTP backend・aliasの制約は[公開サービス](module-public-services)に従います。
- YAMLはstore内へ生成しread-only mountします。秘密を含めず、`server.secret_key`のplaceholderはruntimeの`SEARXNG_SECRET`で置換する前提です。env未供給でも評価だけでは内容不足を検出できません。
- YAMLの既定はinstance名`AttODao Search`、debug無効、safe search 1、autocomplete空、言語`all`、出力`html`・`json`、image proxy有効、limiter無効です。Torを用意しないため`ahmia`・`torch` engineを除外します。JSON検索はOpen WebUI連携にも必要です。
- limiterが既定無効なので、internetへ公開する場合はproxy側のアクセス制御・rate limitも検討してください。`private`はTraefikの制限であり、container直通経路を防ぐfirewallではありません。
- `traefik` overlayに接続し`docker-network-traefik.service`後に起動します。設定YAMLの変更は`restartTriggers`へ反映されます。同じenv pathの秘密rotationはsecret producerとの順序・restartをconsumerが管理します。
- containerは`autoRemoveOnStop = false`、`--restart=unless-stopped`、capabilitiesを全drop後`CHOWN`・`SETGID`・`SETUID`・`DAC_OVERRIDE`のみ追加し、`no-new-privileges`を使用します。独自のdataDirや永続データvolumeはありません。
- 依存enableの通常優先度`false`は競合します。Swarm通信のLAN-only許可、保存先・権限・秘密の供給と実機確認はconsumerの責務です。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/searxng/default.nix): option・YAML生成・OCI・unit設定。
- [public-services/lib.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/public-services/lib.nix): local/remote選択・runtime path型。
- [public-apps.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/public-apps.nix): image、env、YAML restart trigger、別hostの検索登録・固定検索経路と標準option上書きの評価。
- [public-services.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/public-services.nix): gatewayのprivate route・CNAME・重複制約。

評価手順は[共通設定](Home)参照。評価成功はimageのbuildや実検索・proxy到達性を保証しません。
