# forgejo-actions-runner

標準Gitea Actions runner moduleをForgejo Runnerで利用し、既存登録stateを指定directoryからbindします。scope: NixOS。依存: [Docker](module-docker)。外部Forgejoも利用できます。

**公開状態:** 作業ツリーの新規module（本体未コミット）。[共通設定と対象範囲](Home)を参照してください。

## Packageとバージョン

| package / image | バージョン |
| --- | --- |
| `pkgs.forgejo-runner` | 利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない） |
| job既定image `node:24.21.0-bookworm` | Node.js 24.21.0、digest `sha256:64af3819f9275802414d7cdc38c27e9d82bd564dec4d4da87d008255d36c63b4` 固定 |

```sh
nix eval --no-write-lock-file --raw '/path/to/dotfiles#nixosConfigurations.HOST.config.services.gitea-actions-runner.package.version'
```

## 設定項目

| `modules.forgejo-actions-runner` のoption | 型・既定値 | 内容 |
| --- | --- | --- |
| `enable` | bool、false | runner |
| `dataDir` | null / runtime絶対path文字列、null | 有効時必須。専用の登録state directory |
| `tokenFile` | null / runtime絶対path文字列、null | 有効時必須。`TOKEN=...` を含むnative登録env |
| `url` | null / 非空文字列、null | 有効時必須、scheme込みForgejo URL |
| `name` | null / 非空文字列、null | 有効時必須、runner名 |

標準 `services.gitea-actions-runner.package` と `instances.forgejo` のname/url/tokenFile/labelsはmkDefault。既定labelは `ubuntu-latest` / `docker`、両方が上記Node imageを使います。

## 設定例

[共通設定](Home)のimport後、NixOS側へ追加します。

```nix
{
  modules.forgejo-actions-runner = {
    enable = true;
    dataDir = "/srv/forgejo-runner";
    tokenFile = "/run/secrets/forgejo-runner.env";
    url = "https://git.example.org";
    name = "builder-01";
  };
}
```

## 設定の注意

- `tokenFile` は裸のtokenではなく、標準moduleが読む `TOKEN=...` 形式です。secretの配置・rotation・起動順はconsumerで設定してください。
- 既存 `.runner` / `.labels` / `.token-hash` をまとめて専用dataDirへ移行してください。別runnerのstateを混ぜません。
- static system user `gitea-runner` を使い、dataDirを `/var/lib/gitea-runner/forgejo` へbindします。親directoryのアクセスと既存file ownershipを確認します。
- registration envがなければunitの `ConditionPathExists` で起動をskipします。
- Docker socketを利用するjobはhost root相当の権限を持ちます。不特定のPR等、信頼できないjobをそのまま実行しないでください。

## 実装

本体未公開のため、実装リンクは本体push後に有効になります。

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/forgejo-actions-runner/default.nix)
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/forgejo-actions-runner/nixos.nix)
