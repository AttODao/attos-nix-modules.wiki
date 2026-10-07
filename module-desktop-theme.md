# desktop-theme

全Home Manager（HM）ユーザーへGTK/Qt・カーソル・セッション環境を設定します。**Scope:** HM。自動依存は[Fcitx5](module-fcitx5)。現在の追加作業ツリーを記述します。導入は[Home](Home)。

## Packageとバージョン

| package / source | バージョン |
| --- | --- |
| gnome-themes-extra、papirus-icon-theme、qt6Packages.qt6ct、xrdb、xsetroot | ホストのnixpkgs依存 |
| `attopkgs.custom-cursors { cursor = <archive>; }` | wrapper 1.0。consumerが固定したarchiveからXcursor/Hyprcursorを生成 |

archiveは展開後のrootに `cursors/` が必要です。URL/hash・素材のlicenseはconsumerが管理し、共有repoは取得元を固定しません。

## 設定項目

| 独自option | 型 | 既定値・条件 |
| --- | --- | --- |
| `modules.desktop-theme.enable` | bool | `false`。有効時は**各HMユーザー**の標準 `home.pointerCursor.package` が必須 |

標準HM設定（`home-manager.users.<user>` 以下）:

- `home.pointerCursor`: enable、GTK/X11/Hyprcursor連携はtrue。nameは既定 `Custom-Cursors`、sizeは48。
- `gtk`: enableはtrue、themeは `Adwaita-dark` / `pkgs.gnome-themes-extra`、iconThemeは `Papirus-Dark` / `pkgs.papirus-icon-theme`、colorSchemeは `dark`。
- `qt`: enableはtrue、platformThemeは `qt6ct` / `pkgs.qt6Packages.qt6ct`。
- name/size/theme/packageの既定値は通常代入で変更可能。独自の重複optionはありません。

## 設定例

[Home](Home)の共有入口をimport済み。consumerで取得・hash固定したarchiveを `nixosSystem.specialArgs.cursorArchive` に渡します（NixOS module引数）。下記は取得済みarchiveを受け取る設定で、未確認のURL/hashは指定していません。

```nix
{ attopkgs, cursorArchive, ... }:
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  modules.desktop-theme.enable = true;
  home-manager.users.alice = {
    home.stateVersion = "25.11"; # 既存値を保持
    home.pointerCursor.package =
      attopkgs.custom-cursors { cursor = cursorArchive; };
  };
}
```

consumerの `pkgs.fetchurl { url = <実際の固定URL>; hash = <検証済みhash>; }` 等でarchiveを取得します。複数HMユーザーでは全員にpackageを指定してください。別のcursor packageを使う場合は標準nameもそのpackageに合わせます。

## 設定の注意

- GTK/Qtやカーソルのpackage/versionはconsumerのnixpkgsに依存します。物理hardware・Wayland/X11セッション・ユーザー/access・stateVersionはconsumer所有です。
- cursor環境はsystemd user sessionと `environment.d/10-cursor.conf`、X login用 `~/.xprofile` に反映します。X用にはxrdb mergeとxsetrootを実行し、別HM X sessionは有効化しません。
- Fcitx用変数に加え、systemd user sessionへ `QT_QPA_PLATFORM=wayland;xcb` 等を設定します。変更後は既存セッションを再起動し、GUIで確認してください。
- 既存.xprofile等の管理済みファイルと競合し得ます。バックアップ後に差分を確認してください。package選択以外の調整も標準HM optionを使います。

## 実装・検証

- [module](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/desktop-theme/default.nix)、[HM設定](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/desktop-theme/home.nix)、[custom-cursors](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/custom-cursors.nix)。
- [Nix評価](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/desktop-theme.nix): 必須package・全ユーザー・標準上書き・環境設定。実archive buildやGUI表示の保証ではありません。
