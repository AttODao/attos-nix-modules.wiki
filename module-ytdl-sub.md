# ytdl-sub

upstreamの`services.ytdl-sub.instances`を使うnative版ytdl-subです。scope: NixOS。Docker不要。[Jellyfin](module-jellyfin)の公開local配置からも自動有効化されます（Jellyfin単独利用では有効化しません）。

## Packageとバージョン

| 対象 | バージョン |
| --- | --- |
| ytdl-sub（同梱yt-dlp） | 利用ホストのnixpkgsの`ytdl-sub`（`services.ytdl-sub.package`）。利用側のlockに従う |

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.ytdl-sub.cookieFile` | null or string | `null` | Consumer-owned runtime cookie file, writable by the service user because yt-dlp updates it; never read into the Nix store. |
| `modules.ytdl-sub.dataDir` | null or string | `null` | Consumer-owned mutable root containing YouTube, Twitch and the working directory. |
| `modules.ytdl-sub.enable` | boolean | `false` | Whether to enable the shared ytdl-sub downloads. |
| `modules.ytdl-sub.group` | non-empty string | `"ytdl-sub"` | Group owning dataDir. |
| `modules.ytdl-sub.startConditionFile` | null or string | `null` | Optional runtime file that must exist before downloads start; null disables the condition. |
| `modules.ytdl-sub.subscriptions` | attribute set of attribute set of anything | `{ }` | ytdl-sub subscription documents by instance name (for example youtube, twitch); each instance becomes ytdl-sub-&lt;name&gt;.service, run every three hours at minute 15. At least one is required. Use real host paths below dataDir, and cookieFile for cookies; the documents enter the Nix store, so keep secrets out. |
| `modules.ytdl-sub.user` | non-empty string | `"ytdl-sub"` | Account running the downloads and owning dataDir; it must be able to write cookieFile. A custom account is created by the consumer. |

<!-- attos-options:end -->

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
