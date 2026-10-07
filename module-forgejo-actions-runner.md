# forgejo-actions-runner

標準Gitea Actions runner moduleをForgejo Runnerで利用し、既存登録stateを指定directoryからbindします。scope: NixOS。依存: [Docker](module-docker)。外部Forgejoも利用できます。

[共通設定と対象範囲](Home)を参照してください。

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
| `dynamicUser` | bool、false | trueはnative DynamicUser/StateDirectoryを維持。dataDirは`/var/lib/gitea-runner/forgejo`に限定し、static user・tmpfiles・bindを作らない |
| `requiresMountsFor` | runtime絶対path文字列のlist、[] | 登録・起動前に待つ追加mount |

標準 `services.gitea-actions-runner.package` と `instances.forgejo` の`name` / `url` / `tokenFile` / `labels`は`mkDefault`。`name`は`networking.hostName`、`url`は有効なForgejo registryがちょうど1件なら`https://<FQDN>`を導出します（local配備でなくても可）。0件・複数件なら標準`services.gitea-actions-runner.instances.forgejo.url`を明示してください。標準`name` / `url`は通常代入で上書きでき、外部URLも使えます。既定labelは `ubuntu-latest` / `docker`、両方が上記Node imageを使います。

runtime pathには引用符付きの絶対文字列を使い、Nix path・store内・colon・改行は渡しません。

## 設定例

[共通設定](Home)のimport後、NixOS側へ追加します。

```nix
{
  networking.hostName = "builder-01";
  # 公開登録だけ。Forgejoのlocal secretや保存先は不要。
  modules.public-services."git.example.org".forgejo = {
    enable = true;
    host = "forgehost"; # Forgejo所有OSのnetworking.hostName
    deploy = false;
  };
  modules.forgejo-actions-runner = {
    enable = true;
    dataDir = "/srv/forgejo-runner";
    tokenFile = "/run/secrets/forgejo-runner.env";
  };
}
```

registryを使わず外部Forgejoへ接続する場合や、導出値を変更する場合は標準optionを指定します（`enable`・`dataDir`・`tokenFile`は引き続き必要）。

```nix
services.gitea-actions-runner.instances.forgejo = {
  name = "external-builder";
  url = "https://external-forge.example.org";
};
```

## 設定の注意

- `tokenFile` は裸のtokenではなく、標準moduleが読む `TOKEN=...` 形式です。secretの配置・rotation・起動順はconsumerで設定してください。
- 既存 `.runner` / `.labels` / `.token-hash` とその所有権を保持します。別runnerのstateを混ぜず、dataDirを変える場合は別途移行手順を決めます。共有moduleはデータを移動しません。
- 既定はstatic system user `gitea-runner` とdataDirからnative保存先へのbind。既存native登録を保つ場合は`dynamicUser=true; dataDir="/var/lib/gitea-runner/forgejo";`を選び、推測UIDへのchown・static-user移行をしません。
- local Forgejo登録がある場合は`docker-forgejo.service`へのwants/afterを導出します。外部Forgejoではそのlocal依存を作りません。
- registration envがなければunitの `ConditionPathExists` で起動をskipします。
- Dockerは通常優先度で必須依存として有効になります。Docker groupへの所属・socketアクセスはhost root相当の権限です。不特定のPR等、信頼できないjobをそのまま実行しないでください。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/forgejo-actions-runner/default.nix)
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/forgejo-actions-runner/nixos.nix)
- [server-mail.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/server-mail.nix): registry導出・標準name/url override・state bindの評価テスト。
