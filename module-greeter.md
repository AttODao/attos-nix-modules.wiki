# greeter

Noctalia GreeterをNixOSのログイン画面として設定し、HyprlandのUWSM管理セッションへ接続します。現在の作業ツリーを記述しています（moduleはgit HEADにも存在）。

**Scope:** NixOS。自動依存は[Hyprland](module-hyprland)とその依存一式。Hyprland単独ではgreeterは有効になりません。HMユーザーとflakeの準備は[共通設定](Home)を参照してください。

## Packageとバージョン

- 標準NixOSの`services.displayManager.noctalia-greeter.package`（`pkgs.noctalia-greeter`）、greetdおよびHyprland関連packageは利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）。
- `attopkgs.custom-cursors { cursor = ...; }`は共有側のcustom derivation。`pname = "custom-cursors"`、`version = "1.0"`。これは包装のversionであり、入力カーソルのupstream versionではありません。
- 入力archiveのURL・hash・versionはconsumerが固定します。変換toolは`pkgs.hyprcursor`、`pkgs.unzip`、`pkgs.xcur2png`で、ホスト依存です。

利用ホストのflakeで`HOST`を置換します。

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.config.services.displayManager.noctalia-greeter.package.version'
```

## 設定項目

| 独自option | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `modules.greeter.enable` | bool | `false` |
| `modules.greeter.cursor` | package | 既定値なし。greeter有効時、cursor pathの評価・buildに必須。`pkgs.fetchurl`などで取得したarchiveを渡す |
| `modules.greeter.output` | null または string | `null`。nullなら出力選択をNoctaliaに任せる |

関連する標準NixOS option:

- `services.displayManager.noctalia-greeter.enable = true`、`package`、`settings`。
- `settings.user.default = "attodao"`、`settings.session.default = "Hyprland (uwsm-managed)"`。
- `settings.cursor.theme = "Custom-Cursors"`、`size = 48`、`path = "<生成package>/share/icons"`。
- `output`指定時のみ`settings.output.name`を追加。
- 標準Noctalia Greeter moduleがgreetdを構成します。ログイン画面の競合やPAM policyはホストで確認してください。

## 設定例

[共通設定](Home)の共有moduleをimportしたNixOS設定です。`url`・`hash`は実際のarchiveの値に必ず置き換えてください（この例のままではbuildできません）。

```nix
{ pkgs, ... }:
{
  users.users.attodao.isNormalUser = true;
  modules.home-manager.users = [ "attodao" ];
  home-manager.users.attodao.home.stateVersion = "25.11"; # 既存値を保持
  modules.greeter = {
    enable = true;
    output = "DP-1"; # 実機の出力名。自動選択なら省略
    cursor = pkgs.fetchurl {
      name = "custom-cursors.zip";
      url = "https://example.invalid/cursor.zip"; # consumerの取得元
      hash = "sha256-..."; # 実際の固定hash
    };
  };
}
```

既定ユーザーを変える場合は`services.displayManager.noctalia-greeter.settings.user.default = lib.mkForce "alice";`などをNixOS設定へ追加し、対応ユーザーを作成します。`attopkgs`の手動供給やHMの別importは不要です。

## 設定の注意

- cursorはURL文字列や完成済みthemeではなく、ルートに`cursors/`があるXcursor archiveを想定します。XcursorからHyprcursorを生成し、名前を`Custom-Cursors`へ揃えます。
- greeterのcursor packageはユーザーセッションへ自動配布しません。Hyprland側で同じthemeを使う場合はユーザー側にも導入してください。
- ユーザー、パスワード、権限、秘密は作成しません。ログイン先・出力名が実機に存在することを確認してください。
- `modules.hyprland.enable = false;`という通常代入は自動依存と競合します。他のdisplay managerとの併用は避け、実機ログイン・ロック・PAMを検証してください。
- [login-pin](module-login-pin)を使う場合も対象は固定の`attodao`、greetd/TTYのみです。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/greeter/default.nix): 公開optionとHyprland依存。
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/greeter/nixos.nix): greeter設定・cursor生成。
- [packages/custom-cursors.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/custom-cursors.nix): archive展開とHyprcursor変換。
- [docs/hyprland.md](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/docs/hyprland.md)、[tests/hyprland.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/hyprland.nix): 必須cursor、出力省略、packageとsession設定を評価。評価はbuild・実機動作の保証ではありません。
