# open-deck-desktop

Open-Deck Desktopの固定AppImageをHome Manager（HM）の全ユーザーへ導入します。scopeはHMとNixOSのAppImageサポートです。独自の依存moduleはなく、`programs.appimage.enable`を自動有効化します。

## Packageとバージョン

| Package | バージョン・供給元 |
| --- | --- |
| `attopkgs.open-deck-desktop` | **1.0.6**。`Open-Deck-1.0.6-linux-x86_64.AppImage`を固定URL・SHA-256で取得 |

AppImageのhashは`sha256-khOQQ9HJYxveg6LO+AwLKUwkghSj3jelNtLNZUoH+iY=`。対応platformは`x86_64-linux`のみです。OCI imageは使いません。

## 設定項目

| 独自option | 型 | 既定値 | 必須条件 |
| --- | --- | --- | --- |
| `modules.open-deck-desktop.enable` | boolean | `false` | 使用時に`true` |
| `modules.open-deck-desktop.binfmt` | boolean | `false` | Open-Deck有効時だけ適用 |

関連する標準optionはNixOSの`programs.appimage.enable`・`programs.appimage.binfmt`、HMの`home.packages`です。公開binfmt入力を標準 `programs.appimage.binfmt` へ `mkDefault` で転送します。enableだけではbinfmtは有効になりません。専用の更新・自動起動optionはありません。

## 設定例

```nix
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice.home.stateVersion = "25.11";
  modules.open-deck-desktop = {
    enable = true;
    binfmt = true; # system-wide AppImage直接実行が必要な場合のみ
  };
}
```

AppImage supportは依存として設定されるため二重指定不要です。アプリケーションメニューまたは`open-deck-desktop`で起動します。

## 設定の注意

- CLI wrapperもdesktop entryも`--no-sandbox`で起動します。Electron sandboxは無効で、setuid helperも導入しません。
- HMユーザーが空ならユーザー向けpackageは入りません。standalone HM用exportはありません。
- 実行時ダウンロードによる自己更新ではなくNix packageで管理します。
- `programs.appimage.enable = false`を通常代入すると依存設定と競合します。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/open-deck-desktop/default.nix): enable、AppImage support、HM接続。
- [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/open-deck-desktop/home.nix): AppImage前提のassertionとpackage導入。
- [package](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/op/open-deck-desktop/package.nix): AppImage包装・upstream icon/desktop entry。
