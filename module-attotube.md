# AttOTube

単独利用は `modules.attotube.enable = true`（localhost既定: 8660、`public_origin = http://localhost:8660`）。条件は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN連携の説明は公開record経由の場合です。

YouTube・niconico・Twitchの動画をyt-dlpで保存し、購読・キュー・Jellyfinの更新をWeb UIで扱うサーバー [AttOTube](https://git.attodao.cc/AttODao/AttOTube)（serverとWeb UI）を動かします。公開サービス種類 `attotube` として `modules.public-services."<FQDN>".attotube` で配備します。

**Scope:** NixOSのみ。Home Manager設定はなく、Dockerは使いません。

公開名とgatewayの設定は[公開サービス](module-public-services)を参照してください。有効な公開登録では `backendUrl = "http://<address>:<port>"`（port明示）が必須で、所有hostはそのaddress:portでlistenし、`127.x`以外ならfirewallをその宛先とportだけ開けます。

## Package

Forgejo release（tag `vX.Y.Z`）のx86_64 Linux向けstatic musl tarballを `attopkgs.attotube` として使います（`bin/attotube`、`share/attotube/ui`、`share/attotube/extension/attotube-extension-<版>.zip`）。
- version・取得URL・hashは `packages/by-name/at/attotube/package.nix` にあります。`update-packages` がreleaseを更新します。
- sourceのbuild・test・releaseは [AttOTube repo](https://git.attodao.cc/AttODao/AttOTube) のCIで行います。設定の形と画面の仕様はその repo の `docs/design.md` にあります。
- Firefox拡張のzipは同梱するだけで、どのブラウザにも入れません（署名なし）。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.attotube.controlSocketGroup` | null or non-empty string | `null` | Group allowed to use the control socket /run/attotube/control.sock (`attotube ctl --config /etc/attotube/config.toml`: status, add, check, queue, refresh); null creates no socket. The group must exist. |
| `modules.attotube.enable` | boolean | `false` | Whether to enable AttOTube video downloader (server and web UI). |
| `modules.attotube.group` | non-empty string | `"attotube"` | Primary group of the service; created only for the default name. |
| `modules.attotube.hostname` | string matching the pattern [a-zA-Z0-9]([a-zA-Z0-9.-]*[a-zA-Z0-9])? | `"localhost"` | Hostname advertised by the standalone service; does not register DNS or a proxy route. |
| `modules.attotube.jellyfinApiKeyFile` | null or string | `null` | Runtime file with a Jellyfin API key, passed with LoadCredential (never copied into the Nix store); it takes precedence over a key entered in the web UI. null leaves the key to the web UI. |
| `modules.attotube.jellyfinPathMap.*.host` | string | — | The same directory on this host. |
| `modules.attotube.jellyfinPathMap.*.jellyfin` | string | — | Path as Jellyfin sees it. |
| `modules.attotube.jellyfinUrl` | string matching the pattern https?://[^[:space:]]+ | `"http://127.0.0.1:8096"` | Jellyfin base URL the server calls (library list, refresh after downloads); the web UI can change it later. |
| `modules.attotube.jellyfinWebUrl` | null or string matching the pattern https?://[^[:space:]]+ | `null` | Public Jellyfin URL behind the "open in Jellyfin" button; null hides the button. |
| `modules.attotube.libraryFolders` | list of string matching the pattern [^/.[:cntrl:]][^/[:cntrl:]]* | `[ "YouTube" "Twitch" "niconico" ]` | Folders created below saveRoot (0755, `user`:`group`) and offered as destinations until the Jellyfin library list has been read once (`library_folders`). |
| `modules.attotube.migrateCookieFile` | null or string | `null` | Runtime YouTube cookie file imported by the migration units (LoadCredential); needs migrateFrom. |
| `modules.attotube.migrateFrom` | null or string | `null` | ytdl-sub output root (with YouTube/ and Twitch/) to move into AttOTube: creates attotube-migrate-dry-run.service and attotube-migrate.service, started by hand only. It must be on the same file system as saveRoot; the units may write their common parent directory. |
| `modules.attotube.migrateSubscriptions` | attribute set of string matching the pattern https?://[^[:space:]]+ | `{ }` | Subscriptions the migration creates, by ytdl-sub folder name (`--subscription <folder>=<url>`); needs migrateFrom. YouTube channels must be given as /channel/UC… URLs. |
| `modules.attotube.package` | null or package | `null` | AttOTube package (bin/attotube and share/attotube/ui); null uses attopkgs.attotube. |
| `modules.attotube.saveRoot` | null or string | `null` | Root of the downloads (`save_root`); created with `libraryFolders` below it, owned by `user`:`group`, and written by the service only there. Required when deployed locally. |
| `modules.attotube.selfUpdate` | boolean | `true` | Fetch newer official yt-dlp releases (zipapp, SHA-256 checked) into the state directory and use them when newer than the bundled one; needs HTTPS to GitHub. |
| `modules.attotube.sessionIdleHours` | null or (positive integer, meaning &gt;0) | `null` | Hours without a request after which a login session ends; null keeps the server default (168). |
| `modules.attotube.sessionMaxDays` | null or (positive integer, meaning &gt;0) | `null` | Days after login at which a session ends; null keeps the server default (30). |
| `modules.attotube.stateDirectory` | string matching the pattern [a-z][a-z0-9-]* | `"attotube"` | Name of the state directory under /var/lib (0700: SQLite database, cookies, API key, updated yt-dlp copies). |
| `modules.attotube.trustedProxies` | list of non-empty string | `[ ]` | Peers (plain IP addresses) whose rightmost X-Forwarded-For names the client for the login attempt limit; list the gateway (Traefik) address of a public deployment. |
| `modules.attotube.user` | non-empty string | `"attotube"` | Account running the service and owning the state directory and saveRoot; the system user is created only for the default name, any other account is the consumer's. |
| `modules.attotube.ytdlpExtraArgs` | list of string | `[ ]` | Arguments added to every yt-dlp call. |
| `modules.attotube.ytdlpPackage` | null or package | `null` | yt-dlp bundled with the service; its dependencies (with optional-dependencies.default, which holds yt-dlp-ejs) form the Python that runs self-updated copies. null uses the host's pkgs.yt-dlp. |
| `modules.public-services.<name>.attotube.backendUrl` | null or non-empty string | `null` | HTTP upstream reachable by the gateway, with an explicit port (for example http://10.250.0.2:3000); required when enabled. The owner publishes the service on this address and port. |
| `modules.public-services.<name>.attotube.controlSocketGroup` | null or non-empty string | `null` | Group allowed to use the control socket /run/attotube/control.sock (`attotube ctl --config /etc/attotube/config.toml`: status, add, check, queue, refresh); null creates no socket. The group must exist. |
| `modules.public-services.<name>.attotube.deploy` | boolean | `true` | Deploy on the owner host when enabled. False explicitly registers an externally managed endpoint without creating local dependencies or units. |
| `modules.public-services.<name>.attotube.enable` | boolean | `false` | Whether to enable AttOTube video downloader (server and web UI). |
| `modules.public-services.<name>.attotube.group` | non-empty string | `"attotube"` | Primary group of the service; created only for the default name. |
| `modules.public-services.<name>.attotube.host` | null or non-empty string | `null` | Owner's networking.hostName, required when enabled. Every fleet configuration imports the same registry; only this host deploys the service. |
| `modules.public-services.<name>.attotube.jellyfinApiKeyFile` | null or string | `null` | Runtime file with a Jellyfin API key, passed with LoadCredential (never copied into the Nix store); it takes precedence over a key entered in the web UI. null leaves the key to the web UI. |
| `modules.public-services.<name>.attotube.jellyfinPathMap.*.host` | string | — | The same directory on this host. |
| `modules.public-services.<name>.attotube.jellyfinPathMap.*.jellyfin` | string | — | Path as Jellyfin sees it. |
| `modules.public-services.<name>.attotube.jellyfinUrl` | string matching the pattern https?://[^[:space:]]+ | `"http://127.0.0.1:8096"` | Jellyfin base URL the server calls (library list, refresh after downloads); the web UI can change it later. |
| `modules.public-services.<name>.attotube.jellyfinWebUrl` | null or string matching the pattern https?://[^[:space:]]+ | `null` | Public Jellyfin URL behind the "open in Jellyfin" button; null hides the button. |
| `modules.public-services.<name>.attotube.libraryFolders` | list of string matching the pattern [^/.[:cntrl:]][^/[:cntrl:]]* | `[ "YouTube" "Twitch" "niconico" ]` | Folders created below saveRoot (0755, `user`:`group`) and offered as destinations until the Jellyfin library list has been read once (`library_folders`). |
| `modules.public-services.<name>.attotube.migrateCookieFile` | null or string | `null` | Runtime YouTube cookie file imported by the migration units (LoadCredential); needs migrateFrom. |
| `modules.public-services.<name>.attotube.migrateFrom` | null or string | `null` | ytdl-sub output root (with YouTube/ and Twitch/) to move into AttOTube: creates attotube-migrate-dry-run.service and attotube-migrate.service, started by hand only. It must be on the same file system as saveRoot; the units may write their common parent directory. |
| `modules.public-services.<name>.attotube.migrateSubscriptions` | attribute set of string matching the pattern https?://[^[:space:]]+ | `{ }` | Subscriptions the migration creates, by ytdl-sub folder name (`--subscription <folder>=<url>`); needs migrateFrom. YouTube channels must be given as /channel/UC… URLs. |
| `modules.public-services.<name>.attotube.package` | null or package | `null` | AttOTube package (bin/attotube and share/attotube/ui); null uses attopkgs.attotube. |
| `modules.public-services.<name>.attotube.private` | boolean | `false` | Restrict this service's gateway HTTP/TCP routes to the configured private networks. The hostname is excluded from public CNAMEs only when every enabled service on it is private. |
| `modules.public-services.<name>.attotube.privateExtraNetworks` | list of non-empty string | `[ ]` | Additional source ranges admitted to this service's private HTTP gateway routes on top of modules.traefik.privateNetworks; requires private = true. Does not change TCP routes. |
| `modules.public-services.<name>.attotube.saveRoot` | null or string | `null` | Root of the downloads (`save_root`); created with `libraryFolders` below it, owned by `user`:`group`, and written by the service only there. Required when deployed locally. |
| `modules.public-services.<name>.attotube.selfUpdate` | boolean | `true` | Fetch newer official yt-dlp releases (zipapp, SHA-256 checked) into the state directory and use them when newer than the bundled one; needs HTTPS to GitHub. |
| `modules.public-services.<name>.attotube.sessionIdleHours` | null or (positive integer, meaning &gt;0) | `null` | Hours without a request after which a login session ends; null keeps the server default (168). |
| `modules.public-services.<name>.attotube.sessionMaxDays` | null or (positive integer, meaning &gt;0) | `null` | Days after login at which a session ends; null keeps the server default (30). |
| `modules.public-services.<name>.attotube.stateDirectory` | string matching the pattern [a-z][a-z0-9-]* | `"attotube"` | Name of the state directory under /var/lib (0700: SQLite database, cookies, API key, updated yt-dlp copies). |
| `modules.public-services.<name>.attotube.trustedProxies` | list of non-empty string | `[ ]` | Peers (plain IP addresses) whose rightmost X-Forwarded-For names the client for the login attempt limit; list the gateway (Traefik) address of a public deployment. |
| `modules.public-services.<name>.attotube.user` | non-empty string | `"attotube"` | Account running the service and owning the state directory and saveRoot; the system user is created only for the default name, any other account is the consumer's. |
| `modules.public-services.<name>.attotube.ytdlpExtraArgs` | list of string | `[ ]` | Arguments added to every yt-dlp call. |
| `modules.public-services.<name>.attotube.ytdlpPackage` | null or package | `null` | yt-dlp bundled with the service; its dependencies (with optional-dependencies.default, which holds yt-dlp-ejs) form the Python that runs self-updated copies. null uses the host's pkgs.yt-dlp. |

<!-- attos-options:end -->

## 生成されるもの

- `config.toml` をoptionから生成し、build時に `attotube check-config` で検証します。同じファイルを `/etc/attotube/config.toml` にも置きます（`passwd`・`ctl` で使います）。`environment.systemPackages` に `attotube` を入れます。
- `[tools]`：`ytdlpPackage`（null＝利用ホストの `pkgs.yt-dlp`）の `bin/yt-dlp`、その `dependencies` と `optional-dependencies.default`（YouTubeのJS challengeを解く yt-dlp-ejs を含む）入りの `python3`（`selfUpdate` で取った公式の zipapp を動かす）、`ffmpeg-headless.bin`、subprocessのPATHにdeno。
- unit `attotube.service`：`user`:`group`（既定 `attotube` のときだけsystem user・groupを作る。既存のaccountを渡すとそのaccountで動く）、`StateDirectory`（0700、既定 `/var/lib/attotube`：SQLite、Cookie、API key、更新版のyt-dlp）、`ReadWritePaths = [ saveRoot ]`、`RequiresMountsFor = [ saveRoot ]`、`UMask=0022`（Jellyfinが読めるように。秘密のファイルはserverが0600で作る）、`Restart=always`。sandboxは[ytdl-sub](module-ytdl-sub)のunitと同じ（`PrivateUsers`、`ProtectSystem=strict`、`ProtectHome`、`PrivateTmp`、`PrivateDevices`、`ProtectKernel*`、`ProtectControlGroups`、`ProtectClock`、`ProtectHostname`、`ProtectProc=invisible`、`ProcSubset=pid`、`RestrictNamespaces`、`RestrictRealtime`、`RestrictSUIDSGID`、`LockPersonality`、`SystemCallArchitectures=native`、`CapabilityBoundingSet=`、`RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6`、`NoNewPrivileges`）。denoのJITのため `MemoryDenyWriteExecute` は付けません。`selfUpdate`（既定true）にはGitHub（`api.github.com`・`github.com`・`objects.githubusercontent.com`）へのHTTPSが要ります。
- tmpfiles：`saveRoot` と、その下の `libraryFolders`（既定 `YouTube`・`Twitch`・`niconico`）を `user`:`group` の0755で作ります。
- `jellyfinApiKeyFile`：runtime pathを `LoadCredential` で渡し、設定の `api_key_file = /run/credentials/attotube.service/jellyfin-api-key` にします（画面で入れたkeyより優先）。値はNix storeに入りません。
- `controlSocketGroup`：tmpfilesで `/run/attotube` を `user`:そのgroup・`2750`（setgid）で作り（unitの`ReadWritePaths`。`RuntimeDirectory`にはしません：systemdがExec*のたびに持ち主とmodeを戻すため）、serverが作るsocket `/run/attotube/control.sock`（0660）がそのgroupを継ぎます。そのgroupのuserは `attotube ctl --config /etc/attotube/config.toml <status|add|check|queue|refresh>` を使えます（削除・設定・Cookie・tokenは扱えません）。groupは存在する必要があります（評価で確かめます）。

パスワード：配備したホストで次を実行します（未設定の間は誰もログインできません）。

```sh
sudo attotube passwd --config /etc/attotube/config.toml
```

## Jellyfin

`saveRoot` を[Jellyfin](module-jellyfin)の `mediaDirs` に入れると、Jellyfinから同じpathで見えるので `jellyfinPathMap` は空のままでよいです。Jellyfinの「ホームビデオと写真」のライブラリを `saveRoot/<フォルダ>` に作り、AttOTubeの画面でAPI keyを入れる（または `jellyfinApiKeyFile`）と、ライブラリの一覧が保存先になり、ダウンロードのあとにJellyfinを更新します。

## ytdl-subからの移行

`migrateFrom`（ytdl-subの出力の根。`YouTube/`・`Twitch/` を含む）を書くと、手動でだけ始めるoneshotのunitを2つ作ります（どのtargetにもwantされません）。

- `attotube-migrate-dry-run.service`：`attotube migrate-ytdl-sub --config … --source <migrateFrom> [--subscription <フォルダ>=<URL>]… [--cookie-file …]`。計画をjournalにJSONと要約で出し、何も書きません。
- `attotube-migrate.service`：同じ引数に `--apply`。動画とサムネイルを `rename` で `saveRoot/<サイトのフォルダ>` へ移し、DBに記録します。再実行しても同じ結果です。
- `migrateSubscriptions`（ytdl-subのフォルダ名 → URL）が `--subscription` に、`migrateCookieFile`（YouTubeのCookie、runtime path）が `LoadCredential` と `--cookie-file %d/migrate-cookie` になります。YouTubeのchannelは `/channel/UC…` のURLで書きます。
- `rename(2)` は同じfile systemでもmount pointをまたぐと `EXDEV` で失敗し、`ReadWritePaths` の各項目は別々のbind mountになります。そのため2つのunitは `saveRoot` と `migrateFrom` の**共通の親directory**を書けるようにします（例：`/mnt/disk02/attotube` と `/mnt/disk02/ytdl-sub` なら `/mnt/disk02`）。両方が同じfile systemにあり、共通の親が `/` でないことが条件です（評価で確かめます）。
- 移行が終わったら `migrateFrom`・`migrateCookieFile`・`migrateSubscriptions` を外します。元の `.nfo` などは元の場所に残ります。

```sh
sudo systemctl start attotube-migrate-dry-run.service
journalctl -u attotube-migrate-dry-run.service -o cat | tail
```

## 設定例

```nix
{
  networking.hostName = "server";
  modules.public-services."tube.example.org".attotube = {
    enable = true;
    host = "server";
    backendUrl = "http://10.0.0.2:8660";
    saveRoot = "/srv/media/attotube";
    trustedProxies = [ "10.0.0.1" ]; # gateway（Traefik）の送信元
    jellyfinWebUrl = "https://media.example.org";
    controlSocketGroup = "operators";
  };
  modules.public-services."media.example.org".jellyfin.mediaDirs = [ "/srv/media/attotube" ];
}
```

## 設定の注意

- local配置は各所有hostで1件までです。
- `trustedProxies`（既定 `[]`）にgatewayのaddressを書かないと、全員のログイン試行がgatewayのaddressとして数えられます。
- gatewayのTraefikで `fail2ban.enable` のとき、`POST /api/v1/auth/login` の401（パスワード違い）を数えます（[Traefik](module-traefik)）。
- HyperMonitorには `attotube.service` と `/api/v1/health` のprobeで出ます（`modules.service-catalog`）。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/attotube/default.nix)：公開option、assertion。
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/attotube/nixos.nix)：設定の生成と検証、unit、tmpfiles、移行unit。
- [catalog.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/attotube/catalog.nix)：HyperMonitorとattos-deck-agentへの宣言。
