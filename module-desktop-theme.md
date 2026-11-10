# desktop-theme

全Home Manager（HM）ユーザーへGTK/Qt・カーソル・セッション環境を設定します。**Scope:** HM。自動依存は[Fcitx5](module-fcitx5)。

## Packageとバージョン

| package / source | バージョン |
| --- | --- |
| gnome-themes-extra、papirus-icon-theme、qt6Packages.qt6ct | ホストのnixpkgs依存 |
| `attopkgs.custom-cursors { cursor = <archive>; }` | wrapper 1.0。consumerが固定したarchiveからXcursor/Hyprcursorを生成 |

archiveは展開後のrootに `cursors/` が必要です。URL/hash・素材のlicenseはconsumerが管理し、共有repoは取得元を固定しません。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.desktop-theme.cursor` | null or package | `null` | Consumer-supplied cursor archive, built as Custom-Cursors for all HM users; null requires a per-user home.pointerCursor.package. |
| `modules.desktop-theme.cursorName` | string | `"Custom-Cursors"` | Cursor theme name for GTK, Xresources, Hyprcursor and session environment; must exist in the supplied cursor package. |
| `modules.desktop-theme.cursorSize` | positive integer, meaning &gt;0 | `48` | Cursor size shared by GTK, Xresources, Hyprcursor and session environment. |
| `modules.desktop-theme.enable` | boolean | `false` | Whether to enable shared desktop theme configuration. |

<!-- attos-options:end -->

標準HM設定（`home-manager.users.<user>` 以下）:

- `home.pointerCursor`: enable、GTK/X11/Hyprcursor連携はtrue。nameは既定 `Custom-Cursors`、sizeは48。
- `gtk`: enableはtrue、themeは `Adwaita-dark` / `pkgs.gnome-themes-extra`、iconThemeは `Papirus-Dark` / `pkgs.papirus-icon-theme`、colorSchemeは `dark`。
- `qt`: enableはtrue、platformThemeは `qt6ct` / `pkgs.qt6Packages.qt6ct`。
- name/size/theme/packageの既定値は通常代入で変更可能。共通archive/name/sizeは公開cursor/cursorName/cursorSizeを使います。ユーザー別のpackage/name変更には標準HMを使います。
- native HMのpointerCursor X11連携が `xresources.properties."Xcursor.theme"` / `"Xcursor.size"` も生成します。公開入力を使えばconsumerの直接Xresources上書きは不要です。

## 設定例

consumerで取得・hash固定したarchiveを `nixosSystem.specialArgs.cursorArchive` に渡します（NixOS module引数）。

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

共有側が `attopkgs.custom-cursors { cursor = cursorArchive; }` を呼び、汎用名 `Custom-Cursors` を生成します。nullのまま使う場合は全員に標準packageを指定してください。ユーザーごとに別cursor packageを使う場合も標準 `home.pointerCursor.package` を上書きし、nameもそのpackageに合わせます。

## 設定の注意

- cursor名/sizeはXresourcesにも反映します。cursor環境変数（`XCURSOR_*`・`HYPRCURSOR_*`）は `systemd.user.sessionVariables` だけで設定し、Hyprland・user serviceはそのsession環境を継承します。`environment.d`・`~/.xprofile`は生成せず、別HM X sessionも有効化しません。
- Fcitx用変数に加え、systemd user sessionへ `QT_QPA_PLATFORM=wayland;xcb` 等を設定します。

## 実装

- [module](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/desktop-theme/default.nix)、[HM設定](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/desktop-theme/home.nix)、[custom-cursors](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/cu/custom-cursors/package.nix)。
