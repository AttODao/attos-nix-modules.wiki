# ytdl-sub

既存レイアウトとcron動作を維持するDocker版ytdl-subです。scope: NixOS。依存: [Docker](module-docker)。[Jellyfin](module-jellyfin)からも自動有効化されます。

**公開状態:** 作業ツリーの新規module（本体未コミット）。[共通設定と対象範囲](Home)を参照してください。

## Packageとバージョン

| 対象 | バージョン |
| --- | --- |
| `ghcr.io/jmbannon/ytdl-sub:latest` | 未固定（floating tag）。`pull = "always"` |
| yt-dlp | container内で起動時 `stable` へ更新する既定。未固定 |
| coreutils（設定stage用） | 利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない） |

```sh
nix eval --no-write-lock-file --raw '/path/to/dotfiles#nixosConfigurations.HOST.config.virtualisation.oci-containers.containers.ytdl-sub.image'
```

評価で分かるのはimage参照です。実際にpullされたdigest/versionは稼働ホストで別に確認します。

## 設定項目

| `modules.ytdl-sub` のoption | 型・既定値 | 内容 |
| --- | --- | --- |
| `enable` | bool、false | OCI serviceと設定stage |
| `dataDir` | null / runtime絶対path文字列、null | 有効時必須、mutable root |
| `cookieFile` | null / runtime絶対path文字列、null | 有効時必須、runtime cookie |
| `subscriptionFiles.youtube` / `.twitch` | null / Nix path、null | 有効時両方必須、consumerの非秘密subscription YAML |
| `uid` / `gid` | null / 非負整数、null | 有効時必須、所有者とcontainer PUID/PGID |
| `cronFile` | null / Nix path、null | 任意cron script。nullなら共有既定 |

標準OCI `containers.ytdl-sub` のimage/environmentで変更可能。共有既定は `TZ=Asia/Tokyo`、`CRON_SCHEDULE="15 */3 * * *"`、`CRON_RUN_ON_START="false"`、`UPDATE_YT_DLP_ON_START="stable"`。

## 設定例

subscription YAMLを実際に用意し、秘密を含めないでください。cookieはNix pathではなくruntime文字列です。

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

- 保存レイアウトは `config/`、`YouTube/`、`Twitch/`、`.ytdl-sub-working-directory/`。設定だけをstageし、media・download archive・履歴・working directoryを削除しません。
- subscription/cronはNix storeに入るので、秘密の内容を含めません。cookieはruntime bind mountです。
- cookieをatomic交換するとcontainerが旧inodeを参照し続ける場合があり、container再起動が必要です。secret producer順序/rotation再起動はconsumerで管理します。
- 既定cronは3時間ごとの15分、startup実行なし。YouTube→Twitchの順次実行で、最終commandの終了statusと重複実行の可能性を維持します。排他実行・fail-fastを保証しません。
- Docker OCI backendが必須です。`:latest` はactivation時に稼働unitだけ再起動し、imageが変わり得ます。version固定が必要なら標準image optionを上書きします。
- UID/GID・既存mediaのownership・Jellyfin側mediaDirとの対応を確認してください。

## 実装

本体未公開のため、実装リンクは本体push後に有効になります。

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ytdl-sub/default.nix)
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ytdl-sub/nixos.nix)
- [config.yaml](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ytdl-sub/config.yaml)
- [cron](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ytdl-sub/cron)
