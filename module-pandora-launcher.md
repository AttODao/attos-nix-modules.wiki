# pandora-launcher

Pandora Launcherを全Home Manager（HM）ユーザーへ導入します。scopeはHMのみ。自動有効化する依存moduleはありません。

## Packageとバージョン

| Package | バージョン・供給元 |
| --- | --- |
| `attopkgs.pandora-launcher` | `pkgs.pandora-launcher`のlocale wrapper override |

OCI imageはありません。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.pandora-launcher.enable` | boolean | `false` | Whether to enable shared Pandora Launcher. |

<!-- attos-options:end -->

HM標準`home.packages`でpackageを追加します。launcher wrapperは`LC_ALL`と`LANG`を`en_US.UTF-8`へ固定します。専用のNix mod一覧optionはありません。

## 設定例

```nix
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice.home.stateVersion = "25.11";
  modules.pandora-launcher.enable = true;
}
```

## 設定の注意

- 日本語locale時のwrapperの出力解析失敗を避けるため、launcherだけ英語UTF-8で起動します。ホストでこのlocaleを利用可能にしてください。
- launcherの認証・instanceデータは共有moduleの管理外です。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pandora-launcher/default.nix) / [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pandora-launcher/home.nix): enableとpackage導入。
- [launcher package](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/pa/pandora-launcher/package.nix)。
