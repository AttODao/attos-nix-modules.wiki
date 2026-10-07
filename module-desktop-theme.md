# desktop-theme

全Home Manager（HM）ユーザーへGTK/Qt・カーソル・セッション環境を設定します。**Scope:** HM。自動依存は[Fcitx5](module-fcitx5)。導入は[Home](Home)。

## Packageとバージョン

| package / source | バージョン |
| --- | --- |
| gnome-themes-extra、papirus-icon-theme、qt6Packages.qt6ct、xrdb、xsetroot | ホストのnixpkgs依存 |
| `attopkgs.custom-cursors { cursor = <archive>; }` | wrapper 1.0。consumerが固定したarchiveからXcursor/Hyprcursorを生成 |

archiveは展開後のrootに `cursors/` が必要です。URL/hash・素材のlicenseはconsumerが管理し、共有repoは取得元を固定しません。

## 設定項目

| 独自option | 型 | 既定値・条件 |
| --- | --- | --- |
| `modules.desktop-theme.enable` | bool | `false` |
| `modules.desktop-theme.cursor` | null または package | `null`。consumer取得済みarchive package。指定時は全HMユーザー向けにcustom-cursorsを構築。null時は各ユーザーの標準 `home.pointerCursor.package` が必須 |
| `modules.desktop-theme.cursorName` | string | `"Custom-Cursors"`。供給package内のtheme名 |
| `modules.desktop-theme.cursorSize` | positive integer | `48`。GTK/Xresources/Hyprcursor・session環境の共通size |

標準HM設定（`home-manager.users.<user>` 以下）:

- `home.pointerCursor`: enable、GTK/X11/Hyprcursor連携はtrue。nameは既定 `Custom-Cursors`、sizeは48。
- `gtk`: enableはtrue、themeは `Adwaita-dark` / `pkgs.gnome-themes-extra`、iconThemeは `Papirus-Dark` / `pkgs.papirus-icon-theme`、colorSchemeは `dark`。
- `qt`: enableはtrue、platformThemeは `qt6ct` / `pkgs.qt6Packages.qt6ct`。
- name/size/theme/packageの既定値は通常代入で変更可能。共通archive/name/sizeは公開cursor/cursorName/cursorSizeを使います。ユーザー別のpackage/name変更には標準HMを使います。
- native HMのpointerCursor X11連携が `xresources.properties."Xcursor.theme"` / `"Xcursor.size"` も生成します。公開入力を使えばconsumerの直接Xresources上書きは不要です。

## 設定例

[Home](Home)の共有入口をimport済み。consumerで取得・hash固定したarchiveを `nixosSystem.specialArgs.cursorArchive` に渡します（NixOS module引数）。下記は取得済みarchiveを受け取る設定で、未確認のURL/hashは指定していません。

```nix
{ cursorArchive, ... }:
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  modules.desktop-theme = {
    enable = true;
    cursor = cursorArchive; # 取得済みarchive packageを渡す（生成結果ではない）
    cursorName = "Custom-Cursors";
    cursorSize = 48;
  };
  home-manager.users.alice.home.stateVersion = "25.11"; # 既存値を保持
}
```

consumerの `pkgs.fetchurl { url = <実際の固定URL>; hash = <検証済みhash>; }` 等でarchiveを取得します。公開cursor入力は全HMユーザーへ適用されます。共有側が `attopkgs.custom-cursors { cursor = cursorArchive; }` を呼び、汎用名 `Custom-Cursors` を生成します。nullのまま使う場合は全員に標準packageを指定してください。ユーザーごとに別cursor packageを使う場合も標準 `home.pointerCursor.package` を上書きし、nameもそのpackageに合わせます。

## 設定の注意

- GTK/Qtやカーソルのpackage/versionはconsumerのnixpkgsに依存します。物理hardware・Wayland/X11セッション・ユーザー/access・stateVersionはconsumer所有です。
- cursor名/sizeはXresourcesにも、cursor環境はsystemd user sessionと `environment.d/10-cursor.conf`、X login用 `~/.xprofile` に反映します。X用にはxrdb mergeとxsetrootを実行し、別HM X sessionは有効化しません。
- Fcitx用変数に加え、systemd user sessionへ `QT_QPA_PLATFORM=wayland;xcb` 等を設定します。変更後は既存セッションを再起動し、GUIで確認してください。
- 既存.xprofile等の管理済みファイルと競合し得ます。バックアップ後に差分を確認してください。package選択以外の調整も標準HM optionを使います。

## 実装・検証

- [module](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/desktop-theme/default.nix)、[HM設定](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/desktop-theme/home.nix)、[custom-cursors](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/custom-cursors.nix)。
- [Nix評価](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/desktop-theme.nix): 必須package・全ユーザー・標準上書き・環境設定。[consumer入力テスト](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/common-consumer-options.nix)は公開cursor入力・Xresources・無効時も検証。実archive buildやGUI表示の保証ではありません。
