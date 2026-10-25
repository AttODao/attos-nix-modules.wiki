# searxng

単独利用は `modules.searxng.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gatewayを不要にします（`127.0.0.1:8081`でlisten）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN連携説明は公開record経由の場合です。

複数の検索エンジンをまとめるSearXNGをnative `services.searx`（unit `searx.service`）で配置します。NixOS scopeのみ、HMユーザー・Dockerは不要です。[Open WebUI](module-open-webui)のweb searchからも利用できます。importは[共通設定](Home)、公開経路は[公開サービス](module-public-services)を参照してください。

## Packageとバージョン

| 対象 | sourceの既定値 | 固定状況 |
| --- | --- | --- |
| SearXNG | 利用ホストのnixpkgsの`searxng`（`services.searx.package`） | 利用側のlockに従う |

## 設定項目

ローカル配備は`enable && deploy && host == networking.hostName`のときだけです。別hostの登録や`deploy = false`では保存先・secret・ローカル依存を要求しません。各OSは同じ登録をimportし、通常は`deploy = true`のまま所有hostを選びます。`false`は管理外backendの登録用です。有効な公開登録では`backendUrl = "http://<address>:<port>"`（port明示）が必須です。gatewayのHTTP upstreamであり、所有hostのSearXNGはこの`<address>:<port>`でlistenします。

namespaceは`modules.public-services."<FQDN>".searxng`です（単独利用は`modules.searxng`）。

| option | 型 | 既定値 | 必須条件・意味 |
| --- | --- | --- | --- |
| `enable` | `bool` | `false` | hostname登録を有効化 |
| `deploy` | `bool` | `true` | 所有hostに配備（既定true）。`false`は登録のみ |
| `private` | `bool` | `false` | 公開CNAME除外・Traefik allowlist |
| `host` | `nullOr nonEmptyStr` | `null` | 有効時必須。配備所有者の`networking.hostName` |
| `environmentFile` | `nullOr absolutePath文字列` | `null` | local配置時必須。runtimeの`SEARXNG_SECRET`を供給 |
| `backendUrl` | `nullOr nonEmptyStr` | `null` | 公開登録のみ、有効時必須。`http://<address>:<port>`形式のgateway upstreamかつ所有hostのlisten先 |
| `limiter` | `bool` | `true` | rate limiterとbot判定（local Valkey）。単独利用ではloopbackからしか届かないため無効でもよい |
| `trustedProxies` | `listOf str` | `[]` | `X-Forwarded-For`/`X-Real-IP`を信頼する中継元（gatewayの送信元address等）。loopbackは常に信頼。`limiter`必須 |
| `passNetworks` | `listOf str` | `[]` | limiter・bot判定から除外するclient（信頼する自動化host等）。無制限のAPI利用を許すので狭く指定。`limiter`必須 |

local必須値は`enable && deploy && host == networking.hostName`の設定評価時に要求され、無効時・remote登録時には要求されません。指定した値の型検査は無効時にも適用されます。runtime pathは引用符付き絶対文字列とし、Nix path literal・store内・colon・改行は拒否されます。env内容や存在は評価時には読みません。

関連する標準optionは`services.searx.{package,settings,environmentFile}`と`systemd.services.searx`です。`settings`の各値は`mkDefault`で、通常代入でkeyごとに上書きできます。共有既定は以下です。

- `server.base_url = "https://<FQDN>/"`（単独時は`http://<hostname>:8081/`、hostname既定`localhost`）
- `server.bind_address` / `server.port`: 公開時は`backendUrl`のaddress・port、単独時は`127.0.0.1` / `8081`
- `server.limiter = limiter`（既定true）、`server.image_proxy = true`、`server.secret_key`はplaceholder

## 設定例

```nix
{
  networking.hostName = "server"; # hostと一致させる
  modules.public-services."search.example.org".searxng = {
    enable = true;
    host = "server";
    private = true;
    backendUrl = "http://10.250.0.1:8081"; # gatewayとOpen WebUI containerから届くaddress
    environmentFile = "/run/secrets/searxng.env";
  };
}
```

`/run/secrets/searxng.env`には安全に生成した`SEARXNG_SECRET`を実行前に配置します。secret更新時は`searx.service`を再起動します。公開には別途[Traefik](module-traefik)の設定が必要で、上例のprivate routeには`modules.traefik.privateNetworks`の非空allowlistが必要です。

別hostの検索サービスを配備なしで登録する例（gatewayから`backendUrl`への到達性が必要）:

```nix
modules.public-services."search.example.org".searxng = {
  enable = true;
  host = "app-node";
  deploy = false;
  backendUrl = "http://10.0.0.20:8080";
};
```

別hostの登録はlocal service・env要求を作りません。公開Open WebUIは有効なSearXNG recordの`<backendUrl>/search`を検索先にします（単独利用時は`http://127.0.0.1:8081/search`）。Open WebUIはDocker containerなので、`backendUrl`には`127.x`ではなくcontainerから届くaddressを指定してください。

## 設定の注意

- local配置は各所有hostで1件まで。hostnameは小文字の有効なFQDNとし、同一HTTP backend・aliasの制約は[公開サービス](module-public-services)に従います。
- 公開時、`backendUrl`のaddressが`127.`で始まらなければ、firewallを宛先address・portだけ許可します（nftablesは`extraInputRules`、iptablesは`extraCommands`）。送信元は制限しないため、必要ならconsumerのfirewallで絞ります。単独時は開けません。
- bindするaddressが存在してから起動するよう、`network-online.target`の後に起動し、`environmentFile`のmountを要求します。
- 設定YAMLはstoreへ生成されます。秘密を含めず、`server.secret_key`のplaceholderはruntimeの`SEARXNG_SECRET`で置換する前提です。env未供給でも評価だけでは内容不足を検出できません。
- settingsの既定はinstance名`AttODao Search`、debug無効、safe search 1、autocomplete空、言語`all`、出力`html`・`json`、image proxy有効、limiter有効です。Torを用意しないため`ahmia`・`torch` engineを除外します。JSON検索はOpen WebUI連携にも必要です。
- 同じhostのreverse proxy経由で受けると、limiterは全clientをproxyの送信元addressとして数えます。`trustedProxies`にその送信元を指定して実clientで数えさせます。`trustedProxies`か`passNetworks`が非空のときだけ`services.searx.limiterSettings`（各leafは`mkDefault`）を生成し、SearXNGが同梱の`limiter.toml`の既定値へdeep mergeします。`private`はTraefikの制限であり、backend直通経路を防ぐfirewallではありません。
- 独自のdataDirや永続データはありません。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/searxng/default.nix): option・settings・unit・firewall設定。
- [public-services/lib.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/public-services/lib.nix): local/remote選択・runtime path型・`backendFirewall`。
