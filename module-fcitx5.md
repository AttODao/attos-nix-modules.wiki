# fcitx5

Wayland向けFcitx5とSKK日本語入力を全Home Manager（HM）ユーザーに設定します。

**Scope:** HM。独自moduleの自動依存なし。[Discord](module-discord)・[desktop-theme](module-desktop-theme)・[Hyprland](module-hyprland)から自動有効化されます。

## Packageとバージョン

Fcitx5本体はHMの`i18n.inputMethod.fcitx5.fcitx5-with-addons`（標準では`pkgs.qt6Packages.fcitx5-with-addons`）をaddons付きで構成します。追加は`pkgs.fcitx5-gtk`、`pkgs.fcitx5-skk`、`pkgs.qt6Packages.fcitx5-configtool`。activationには`pkgs.coreutils`を使います。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.fcitx5.enable` | boolean | `false` | Whether to enable shared Fcitx5 with SKK configuration. |

<!-- attos-options:end -->

標準HM optionは`home-manager.users.<user>`以下です。

- `i18n.inputMethod.enable = true`、`type = "fcitx5"`、`fcitx5.waylandFrontend = true`。
- `fcitx5.waylandFrontend`、global hotkeyとinput-method設定の各葉は`mkDefault`で、標準HM optionへの通常代入で調整できます。必須のenable/type/addonsは通常優先度のままです。
- グループは`Default`、レイアウト`us`、既定IMは`skk`。次に`keyboard-us`を登録（`Layout`は空文字でgroup layoutを継承）。`Hotkey/AltTriggerKeys`の`0`は空文字。
- `xdg.configHome`を保存先の基準に使用。
- `systemd.user.services.fcitx5-daemon.Service.ExitType = "cgroup"`。
- `systemd.user.services.fcitx5-daemon.Unit.Requisite = [ "graphical-session.target" ]`。依存するapp（Discord等）がログアウト後に再起動しても、ディスプレイのないFcitx5を起動しない（起動すると再ログイン後もそのまま残り、SKKが使えなくなる）。
- HMの`i18n/input-method`をそのまま使います。nixpkgsがgtk2をbrokenにした（[NixOS/nixpkgs#410814](https://github.com/NixOS/nixpkgs/issues/410814)）ため、HMは`gtk2-immodule.cache`を作らず、GTK 3の`immodules.cache`だけを入れます。

## 設定例

```nix
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice = {
    home.stateVersion = "25.11"; # 既存値を保持
    i18n.inputMethod.fcitx5.settings.inputMethod."Groups/0"."Default Layout" = "jp";
  };
  modules.fcitx5.enable = true;
}
```

レイアウトを変更する場合は各IM項目の`Layout`も実際のキーボードに合わせて調整してください。

## 設定の注意

- Fcitx5が設定を保存できるよう、HMのstoreへのsymlinkを無効化し、activationの`linkGeneration`後に`config`・`profile`を実ファイルとしてコピーします。directoryは0700、ファイルは0600です。
- コピーはファイルが無いときだけ行うため、GUIでの変更は次回activation後も残ります。宣言した値を受け直すには`~/.config/fcitx5/config`・`profile`を削除してからactivationします。SKK辞書などをこのコピー処理で生成・管理するわけではありません。
- `autostart/org.fcitx.Fcitx5.desktop`を`Hidden=true`で隠し、systemdに起動を一本化しています。別の自動起動を重ねないでください。
- NixOS側の別入力method設定ではなくHM設定です。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/fcitx5/default.nix): enableとHM接続。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/fcitx5/home.nix): 入力設定、実ファイル配置、再起動・autostart対策。
