# pandora-launcher

Pandora Launcherと、GitHub releaseのMinecraft mod管理CLI `pandoragh`を全Home Manager（HM）ユーザーへ導入します。scopeはHMのみ。自動有効化する依存moduleはありません。

[共通設定](Home)の共有flake import・HMユーザー設定が前提です。現在の作業ツリーに基づきます。

## Packageとバージョン

| Package | バージョン・供給元 |
| --- | --- |
| `attopkgs.pandora-launcher` | `pkgs.pandora-launcher`のlocale wrapper override。versionは利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない） |
| `attopkgs.pandoragh` | repo内Python scriptを包装。独立した固定version属性なし |
| `pkgs.python3` | 利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない） |

launcher自体のversionは利用側flakeで確認します（`HOST`は構成名）。

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.pkgs.pandora-launcher.version'
```

modは実行時にGitHubの`releases/latest`を取得するため**未固定**です。OCI imageはありません。

## 設定項目

| 独自option | 型 | 既定値 | 必須条件 |
| --- | --- | --- | --- |
| `modules.pandora-launcher.enable` | boolean | `false` | 使用時に`true` |

HM標準`home.packages`で2 packageを追加します。launcher wrapperは`LC_ALL`と`LANG`を`en_US.UTF-8`へ固定します。専用のNix mod一覧optionはありません。

`pandoragh`のruntime入力（Nix optionではありません）:

| 環境変数・入力 | 既定値・意味 |
| --- | --- |
| `PANDORA_LAUNCHER_INSTANCES_DIR` | `$XDG_DATA_HOME/PandoraLauncher/instances`（XDG未指定時`~/.local/share`基準） |
| `PANDORA_GITHUB_MODS_CONFIG_DIR` | `$XDG_CONFIG_HOME/pandora-github-mods`（XDG未指定時`~/.config`基準） |
| `GITHUB_TOKEN` / `GH_TOKEN` | 任意。順に参照し、なければインストール済み`gh auth token`を試す |
| instance引数 | instance名または既存instanceディレクトリ。`info_v1.json`または`instance.cfg`が必要 |

## 設定例

共有flakeをimportしたホスト:

```nix
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice.home.stateVersion = "25.11";
  modules.pandora-launcher.enable = true;
}
```

Pandoraでmod loader付きinstanceを作成した後のCLI例（名前・repoは実際の対象に置換）:

```sh
pandoragh my-instance list
pandoragh my-instance add owner/mod-repo
pandoragh my-instance upgrade
pandoragh my-instance remove owner/mod-repo
```

Fabric / Forge / NeoForge / Quiltを認識します。旧instanceの`mmc-pack.json`と、新しい`info_v1.json`の両形式に対応します。

## 設定の注意

- 日本語locale時のwrapperの出力解析失敗を避けるため、launcherだけ英語UTF-8で起動します。ホストでこのlocaleを利用可能にしてください。
- `add` / `upgrade`は最新releaseのJARを取得・置換し、対応すると判定した旧JARを削除します。ゲーム停止・バックアップ・互換性確認は利用側の責務です。
- JAR名のloader・Minecraft version・repo名を順位付けし、最高点が同点なら失敗します。名前による推測であり、互換性の保証や依存mod解決はしません。
- `remove`は追跡設定から削除するだけでJARを削除しません。追跡設定はinstance名ごとの`config.json`へ保存し、Nixで上書きしません。
- Minecraftアカウント・tokenをNix式へ埋め込まないでください。launcherの認証・instanceデータは共有moduleの管理外です。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pandora-launcher/default.nix) / [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pandora-launcher/home.nix): enableとpackage導入。
- [pandoragh.py](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pandora-launcher/pandoragh.py) / [pandoragh_core.py](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pandora-launcher/pandoragh_core.py): CLIと実行時mod管理。
- [launcher package](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/pandora-launcher.nix) / [pandoragh package](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/pandoragh.nix)。
- [評価テスト](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/pandora-launcher.nix): package接続とlocale wrapperを検証。
