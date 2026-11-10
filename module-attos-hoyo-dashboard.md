# attos-hoyo-dashboard

単独利用は `modules.attos-hoyo-dashboard.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gatewayを不要にします（localhost既定: 8082、`PUBLIC_ORIGIN = http://localhost:8082`）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。

原神・崩壊：スターレイルのHoYoLAB連携ダッシュボード[AttOsHoYoDashboard](https://git.attodao.cc/AttODao/AttOsHoYoDashboard)を、appとPostgreSQLの2つのDockerコンテナーで動かすNixOS専用moduleです。構成はupstream READMEのCompose例に従います。Home Manager設定はなく、ローカル配備時は[Docker](module-docker)を自動有効化します。

公開名とgatewayの設定は[公開サービス](module-public-services)を参照してください。

## Packageとバージョン

| コンテナー | image（ソースの既定値） | 固定状況 |
| --- | --- | --- |
| `attos-hoyo-dashboard` | `git.attodao.cc/attodao/attoshoyodashboard` | version・index digest固定。値は[nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/attos-hoyo-dashboard/nixos.nix)を参照 |
| `attos-hoyo-dashboard-db` | `docker.io/library/postgres`（PostgreSQL 18 alpine） | digest固定。値は同じfileを参照 |

DBはpostgres imageの`POSTGRES_USER`/`POSTGRES_DB`で空のvolumeの初回起動時に作成します。appはこのsuperuserロールで接続します（upstreamの非管理者role用`init-db.sql`は使いません）。

## 設定項目

公開登録は`modules.public-services."<FQDN>".attos-hoyo-dashboard`以下です。有効時は`backendUrl = "http://<address>:<port>"`（port明示）が必須です。gatewayのHTTP upstreamであり、所有hostはappのcontainer 8080をこの`<address>:<port>`へpublishします。

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.attos-hoyo-dashboard.dataDir` | null or string | `null` | Persistent root whose postgres/ directory is the PostgreSQL container's /var/lib/postgresql; required when deployed locally. |
| `modules.attos-hoyo-dashboard.enable` | boolean | `false` | Whether to enable AttOsHoYoDashboard HoYoLAB dashboard. |
| `modules.attos-hoyo-dashboard.environmentFile` | null or string | `null` | Runtime environment file for the app and PostgreSQL: DB_PASSWORD and the same value as POSTGRES_PASSWORD, HOYOLAB_COOKIE_KEY and the first-start INITIAL_ADMIN_PASSWORD. |
| `modules.attos-hoyo-dashboard.hostname` | string matching the pattern [a-zA-Z0-9]([a-zA-Z0-9.-]*[a-zA-Z0-9])? | `"localhost"` | Hostname advertised by the standalone service; does not register DNS or a proxy route. |
| `modules.attos-hoyo-dashboard.initialAdminUsername` | string matching the pattern [A-Za-z0-9._-]{1,64} | `"admin"` | Administrator created on first start while no users exist; changing it later does not rename existing users. |
| `modules.attos-hoyo-dashboard.metricsEnvironmentFile` | null or string | `null` | Optional runtime dotenv file containing METRICS_TOKEN (16+ visible ASCII characters), added to the app container's environment files. AHD serves /metrics only when the token is set. |
| `modules.attos-hoyo-dashboard.timezoneOffset` | null or string matching the pattern [+-][0-9]{2}:[0-9]{2} | `null` | Fixed UTC offset (TIMEZONE_OFFSET) used for the dashboard's daily reset times; required when deployed locally. Nix cannot derive it from time.timeZone. |
| `modules.public-services.<name>.attos-hoyo-dashboard.backendUrl` | null or non-empty string | `null` | HTTP upstream reachable by the gateway, with an explicit port (for example http://10.250.0.2:3000); required when enabled. The owner publishes the service on this address and port. |
| `modules.public-services.<name>.attos-hoyo-dashboard.dataDir` | null or string | `null` | Persistent root whose postgres/ directory is the PostgreSQL container's /var/lib/postgresql; required when deployed locally. |
| `modules.public-services.<name>.attos-hoyo-dashboard.deploy` | boolean | `true` | Deploy on the owner host when enabled. False explicitly registers an externally managed endpoint without creating local dependencies or units. |
| `modules.public-services.<name>.attos-hoyo-dashboard.enable` | boolean | `false` | Whether to enable AttOsHoYoDashboard HoYoLAB dashboard. |
| `modules.public-services.<name>.attos-hoyo-dashboard.environmentFile` | null or string | `null` | Runtime environment file for the app and PostgreSQL: DB_PASSWORD and the same value as POSTGRES_PASSWORD, HOYOLAB_COOKIE_KEY and the first-start INITIAL_ADMIN_PASSWORD. |
| `modules.public-services.<name>.attos-hoyo-dashboard.host` | null or non-empty string | `null` | Owner's networking.hostName, required when enabled. Every fleet configuration imports the same registry; only this host deploys the service. |
| `modules.public-services.<name>.attos-hoyo-dashboard.initialAdminUsername` | string matching the pattern [A-Za-z0-9._-]{1,64} | `"admin"` | Administrator created on first start while no users exist; changing it later does not rename existing users. |
| `modules.public-services.<name>.attos-hoyo-dashboard.metricsEnvironmentFile` | null or string | `null` | Optional runtime dotenv file containing METRICS_TOKEN (16+ visible ASCII characters), added to the app container's environment files. AHD serves /metrics only when the token is set. |
| `modules.public-services.<name>.attos-hoyo-dashboard.private` | boolean | `false` | Restrict this service's gateway HTTP/TCP routes to the configured private networks. The hostname is excluded from public CNAMEs only when every enabled service on it is private. |
| `modules.public-services.<name>.attos-hoyo-dashboard.privateExtraNetworks` | list of non-empty string | `[ ]` | Additional source ranges admitted to this service's private HTTP gateway routes on top of modules.traefik.privateNetworks; requires private = true. Does not change TCP routes. |
| `modules.public-services.<name>.attos-hoyo-dashboard.timezoneOffset` | null or string matching the pattern [+-][0-9]{2}:[0-9]{2} | `null` | Fixed UTC offset (TIMEZONE_OFFSET) used for the dashboard's daily reset times; required when deployed locally. Nix cannot derive it from time.timeZone. |

<!-- attos-options:end -->

moduleが設定する非秘密env（`mkDefault`）：`DB_HOST=db`、`DB_PORT=5432`、`DB_NAME`/`DB_USER=attos_dashboard`、`BIND_ADDR=0.0.0.0:8080`、`PUBLIC_ORIGIN`（公開時`https://<FQDN>`）、`RP_ID`（FQDN）、`SESSION_TTL_DAYS=7`、`TIMEZONE_OFFSET`（`timezoneOffset`）、`INITIAL_ADMIN_USERNAME`（`initialAdminUsername`）、DBコンテナーの`POSTGRES_USER`/`POSTGRES_DB=attos_dashboard`。変更は標準`virtualisation.oci-containers.containers.attos-hoyo-dashboard.environment`で行います。

## 設定例

```nix
modules.public-services."hoyo.example.org".attos-hoyo-dashboard = {
  enable = true;
  host = "server";
  backendUrl = "http://10.250.0.2:8082";
  dataDir = "/srv/attos-hoyo-dashboard";
  environmentFile = "/run/secrets/attos-hoyo-dashboard/app.env";
  timezoneOffset = "+09:00";
};
```

## 設定の注意

- appは1インスタンス限定です（singleton assertion）。
- 起動時にDB migrationと初期管理者作成を行います。初期管理者はユーザー0人のときだけ作成され、初回ログインでパスワード変更が必要です。
- **DBと`HOYOLAB_COOKIE_KEY`をセットでbackup**します。鍵の変更・再暗号化ツールはなく、鍵を変えると保存済みCookieを復号できません。
- `DB_NAME`・`DB_USER`・DBパスワードは初回初期化用で、既存DBへは反映されません。
- 同じenvファイルをDBコンテナーにも渡すため、DBコンテナーからも`HOYOLAB_COOKIE_KEY`が見えます。
- `metricsEnvironmentFile`はDBコンテナーには渡しません。Prometheusなど`/metrics`を取る側にも同じ値を渡します（例: 両hostの鍵で暗号化したdotenvを、取る側では`METRICS_TOKEN`だけ取り出して`credentials_file`にする）。
- `dependsOn`は起動順序だけです。PostgreSQLの受付開始前にappが終了した場合は`--restart=unless-stopped`で再試行します。
- mountは`postgres:/var/lib/postgresql`（PostgreSQL 18のPGDATAはその下の`18/docker`）。directoryはroot:root 0755で、PGDATAはentrypointが作成・所有します。
- 私設bridge `attos-hoyo-dashboard`（DB alias `db`）はcreate-only。両コンテナーともこのbridgeだけに接続します。
- image更新はversionとindex digestを同時に変更します。起動時のDB更新を伴うため、ロールバックにDB復元が必要な場合があります。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/attos-hoyo-dashboard/default.nix): 公開option・singleton検査・Docker依存。
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/attos-hoyo-dashboard/nixos.nix): tmpfiles・network・2つのOCI定義。
