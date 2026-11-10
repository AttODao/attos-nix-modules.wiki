# attic

単独利用は `modules.attic.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gatewayを不要にします（`127.0.0.1:8080`でlisten）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN連携説明は公開record経由の場合です。

自前のNix binary cache [Attic](https://github.com/zhaofengli/attic)をnative `services.atticd`（unit `atticd.service`、mode `monolithic`）で配置します。CI jobや各hostがflake inputのsourceやbuild結果を外部（GitHub・cache.nixos.org）の代わりにここから取れるようにします。NixOS scopeのみ、HMユーザー・Dockerは不要です。importは[共通設定](Home)、公開経路は[公開サービス](module-public-services)を参照してください。

## Packageとバージョン

| 対象 | sourceの既定値 | 固定状況 |
| --- | --- | --- |
| atticd | 利用ホストのnixpkgsの`attic-server`（`services.atticd.package`） | 利用側のlockに従う |
| attic client | 利用ホストのnixpkgsの`attic-client`（所有hostの`environment.systemPackages`へ入れる） | 利用側のlockに従う |

## 設定項目

ローカル配備は`enable && deploy && host == networking.hostName`のときだけです。別hostの登録や`deploy = false`では保存先・secret・ローカル依存を要求しません。有効な公開登録では`backendUrl = "http://<address>:<port>"`（port明示）が必須です。gatewayのHTTP upstreamであり、所有hostのatticdはこの`<address>:<port>`でlistenします（`0.0.0.0`にはbindしません）。

namespaceは`modules.public-services."<FQDN>".attic`です（単独利用は`modules.attic`）。

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.attic.dataDir` | null or string | `null` | Root holding the SQLite database (server.db) and the local NAR/chunk storage (storage/); created as atticd:atticd 0750. Required when deployed locally. |
| `modules.attic.enable` | boolean | `false` | Whether to enable Attic Nix binary cache server. |
| `modules.attic.environmentFile` | null or string | `null` | Runtime environment file supplying ATTIC_SERVER_TOKEN_RS256_SECRET_BASE64 (base64 of an RSA PEM PKCS#1 private key, e.g. `openssl genrsa -traditional 4096 \| base64 -w0`). Required when deployed locally. |
| `modules.attic.hostname` | string matching the pattern [a-zA-Z0-9]([a-zA-Z0-9.-]*[a-zA-Z0-9])? | `"localhost"` | Hostname advertised by the standalone service; does not register DNS or a proxy route. |
| `modules.attic.retentionPeriod` | non-empty string | `"30 days"` | garbage-collection.default-retention-period (humantime): objects whose creation and last access are both older are collected. "0" disables time-based collection; a cache can override it with `attic cache configure <cache> --retention-period`. |
| `modules.public-services.<name>.attic.backendUrl` | null or non-empty string | `null` | HTTP upstream reachable by the gateway, with an explicit port (for example http://10.250.0.2:3000); required when enabled. The owner publishes the service on this address and port. |
| `modules.public-services.<name>.attic.dataDir` | null or string | `null` | Root holding the SQLite database (server.db) and the local NAR/chunk storage (storage/); created as atticd:atticd 0750. Required when deployed locally. |
| `modules.public-services.<name>.attic.deploy` | boolean | `true` | Deploy on the owner host when enabled. False explicitly registers an externally managed endpoint without creating local dependencies or units. |
| `modules.public-services.<name>.attic.enable` | boolean | `false` | Whether to enable Attic Nix binary cache server. |
| `modules.public-services.<name>.attic.environmentFile` | null or string | `null` | Runtime environment file supplying ATTIC_SERVER_TOKEN_RS256_SECRET_BASE64 (base64 of an RSA PEM PKCS#1 private key, e.g. `openssl genrsa -traditional 4096 \| base64 -w0`). Required when deployed locally. |
| `modules.public-services.<name>.attic.host` | null or non-empty string | `null` | Owner's networking.hostName, required when enabled. Every fleet configuration imports the same registry; only this host deploys the service. |
| `modules.public-services.<name>.attic.private` | boolean | `true` | Restrict the gateway route to the private networks and keep the hostname out of public CNAMEs. Defaults to true for the binary cache; false exposes cache reads of public caches and the token-protected push API to the Internet. |
| `modules.public-services.<name>.attic.privateExtraNetworks` | list of non-empty string | `[ ]` | Additional source ranges admitted to this service's private HTTP gateway routes on top of modules.traefik.privateNetworks; requires private = true. Does not change TCP routes. |
| `modules.public-services.<name>.attic.retentionPeriod` | non-empty string | `"30 days"` | garbage-collection.default-retention-period (humantime): objects whose creation and last access are both older are collected. "0" disables time-based collection; a cache can override it with `attic cache configure <cache> --retention-period`. |

<!-- attos-options:end -->

local必須値は所有hostの評価時だけ要求されます。runtime pathは引用符付き絶対文字列とし、Nix path literal・store内・colon・改行は拒否されます。env内容や存在は評価時には読みません。

関連する標準optionは`services.atticd.{package,settings,mode}`と`systemd.services.atticd`です。共有既定の`settings`はupstreamの`mkDefault`より強い`mkOverride 900`で、利用側は通常代入でkeyごとに上書きできます。生成される既定は以下です。

- `listen = "<backendUrlのaddress>:<port>"`（単独時`127.0.0.1:8080`、IPv6は角括弧付き）
- `api-endpoint = "https://<FQDN>/"`（単独時`http://<hostname>:8080/`）。clientへ返すcache-configのendpointで、未設定だとHost headerから合成されるため必ず置く
- `allowed-hosts = [ "<FQDN>" ]`（単独時は空＝全Host）
- `database.url = "sqlite://<dataDir>/server.db?mode=rwc"`、`storage = { type = "local"; path = "<dataDir>/storage"; }`
- `chunking`: upstreamの既定値と同じ`nar-size-threshold = 65536`（64KiB以上のNARを分割）、`min-size = 16384`、`avg-size = 65536`、`max-size = 262144`。運用後に変えると切れ目がずれて既存chunkとの重複排除が効かなくなります
- `compression.type = "zstd"`（levelはupstream既定）
- `garbage-collection = { interval = "12 hours"; default-retention-period = retentionPeriod; }`。cacheごとの保持期間は`attic cache configure <cache> --retention-period <期間>`で上書きできます

## 設定例

```nix
{
  networking.hostName = "server"; # hostと一致させる
  modules.public-services."cache.example.org".attic = {
    enable = true;
    host = "server";
    backendUrl = "http://10.250.0.2:8080"; # gatewayが届くaddress
    dataDir = "/mnt/data/attic";
    environmentFile = "/run/secrets/atticd.env";
    # 既定のprivate = trueのまま、CI runnerのjob containerだけを追加で許可する例
    privateExtraNetworks = [ "172.16.0.0/12" ];
  };
}
```

`/run/secrets/atticd.env`には`ATTIC_SERVER_TOKEN_RS256_SECRET_BASE64=<base64>`の1行を実行前に配置します。鍵を替えると発行済みtokenはすべて無効になります。更新時は`atticd.service`を再起動します。公開には[Traefik](module-traefik)の設定が必要で、private routeには`modules.traefik.privateNetworks`の非空allowlistが必要です。

## 適用後の操作

cache・tokenは宣言せず、適用後に所有hostで作ります（DBのmutable state）。

```sh
# 管理用token（cacheの作成・設定）。短い有効期限で発行し、attic clientの設定にだけ保存する。
t=$(sudo atticd-atticadm make-token --sub admin --validity '1 hour' --pull '*' --push '*' --create-cache '*' --configure-cache '*' --configure-cache-retention '*') && attic login local https://cache.example.org "$t"; unset t
attic cache create ci                 # 既定はprivate cache（読み取りにもtokenが要る）。署名鍵はcacheごとに生成
attic cache configure ci --public     # allowlistの内側では無認証で読ませる場合
attic cache info ci                   # substituterのURLと署名の公開鍵（Public Key）
# CI用token（1 cacheのpush/pullだけ）。表示された値はForgejoのActions secretへ直接登録する。
sudo atticd-atticadm make-token --sub ci --validity '1 year' --pull ci --push ci
```

`atticd-atticadm`はupstreamのwrapperで、`systemd-run`で`environmentFile`を読むためrootで実行します（stdoutがpipeなら`--pipe`で動くので、`$(...)`で受けられます）。substituterとしてのURLは`https://<FQDN>/<cache>`、公開鍵は`attic cache info`の`Public Key`です。

## 設定の注意

- local配置は各所有hostで1件まで。hostnameの制約は[公開サービス](module-public-services)に従います。
- upstreamの`DynamicUser`は`/var/lib/private/atticd`しか書けないため、静的なuser/group `atticd`で動かし（`DynamicUser = false`）、`dataDir`を`ReadWritePaths`に加え、`RequiresMountsFor`で`dataDir`と`environmentFile`のmountを待ちます。userとgroupの両方が静的にあるので、`atticd-atticadm`（`DynamicUser=yes`、`User=atticd`）もこのaccountを使います。他のhardening（`ProtectSystem=strict`等）はupstreamのままです。
- 公開時、`backendUrl`のaddressが`127.`で始まらなければ、firewallを宛先address・portだけ許可します（nftablesは`extraInputRules`、iptablesは`extraCommands`）。送信元は制限しません。`private`はTraefikの制限であり、backend直通経路を防ぐfirewallではありません。
- 設定TOMLはstoreへ生成され、build時にupstreamが`atticd --mode check-config`で検査します（一時的な鍵とin-memory SQLiteを使い、`environmentFile`は読みません）。秘密は含めません。
- `dataDir`はcacheなので再取得・再pushで作り直せます。Btrfsのvolume snapshotに含めたくない場合は、適用前に`dataDir`を別subvolumeとして作っておきます（入れ子subvolumeはsnapshotに含まれません）。
- 大きなNARのupload時間はgatewayのrequest timeoutの影響を受けます。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/attic/default.nix): option・settings・account・unit・firewall設定。
- [public-services/lib.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/public-services/lib.nix): local/remote選択・runtime path型・`listen`・`backendFirewall`。
