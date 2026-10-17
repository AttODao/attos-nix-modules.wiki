# jellyfin

単独利用は `modules.jellyfin.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gateway/Swarmを不要にします（localhost既定: 8096）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN/Swarm連携説明は公開record経由の場合です。

JellyfinメディアサーバーをDocker OCI containerで配置し、consumer所有の音楽・動画とytdl-subの取得済みmediaをmountします。NixOS scopeのみ、HMユーザー不要です。[Docker](module-docker)を自動有効化し、公開record経由のlocal配置では[Swarm](module-swarm)・[ytdl-sub](module-ytdl-sub)も自動有効化します。

## Packageとバージョン

| 対象 | sourceの既定値 | 固定状況 |
| --- | --- | --- |
| Jellyfin OCI | `jellyfin/jellyfin:12.1@sha256:78d3ea1207d1322471fcac39a614f004f2ccf7e878f95ab2977d752f07e4dd7e` | tag・digest固定 |
| 依存ytdl-sub OCI | `ghcr.io/jmbannon/ytdl-sub:2026.08.26.post1@sha256:f96bcf1d2896da0177f9c7964407c27830571d1eb96a5886abd605140c69e278` | tag・digest固定、`pull = "always"` |

image・container user・environmentの既定は`lib.mkDefault`です。nativeの`services.jellyfin` / `pkgs.jellyfin`は使いません。

## 設定項目

ローカル配備は`enable && deploy && host == networking.hostName`のときだけです。別hostの登録や`deploy = false`では保存先・secret・ローカル依存を要求しません。各OSは同じ登録をimportし、通常は`deploy = true`のまま所有hostを選びます。`false`は管理外backendの登録用です。HTTP upstreamは`backendUrl = null`なら内部の`http://jellyfin:8096`で、gatewayが同じ`backend-jellyfin` overlayへ参加する構成が前提です。`deploy = false`の登録では`backendUrl`が必須です。
同種OCIサービスの内部名は共通なので、FQDNごとに別hostのbackendを分離する仕組みではありません。

すべて`modules.public-services."<FQDN>".jellyfin`に指定します。

| option | 型 | 既定値 | 必須条件・意味 |
| --- | --- | --- | --- |
| `enable` | `bool` | `false` | hostnameへの登録 |
| `deploy` | `bool` | `true` | 所有hostに配備（既定true）。`false`は登録のみ |
| `private` | `bool` | `false` | 公開CNAMEから除外・Traefik allowlist |
| `host` | `nullOr nonEmptyStr` | `null` | 有効時必須。配備所有者の`networking.hostName` |
| `dataDir` | `nullOr absolutePath文字列` | `null` | local配置時必須。`cache/config/fonts/music/video`を含むroot |
| `mediaDir` | `nullOr absolutePath文字列` | `null` | 公開local配置時必須（単独時は任意）。YouTube・Twitchを含むytdl-sub media root |
| `backendUrl` | `nullOr nonEmptyStr` | `null` | 明示HTTP(S) upstream。`deploy = false`時必須、nullは内部OCI DNS |

指定した値の型検査は無効時にも適用されます。runtime pathは引用符付き絶対文字列とし、Nix path literal・store内・colon・改行を拒否します。

依存の`modules.ytdl-sub`ではlocal有効化時に`dataDir`・`cookieFile`・`subscriptionFiles.youtube`・`subscriptionFiles.twitch`・`uid`・`gid`も必須です。これらはJellyfinの`mediaDir`から自動導出されません。型・運用は[ytdl-sub](module-ytdl-sub)参照。

関連する標準optionは`virtualisation.oci-containers.containers.jellyfin.{image,user,environment,volumes,networks,extraOptions,autoRemoveOnStop}`、`systemd.services.docker-jellyfin`、`virtualisation.docker`です。OCIの各既定値はフィールドごとの`mkDefault`で、通常代入でscalar/listを置換できます。必要な依存enable・unit順序/mount要件は保持します。container userは既定`"0:0"`、envは`TZ = "Asia/Tokyo"`と`JELLYFIN_PublishedServerUrl = "https://<FQDN>"`。GPUのdevice mapping・driver・unfree policyはconsumer側で指定します。

## 設定例

local配置には[Swarm](module-swarm)のrole別入力が必要です。以下はmanager例です。

```nix
{
  networking.hostName = "server"; # hostと一致させる
  modules.swarm = {
    role = "manager";
    advertiseAddress = "10.250.0.1";
  };
  modules.public-services."media.example.org".jellyfin = {
    enable = true;
    host = "server";
    dataDir = "/srv/jellyfin";
    mediaDir = "/srv/downloads";
  };
  modules.ytdl-sub = {
    dataDir = "/srv/downloads";
    cookieFile = "/run/secrets/download-cookies.txt";
    subscriptionFiles = {
      youtube = ./subscriptions/youtube.yaml;
      twitch = ./subscriptions/twitch.yaml;
    };
    uid = 1100;
    gid = 1101;
  };
}
```

subscription YAMLはconsumerが用意する有効な非秘密のNix path入力で、storeへ入ります。cookieは引用符付きruntime pathに配置します。上例は依存enableの重複指定をしません。外部HTTPS公開には別途[Traefik](module-traefik)・DNS/CNAME設定が必要です。

別ホストの登録だけならytdl-subや保存先は要求されません:

```nix
modules.public-services."media.example.org".jellyfin = {
  enable = true;
  host = "app-node";
  deploy = false;
  backendUrl = "http://10.0.0.20:8096";
};
```

## 設定の注意

- local配置は各所有hostで1件まで。小文字FQDN、visibility統一・HTTP backend重複・aliasの制約は[公開サービス](module-public-services)に従います。
- `dataDir`とその`cache/config/fonts/music/video`をroot所有0755で作成します。既存データを宣言的に置き換えません。
- mountは`config → /config`、`cache → /cache`、`music → /music`（read-write）、`video → /video`（read-only）、`fonts → /usr/local/share/fonts/custom`（read-only）、`mediaDir → /ytdl-sub`（read-only）です。mediaDirがytdl-subの保存先と一致するよう利用側で指定してください。
- 公開local配置ではytdl-subを自動有効化します。ytdl-subは3時間ごとminute 15、run-on-startなしで、設定だけをstageしmedia・download履歴を削除しません。cookieのatomic交換後は旧bind mount inodeを避けるcontainer restartが必要です。
- Jellyfinは公開時`backend-jellyfin` overlay、単独時`local-services` bridge上で動作し、network準備後に起動します。`--restart=unless-stopped`・`autoRemoveOnStop = false`・`host.docker.internal:host-gateway`を使用します。host portは単独時の`127.0.0.1:8096`だけで、DLNA専用の公開設定、GPU passthroughはこのmoduleからは追加しません。
- root実行を変える場合は標準`user`と保存先のアクセス権を整合させます。`private`はproxy側の制限で、直接backendへの経路は別途閉じます。
- ytdl-subは`pull = "always"`です。依存enableを通常優先度`false`にすると競合します。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/jellyfin/default.nix): 公開option、依存、mount・OCI・unit設定。
- [ytdl-sub/nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ytdl-sub/nixos.nix): 取得サービス・runtime設定stage。
