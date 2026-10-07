# fcitx5

Wayland向けFcitx5とSKK日本語入力を全Home Manager（HM）ユーザーに設定します。

**Scope:** HM。独自moduleの自動依存なし。[Discord](module-discord)・[Hyprland](module-hyprland)から自動有効化されます。導入基盤は[共通設定](Home)を参照してください。

## Packageとバージョン

Fcitx5本体はHMの`i18n.inputMethod.fcitx5.fcitx5-with-addons`（標準では`pkgs.qt6Packages.fcitx5-with-addons`）をaddons付きで構成します。追加は`pkgs.fcitx5-gtk`、`pkgs.fcitx5-skk`、`pkgs.qt6Packages.fcitx5-configtool`。activationには`pkgs.coreutils`を使います。

すべて利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）。利用ホストのflakeで`HOST`・`USER`を置換して確認できます。

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.config.home-manager.users.USER.i18n.inputMethod.package.version'
```

## 設定項目

| 独自option | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `modules.fcitx5.enable` | bool | `false`。有効時の追加必須値なし |
| `modules.fcitx5.keyboardLayout` | string | `""`。keyboard-us IMのLayout。空文字はgroup layoutを継承 |

標準HM optionは`home-manager.users.<user>`以下です。

- `i18n.inputMethod.enable = true`、`type = "fcitx5"`、`fcitx5.waylandFrontend = true`。
- `fcitx5.waylandFrontend`、global hotkeyとinput-method設定の各葉は`mkDefault`で、標準HM optionへの通常代入で調整できます。必須のenable/type/addonsは通常優先度のままです。
- グループは`Default`、レイアウト`us`、既定IMは`skk`。次に`keyboard-us`を登録。`Hotkey/AltTriggerKeys`の`0`は空文字。
- `xdg.configHome`を保存先の基準に使用。
- `systemd.user.services.fcitx5-daemon.Service.ExitType = "cgroup"`。

## 設定例

[共通設定](Home)に従い共有moduleをimport済みのNixOS設定です。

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

レイアウトを変更する場合は各IM項目の`Layout`も実際のキーボードに合わせて調整してください。`systemctl --user status fcitx5-daemon.service`でdaemonを確認します。

## 設定の注意

- Fcitx5が設定を保存できるよう、HMのstoreへのsymlinkを無効化し、activationの`linkGeneration`後に`config`・`profile`を実ファイルとしてコピーします。directoryは0700、ファイルは0600です。
- GUIでの変更はその場では保存できますが、次回activationで宣言した`config`・`profile`に置換されます。保持したい設定はNixへ移してください。SKK辞書などをこのコピー処理で生成・管理するわけではありません。
- `autostart/org.fcitx.Fcitx5.desktop`を`Hidden=true`で隠し、systemdに起動を一本化しています。別の自動起動を重ねないでください。
- NixOS側の別入力method設定ではなくHM設定です。Wayland frontendやアプリごとの入力挙動は実機確認が必要です。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/fcitx5/default.nix): enableとHM接続。
- [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/fcitx5/home.nix): 入力設定、実ファイル配置、再起動・autostart対策。
- [tests/fcitx5.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/fcitx5.nix): addons、通常代入によるhotkey/入力設定変更、保存先、service、activationを評価。入力・GUI再起動の実機動作は未検証です。
