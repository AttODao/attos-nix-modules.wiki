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

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.public-services.<name>.searxng.backendUrl` | null or non-empty string | `null` | HTTP upstream reachable by the gateway, with an explicit port (for example http://10.250.0.2:3000); required when enabled. The owner publishes the service on this address and port. |
| `modules.public-services.<name>.searxng.deploy` | boolean | `true` | Deploy on the owner host when enabled. False explicitly registers an externally managed endpoint without creating local dependencies or units. |
| `modules.public-services.<name>.searxng.enable` | boolean | `false` | Whether to enable SearXNG search service. |
| `modules.public-services.<name>.searxng.environmentFile` | null or string | `null` | Runtime SearXNG environment file supplying SEARXNG_SECRET; the service refuses to start without it. |
| `modules.public-services.<name>.searxng.host` | null or non-empty string | `null` | Owner's networking.hostName, required when enabled. Every fleet configuration imports the same registry; only this host deploys the service. |
| `modules.public-services.<name>.searxng.limiter` | boolean | `true` | Enable the SearXNG rate limiter and bot protection with a local Valkey/Redis socket. Disabling it exposes the instance to scraping; standalone instances may keep it off because only loopback can reach them. |
| `modules.public-services.<name>.searxng.passNetworks` | list of string | `[ ]` | Client addresses/CIDRs exempt from the limiter and bot detection (for example a trusted automation host). Grants unlimited API access; keep it narrow. |
| `modules.public-services.<name>.searxng.private` | boolean | `false` | Restrict this service's gateway HTTP/TCP routes to the configured private networks. The hostname is excluded from public CNAMEs only when every enabled service on it is private. |
| `modules.public-services.<name>.searxng.privateExtraNetworks` | list of non-empty string | `[ ]` | Additional source ranges admitted to this service's private HTTP gateway routes on top of modules.traefik.privateNetworks; requires private = true. Does not change TCP routes. |
| `modules.public-services.<name>.searxng.trustedProxies` | list of string | `[ ]` | Reverse proxy addresses/CIDRs whose X-Forwarded-For/X-Real-IP the limiter trusts to find the client address (for example the gateway address the proxy connects from). Loopback stays trusted. |
| `modules.searxng.enable` | boolean | `false` | Whether to enable SearXNG search service. |
| `modules.searxng.environmentFile` | null or string | `null` | Runtime SearXNG environment file supplying SEARXNG_SECRET; the service refuses to start without it. |
| `modules.searxng.hostname` | string matching the pattern [a-zA-Z0-9]([a-zA-Z0-9.-]*[a-zA-Z0-9])? | `"localhost"` | Hostname advertised by the standalone service; does not register DNS or a proxy route. |
| `modules.searxng.limiter` | boolean | `true` | Enable the SearXNG rate limiter and bot protection with a local Valkey/Redis socket. Disabling it exposes the instance to scraping; standalone instances may keep it off because only loopback can reach them. |
| `modules.searxng.passNetworks` | list of string | `[ ]` | Client addresses/CIDRs exempt from the limiter and bot detection (for example a trusted automation host). Grants unlimited API access; keep it narrow. |
| `modules.searxng.trustedProxies` | list of string | `[ ]` | Reverse proxy addresses/CIDRs whose X-Forwarded-For/X-Real-IP the limiter trusts to find the client address (for example the gateway address the proxy connects from). Loopback stays trusted. |

<!-- attos-options:end -->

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
