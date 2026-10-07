# desktop-theme

GTK/icon・Qt・Xcursor/Hyprcursor・入力環境の共通設定です。Scope: HM。依存: Fcitx5。Qt/qt6ctは標準HM設定で接続します。

## Packageと設定項目
package/versionはホストのpkgsに従います。独自optionは `modules.desktop-theme.enable`（bool、既定false）のみ。
標準 `home.pointerCursor.package` は各HMユーザーで必須。name=Custom-Cursors、size=48、GTK=Adwaita-dark、icon=Papirus-Dark、colorScheme=darkはmkDefaultで上書き可能です。

## 設定例
```nix
{ pkgs, attopkgs, ... }:
{
  modules.desktop-theme.enable = true;
  home-manager.users.attodao.home.pointerCursor.package =
    attopkgs.custom-cursors {
      cursor = pkgs.fetchurl {
        url = "https://example.invalid/cursors.zip"; # consumerの素材へ置換
        hash = "sha256-..."; # 実際の固定hashへ置換
      };
    };
}
```

## 注意
archiveの取得URL/hashはconsumerが所有します。変換は既存custom-cursors packageを再利用し、greeterとは独立して全HMユーザーへ指定します。
標準pointerCursorのname/sizeに環境変数が追従します。独自theme/name/size APIは設けません。
X login用.xprofileは宣言的設定となり、手編集は保持されません。認証・履歴・可変データは管理しません。

## 実装
[modules/desktop-theme](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/desktop-theme)。
このページは未公開の追加作業ツリーを記述します。評価成功と実機適用は別です。
