# ytdl-sub

upstreamの`services.ytdl-sub.instances`を使うnative版ytdl-subです。scope: NixOS。Docker不要。[Jellyfin](module-jellyfin)の公開local配置からも自動有効化されます（Jellyfin単独利用では有効化しません）。

## Packageとバージョン

| 対象 | バージョン |
| --- | --- |
| ytdl-sub（同梱yt-dlp） | 利用ホストのnixpkgsの`ytdl-sub`（`services.ytdl-sub.package`）。利用側のlockに従う |

## 設定項目

| `modules.ytdl-sub` のoption | 型・既定値 | 内容 |
| --- | --- | --- |
| `enable` | bool、false | instanceごとのservice・timerを有効化 |
| `dataDir` | null / runtime絶対path文字列、null | 有効時必須、mutable root |
| `cookieFile` | null / runtime絶対path文字列、null | 有効時必須、runtime cookie。yt-dlpが更新するためservice userが書込可能であること |
| `startConditionFile` | null / runtime絶対path文字列、null | 指定時は各unitのConditionPathExists。未作成時は取得をskip |
| `subscriptions` | attrsOf (attrsOf anything)、{} | 有効時1件以上必須。instance名（例: `youtube`・`twitch`）→ytdl-sub subscription document（Nix attrs） |
| `user` / `group` | 非空文字列、`ytdl-sub` | 取得物とcookieを所有する既存account。既定名の場合はupstreamがuser/groupを作成 |

runtime pathには引用符付きの絶対文字列を使い、Nix path・store内・colon・改行は渡しません。subscriptionはstoreへ生成されるため秘密を含めません。

各instanceは`ytdl-sub-<name>.service`として`*-*-* 00/3:15:00`のtimerで実行し、working directoryは`<dataDir>/.ytdl-sub-working-directory/<instance>`（`mkForce`）です。`configuration.file_name_max_bytes`は235にします。ytdl-subは切り詰めたファイル名に`-ytdl-sub-incomplete`（20バイト）を付けた一時ファイルを経由するため、既定の255では日本語などの長いタイトルがENAMETOOLONGで失敗します。`dataDir`と`cookieFile`を`readWritePaths`・`RequiresMountsFor`へ追加します。その他のinstance設定（`config`・`schedule`等）は標準`services.ytdl-sub.instances.<name>`で調整します。

## 設定例

subscription内のpathはcontainer pathではなくhostの実pathを使います（`tv_show_directory`は`dataDir`配下、`cookiefile`は`cookieFile`）。

```nix
{
  modules.ytdl-sub = {
    enable = true;
    dataDir = "/srv/media";
    cookieFile = "/run/secrets/ytdl-cookies.txt";
    user = "media";
    group = "users";
    subscriptions = {
      youtube = {
        __preset__ = {
          overrides = {
            tv_show_directory = "/srv/media/YouTube";
            episode_file_path = "{episode_file_name_sanitized}";
          };
          ytdl_options.cookiefile = "/run/secrets/ytdl-cookies.txt";
        };
        "Jellyfin TV Show by Date"."Example" = "https://youtube.com/playlist?list=...";
      };
      twitch = {
        __preset__.overrides = {
          tv_show_directory = "/srv/media/Twitch";
          episode_file_path = "{episode_file_name_sanitized}";
        };
        "Jellyfin TV Show by Date".example = "https://www.twitch.tv/example/videos?filter=archives";
      };
    };
  };
}
```

## 設定の注意

- tmpfilesで`dataDir`と`.ytdl-sub-working-directory`を`user`/`group`の0755で作成します。`YouTube/`・`Twitch/`等の出力先はsubscriptionの指定に従います。media・download archive・履歴は削除しません。
- 旧Docker版の`config/`（`subscriptionFiles`・cron・共有config.yaml）・`uid`/`gid`は廃止しました。既存mediaのownershipを`user`/`group`へ揃えてください。
- cookieはservice userが更新します。SOPS再適用は暗号化元へ戻す場合があるため、必要な最新cookieを安全に退避します。
- instanceごとのunitは独立して実行され、instance間の順序・排他は保証しません。
- ytdl-sub・yt-dlpの更新は利用側nixpkgsの更新に従います。
- Jellyfin側`mediaDir`との対応を確認してください。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ytdl-sub/default.nix)
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ytdl-sub/nixos.nix)
