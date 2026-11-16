# karakeep

Karakeep・Meilisearch・Chromiumをnixpkgsのnative NixOS serviceで動かし、Webページの収集・全文検索・アーカイブを提供します。Home Manager設定とDocker依存はありません。単独利用は`modules.karakeep.enable = true`（127.0.0.1:3001）。[公開サービスAPI](module-public-services)の同じtyped入力を共用します。

## Package

`services.karakeep.package`、`services.meilisearch.package`、Chromiumは利用ホストのnixpkgsを使います。versionは利用側の`flake.lock`を参照してください。CJK fontは`pkgs.noto-fonts-cjk-sans`をsystem fontconfigへ追加します。

`attopkgs.karakeep-monolith`をworkersのPATH先頭へ追加し、nixpkgsのmonolithより優先します。利用ホストの`pkgs.monolith`へのoverrideで、versionはその`flake.lock`のnixpkgsに従います。patchとinstall checkは[package.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/ka/karakeep-monolith/package.nix)を参照してください。patchはarchive内のfragment navigation（`#...` link）をarchiveのURLへ書き換えます。

## 公開API

`modules.public-services."<FQDN>".karakeep`以下に指定します。共通optionは[公開サービスAPI](module-public-services)を参照してください。`enable`は既定false、`deploy`はtrue、`private`はfalse、`host`・`backendUrl`はnullで、有効な公開recordでは所有OS名と明示port付きHTTP backendUrlが必須です。`privateExtraNetworks`は既定`[]`で、非空ならprivateが必要です。

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.karakeep.dataDir` | null or string | `null` | Persistent root whose data/ directory is bind-mounted as the Karakeep state directory (/var/lib/karakeep). Meilisearch keeps its rebuildable index in its own state directory. |
| `modules.karakeep.enable` | boolean | `false` | Whether to enable shared Karakeep service. |
| `modules.karakeep.environment` | attribute set of string | `{ }` | Nonsecret Karakeep application settings, including inference/embedding endpoints and models. Credentials belong in environmentFile, never here. |
| `modules.karakeep.environmentFile` | null or string | `null` | Runtime environment file for Karakeep; must define NEXTAUTH_SECRET and MEILI_MASTER_KEY (the latter also becomes the Meilisearch master key). |
| `modules.karakeep.hostname` | string matching the pattern [a-zA-Z0-9]([a-zA-Z0-9.-]*[a-zA-Z0-9])? | `"localhost"` | Hostname advertised by the standalone service; does not register DNS or a proxy route. |
| `modules.public-services.<name>.karakeep.backendUrl` | null or non-empty string | `null` | HTTP upstream reachable by the gateway, with an explicit port (for example http://10.250.0.2:3000); required when enabled. The owner publishes the service on this address and port. |
| `modules.public-services.<name>.karakeep.dataDir` | null or string | `null` | Persistent root whose data/ directory is bind-mounted as the Karakeep state directory (/var/lib/karakeep). Meilisearch keeps its rebuildable index in its own state directory. |
| `modules.public-services.<name>.karakeep.deploy` | boolean | `true` | Deploy on the owner host when enabled. False explicitly registers an externally managed endpoint without creating local dependencies or units. |
| `modules.public-services.<name>.karakeep.enable` | boolean | `false` | Whether to enable shared Karakeep service. |
| `modules.public-services.<name>.karakeep.environment` | attribute set of string | `{ }` | Nonsecret Karakeep application settings, including inference/embedding endpoints and models. Credentials belong in environmentFile, never here. |
| `modules.public-services.<name>.karakeep.environmentFile` | null or string | `null` | Runtime environment file for Karakeep; must define NEXTAUTH_SECRET and MEILI_MASTER_KEY (the latter also becomes the Meilisearch master key). |
| `modules.public-services.<name>.karakeep.host` | null or non-empty string | `null` | Owner's networking.hostName, required when enabled. Every fleet configuration imports the same registry; only this host deploys the service. |
| `modules.public-services.<name>.karakeep.private` | boolean | `false` | Restrict this service's gateway HTTP/TCP routes to the configured private networks. The hostname is excluded from public CNAMEs only when every enabled service on it is private. |
| `modules.public-services.<name>.karakeep.privateExtraNetworks` | list of non-empty string | `[ ]` | Additional source ranges admitted to this service's private HTTP gateway routes on top of modules.traefik.privateNetworks; requires private = true. Does not change TCP routes. |

<!-- attos-options:end -->

所有OSで`enable && deploy && host一致`のときだけ配備します。無効・別owner・deploy=falseではlocal保存先・secret・unitを要求しません。単独利用にはhostname（既定localhost）があり、公開用host/deploy/private/backendUrlは不要です。

```nix
modules.public-services."keep.example.org".karakeep = {
  enable = true;
  host = "server";
  backendUrl = "http://10.250.0.2:3001";
  dataDir = "/srv/karakeep";
  environmentFile = "/run/secrets/karakeep.env";
};
```

## 動作と注意

- Webは公開時にbackendUrlのaddress:port、単独時に127.0.0.1:3001でlistenします。公開非loopback endpointのfirewallは宛先address・portだけを開けます。Webはnetwork-onlineの後に起動します。
- `${dataDir}/data`をhostの`fileSystems`で`/var/lib/karakeep`へbind mountします（`x-systemd.requires-mounts-for=${dataDir}`）。nixpkgsのunitは`/var/lib/karakeep/settings.env`をhost側で`EnvironmentFile`として読むため、unit内だけの`BindPaths`では起動しません。`karakeep-init`・`karakeep-workers`・`karakeep-web`はこのmountを`RequiresMountsFor`で待ちます。rootは0755 root:root、dataは0750 karakeep:karakeepで、tmpfilesの`Z`で既存fileの所有者も再帰的に引き継ぎます（既存leafのmodeは変更しない）。各tmpfiles leafはmkDefaultです。
- Meilisearchは独自のDynamicUser StateDirectory（実体`/var/lib/private/meilisearch`）へ再生成可能なindexを保持します。`karakeep-meilisearch-key`がrootでenvの`MEILI_MASTER_KEY=`（先頭exportと1組の引用符を許容）を読み、空なら失敗します。値をjournalへ出さず、root専用`/run/karakeep-meilisearch/master-key`を作り、MeilisearchがLoadCredentialで読みます。rotation時はkey unit・Meilisearch・web・workersを再起動します。
- Chromiumは127.0.0.1:9222、Meilisearchの既定listenerはlocalhost:7700（Karakeepは127.0.0.1:7700へ接続）。外部へDevToolsを公開しないでください。Chromium wrapperはnixpkgsのheadless引数にAutomationControlled無効化と1440x900を加えます。
- `NEXTAUTH_URL`とarchive fragment prefixはservice URLから導出します。WAL・rate limiting・full-page archiveを有効にし、Monolith timeout300秒、crawler job timeout900秒、LOG_LEVEL=noticeが既定です。推論endpoint/model/credentialは固定しません。
- **移行:** 停止中に既存dataの整合性あるbackupを取り、data rootを維持してnativeへ移します。旧Meilisearch indexは使わず新stateを作り、Karakeep管理画面から再indexします。nixpkgs packageが既存DBを作ったversionより古くないかを確認し、互換性不明なら適用しないでください。
- runtime pathは引用符付き絶対文字列を使い、Nix path literal・store内・colon・改行は拒否します。RequiresMountsForはsecretの生成完了を保証しません。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/karakeep/default.nix): 公開option・assertion。
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/karakeep/nixos.nix): native service・bind mount・tmpfiles・master key・font・firewall。
