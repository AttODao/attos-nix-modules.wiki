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

| option | 型 | 既定値 | 用途・必須条件 |
| --- | --- | --- | --- |
| `enable` / `host` / `deploy` / `private` / `backendUrl` | | | [公開サービス](module-public-services)共通 |
| `dataDir` | null または絶対runtime path文字列 | `null` | local配備時必須。`postgres/`のroot |
| `environmentFile` | null または絶対runtime path文字列 | `null` | local配備時必須。appとPostgreSQLが共用するruntime env：`DB_PASSWORD`と同じ値の`POSTGRES_PASSWORD`、`HOYOLAB_COOKIE_KEY`（64桁hex）、初回の`INITIAL_ADMIN_PASSWORD`（12〜256 byte） |
| `metricsEnvironmentFile` | null または絶対runtime path文字列 | `null` | 任意。`METRICS_TOKEN=…`（16文字以上）を含むdotenv。app containerだけへ追加で渡し、設定したときだけ`/metrics`が`Authorization: Bearer <METRICS_TOKEN>`付きで使える |
| `initialAdminUsername` | ASCII英数字・`._-`の1〜64文字 | `"admin"` | ユーザー0人の初回起動時に作成する管理者名。後から変更しても既存ユーザー名は変わらない |
| `timezoneOffset` | null または`[+-]HH:MM` | `null` | local配備時必須。日次resetの基準にする固定UTC offset（`TIMEZONE_OFFSET`）。Nixは`time.timeZone`からoffsetを導けない |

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
