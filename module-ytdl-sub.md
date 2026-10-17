# ytdl-sub

固定の保存レイアウトとcron動作を持つDocker版ytdl-subです。scope: NixOS。依存: [Docker](module-docker)。[Jellyfin](module-jellyfin)の公開local配置からも自動有効化されます（Jellyfin単独利用では有効化しません）。

## Packageとバージョン

| 対象 | バージョン |
| --- | --- |
| `ghcr.io/jmbannon/ytdl-sub:2026.08.26.post1@sha256:f96bcf1d2896da0177f9c7964407c27830571d1eb96a5886abd605140c69e278` | version tag＋digest固定。`pull = "always"` |
| yt-dlp | image同梱版。起動時更新は既定で無効（`UPDATE_YT_DLP_ON_START = ""`） |

## 設定項目

| `modules.ytdl-sub` のoption | 型・既定値 | 内容 |
| --- | --- | --- |
| `enable` | bool、false | OCI serviceと設定の読み取り専用bind |
| `dataDir` | null / runtime絶対path文字列、null | 有効時必須、mutable root |
| `cookieFile` | null / runtime絶対path文字列、null | 有効時必須、runtime cookie |
| `startConditionFile` | null / runtime絶対path文字列、null | 指定時はcontainerのConditionPathExists。未作成configurationの起動をskip |
| `subscriptionFiles.youtube` / `.twitch` | null / Nix path、null | 有効時両方必須、consumerの非秘密subscription YAML。そのpathを読み取り専用でbind（store外pathはcopyしない） |
| `uid` / `gid` | null / 非負整数、null | 有効時必須、所有者とcontainer PUID/PGID |

cron scriptは常に共有`modules/ytdl-sub/cron`（実行可能なstore file）をbindします。独自のscript入力optionはありません。runtime pathには引用符付きの絶対文字列を使い、Nix path・store内・colon・改行は渡しません。

標準`virtualisation.oci-containers.containers.ytdl-sub`の`image` / `pull` / `autoRemoveOnStop`と`environment`の各値は`mkDefault`なので通常代入で上書きできます。共有既定は`autoRemoveOnStop = false`、`TZ=Asia/Tokyo`、`CRON_SCHEDULE="15 */3 * * *"`、`CRON_RUN_ON_START="false"`、`CRON_SCRIPT="/config/cron"`、`UPDATE_YT_DLP_ON_START=""`。`extraOptions` / `volumes`も標準OCI設定で調整しますが、この2listは共有側が通常優先度で設定するため、置換ではなくmergeされます。Docker enable、Docker backend検査、data/cookieの`RequiresMountsFor`、bind元（cookie・subscription）の`AssertPathExists`は必須のままです。

## 設定例

cookieはNix pathではなくruntime文字列です。

```nix
{
  modules.ytdl-sub = {
    enable = true;
    dataDir = "/srv/media";
    cookieFile = "/run/secrets/ytdl-cookies.txt";
    subscriptionFiles = {
      youtube = ./subscriptions/youtube.yaml;
      twitch = ./subscriptions/twitch.yaml;
    };
    uid = 1000;
    gid = 1000;
  };
}
```

## 設定の注意

- 保存レイアウトは `config/`、`YouTube/`、`Twitch/`、`.ytdl-sub-working-directory/`。`/config/config.yaml`・`subscriptions-youtube.yaml`・`subscriptions-twitch.yaml`・`cron`はstore等の元fileを読み取り専用でbindし、copyしません（Dockerは`config/`にmount先の空fileを作ります）。旧生成file `config-twitch.yaml`・`subscriptions.yaml`だけをtmpfilesの`r`で削除し、media・download archive・履歴・working directoryは削除しません。
- bindした設定fileはroot所有の読み取り専用です。image initが`/config`を再帰chownする場合はそのfileでwarningが出ることがあります（実機未確認）。
- 設定変更はcontainerのvolume引数の変化としてOCI unitを再起動します。`startConditionFile`に`config/`内のbind先fileを使うと、新規環境ではそのfileが無く起動しません。保存先mountの目印など別のfileを指定してください。
- cookieは**書込可能なruntime bind mount**で、containerが更新・UID/GID変更し得ます。SOPS再適用は暗号化元へ戻す場合があるため、必要な最新cookieを安全に退避します。
- cookieをatomic交換するとcontainerが旧inodeを参照し続ける場合があり、container再起動が必要です。
- 既定cronは3時間ごとの15分、startup実行なし。YouTube→Twitchの順次実行で、終了statusは最終commandのものです。重複実行もあり得ます。排他実行・fail-fastを保証しません。
- Docker OCI backendが必須です。imageとyt-dlpの更新はtag・digestをまとめて見直します。
- UID/GID・既存mediaのownership・Jellyfin側mediaDirとの対応を確認してください。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ytdl-sub/default.nix)
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ytdl-sub/nixos.nix)
- [config.yaml](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ytdl-sub/config.yaml)
- [cron](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ytdl-sub/cron)
