# greeter

Noctalia GreeterをNixOSのログイン画面として設定し、HyprlandのUWSM管理セッションへ接続します。

**Scope:** NixOS。自動依存は[Hyprland](module-hyprland)とその依存一式。Hyprland単独ではgreeterは有効になりません。

## Packageとバージョン

- `attopkgs.custom-cursors { cursor = ...; }`は共有側のcustom derivation。`pname = "custom-cursors"`、`version = "1.0"`。これは包装のversionであり、入力カーソルのupstream versionではありません。
- 入力archiveのURL・hash・versionはconsumerが固定します。変換toolは`pkgs.hyprcursor`、`pkgs.unzip`、`pkgs.xcur2png`です。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.greeter.cursor` | null or package | `config.modules.desktop-theme.cursor` | Cursor archive supplied by the consumer, for example with pkgs.fetchurl; required when the greeter is enabled. Defaults to the desktop-theme cursor. |
| `modules.greeter.defaultUser` | null or non-empty string | `null` | Account preselected in the greeter; null leaves the user field empty. |
| `modules.greeter.enable` | boolean | `false` | Whether to enable shared Noctalia greeter configuration. |
| `modules.greeter.output` | null or string | `null` | Greeter output name; null leaves output selection to Noctalia. |

<!-- attos-options:end -->

関連する標準NixOS option:

- `services.displayManager.noctalia-greeter.enable = true`、`package`、`settings`。
- `defaultUser`指定時だけ`settings.user.default`を追加。`settings.session.default = "Hyprland (uwsm-managed)"`。Hyprlandの共有既定packageは通常の`Hyprland` sessionを除外し、UWSM管理sessionのみを提供します。
- [Strata](module-strata)を別途有効にすると`Strata (API only)`も選べます。指定accountでログインし、API専用VT sessionを起動します。greeterの既定sessionは変えません。
- `settings.cursor.theme = config.modules.desktop-theme.cursorName`（既定`Custom-Cursors`）、`size = config.modules.desktop-theme.cursorSize`（既定48）、`path = "<生成package>/share/icons"`。
- `output`指定時のみ`settings.output.name`を追加。user/session/cursorの各値とoutput.nameは`mkDefault`で、標準NixOS optionへの通常代入で変更できます。
- 標準Noctalia Greeter moduleがgreetdを構成します。

## 設定例

```nix
{ pkgs, ... }:
{
  users.users.attodao.isNormalUser = true;
  modules.home-manager.users = [ "attodao" ];
  home-manager.users.attodao.home.stateVersion = "25.11"; # 既存値を保持
  modules.greeter = {
    enable = true;
    output = "DP-1"; # 実機の出力名。自動選択なら省略
    # modules.desktop-theme.cursorを指定済みなら省略可
    cursor = pkgs.fetchurl {
      name = "custom-cursors.zip";
      url = "https://example.invalid/cursor.zip"; # consumerの取得元
      hash = "sha256-..."; # 実際の固定hash
    };
  };
}
```

ユーザーを事前選択する場合は`modules.greeter.defaultUser = "alice";`をNixOS設定へ追加し、対応ユーザーはconsumerが作成します。`attopkgs`の手動供給やHMの別importは不要です。

## 設定の注意

- cursorはURL文字列や完成済みthemeではなく、ルートに`cursors/`があるXcursor archiveを想定します。XcursorからHyprcursorを生成し、名前を`Custom-Cursors`へ揃えます。
- greeterのcursor packageはユーザーセッションへ自動配布しません。`modules.desktop-theme.cursor`を指定していれば、greeterとユーザーセッションは同じarchive・theme名・sizeを使います（desktop-themeのoption定義はimportしますが、有効化はしません）。
- `modules.hyprland.enable = false;`という通常代入は自動依存と競合します。
- [login-pin](module-login-pin)を使う場合も対象は固定の`attodao`、greetd/TTYのみです。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/greeter/default.nix): 公開option、Hyprland依存、desktop-theme option参照。
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/greeter/nixos.nix): greeter設定・cursor生成。
- [packages/by-name/cu/custom-cursors/package.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/cu/custom-cursors/package.nix): archive展開とHyprcursor変換。
