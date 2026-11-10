# open-deck-desktop

Open-Deck Desktopの固定AppImageを`appimageTools`で包装したpackageとしてHome Manager（HM）の全ユーザーへ導入します。scopeはHMと、任意のNixOS AppImage binfmtです。独自の依存moduleはありません。

## Packageとバージョン

| Package | バージョン・供給元 |
| --- | --- |
| `attopkgs.open-deck-desktop` | versionは[package.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/op/open-deck-desktop/package.nix)を参照。x86_64 AppImageを固定URL・SHA-256で取得 |

AppImageのhashは`sha256-khOQQ9HJYxveg6LO+AwLKUwkghSj3jelNtLNZUoH+iY=`。対応platformは`x86_64-linux`のみです。OCI imageは使いません。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.open-deck-desktop.binfmt` | boolean | `false` | Whether to enable `programs.appimage` with binfmt so other AppImages run directly (Open-Deck itself is wrapped with appimageTools and does not need it). |
| `modules.open-deck-desktop.enable` | boolean | `false` | Whether to enable shared Open-Deck Desktop configuration. |

<!-- attos-options:end -->

関連する標準optionはHMの`home.packages`と、binfmt指定時のNixOS `programs.appimage.enable`・`programs.appimage.binfmt`です。`binfmt = true`の場合だけ`programs.appimage.enable = true`と`binfmt = mkDefault true`を設定します。Open-Deck自体の起動にはAppImage supportもbinfmtも不要です。専用の更新・自動起動optionはありません。

## 設定例

```nix
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice.home.stateVersion = "25.11";
  modules.open-deck-desktop = {
    enable = true;
    binfmt = true; # 他のAppImageをsystem-wideに直接実行したい場合のみ
  };
}
```

アプリケーションメニューまたは`open-deck-desktop`で起動します。

## 設定の注意

- CLI wrapperもdesktop entryも`--no-sandbox`で起動します。Electron sandboxは無効で、setuid helperも導入しません。
- HMユーザーが空ならユーザー向けpackageは入りません。standalone HMでは `homeManager.open-deck-desktop` で同じ設定を使えます（`binfmt` はNixOS側だけ）。
- 実行時ダウンロードによる自己更新ではなくNix packageで管理します。新しいreleaseは週次の`update/packages`が`nix-update`で取り込みます。
- `binfmt = true`の場合、`programs.appimage.enable = false`を通常代入すると競合します。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/open-deck-desktop/default.nix): enable、任意のAppImage binfmt、HM接続。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/open-deck-desktop/home.nix): package導入。
- [package](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/op/open-deck-desktop/package.nix): AppImage包装・upstream icon/desktop entry。
