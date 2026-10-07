# ytdl-sub

既存レイアウトとcron動作を維持するDocker版ytdl-subです。scope: NixOS。依存: [Docker](module-docker)。[Jellyfin](module-jellyfin)からも自動有効化されます。

[共通設定と対象範囲](Home)を参照してください。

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
| `startConditionFile` | null / runtime絶対path文字列、null | 指定時はcontainerのConditionPathExists。未作成configurationの起動をskip |
| `subscriptionFiles.youtube` / `.twitch` | null / Nix path、null | 有効時両方必須、consumerの非秘密subscription YAML |
| `uid` / `gid` | null / 非負整数、null | 有効時必須、所有者とcontainer PUID/PGID |

cron scriptは常に共有`modules/ytdl-sub/cron`をstageします。独自のscript入力optionはありません。runtime pathには引用符付きの絶対文字列を使い、Nix path・store内・colon・改行は渡しません。

標準`virtualisation.oci-containers.containers.ytdl-sub`の`image` / `pull` / `autoRemoveOnStop`と`environment`の各値は`mkDefault`なので通常代入で上書きできます。共有既定は`autoRemoveOnStop = false`、`TZ=Asia/Tokyo`、`CRON_SCHEDULE="15 */3 * * *"`、`CRON_RUN_ON_START="false"`、`CRON_SCRIPT="/config/cron"`、`UPDATE_YT_DLP_ON_START="stable"`。`extraOptions` / `volumes`も標準OCI設定で調整しますが、現行実装のこの2listは通常優先度で追加されます。Docker enable、Docker backend検査、config-stageへの`requires` / `after`、data/cookieの`RequiresMountsFor`は必須のままです。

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
- consumerのsubscriptionと共有config/cronはNix storeに入るので、秘密の内容を含めません。cookieは**書込可能なruntime bind mount**で、containerが更新・UID/GID変更し得ます。SOPS再適用は暗号化元へ戻す場合があるため、必要な最新cookieを安全に退避します。
- cookieをatomic交換するとcontainerが旧inodeを参照し続ける場合があり、container再起動が必要です。secret producer順序/rotation再起動はconsumerで管理します。
- 既定cronは3時間ごとの15分、startup実行なし。YouTube→Twitchの順次実行で、最終commandの終了statusと重複実行の可能性を維持します。排他実行・fail-fastを保証しません。
- Docker OCI backendが必須です。`:latest` はactivation時に稼働unitだけ再起動し、imageが変わり得ます。version固定が必要なら標準image optionを上書きします。
- UID/GID・既存mediaのownership・Jellyfin側mediaDirとの対応を確認してください。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ytdl-sub/default.nix)
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ytdl-sub/nixos.nix)
- [config.yaml](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ytdl-sub/config.yaml)
- [cron](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ytdl-sub/cron)
- [server-dynamic.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/server-dynamic.nix): 入力・Docker依存・stage順序・標準environment overrideの評価テスト。
- [test-stage-config.py](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ytdl-sub/test-stage-config.py): 設定stage・既存履歴保持・入力不備時の保持を検査するテスト。
