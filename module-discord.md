# discord

Discordクライアントを全Home Manager（HM）ユーザーへ導入し、グラフィカルセッションで最小化起動する機能です。

**Scope:** HM。自動依存は[Fcitx5](module-fcitx5)。共有flake・ユーザー・HMの準備は[共通設定](Home)を参照してください。

## Packageとバージョン

- HMの`programs.discord.package`（標準では`pkgs.discord`）。利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）。
- Fcitx5関連packageもホスト依存。Discordのunfree許可は利用側が設定します。

利用ホストのflakeディレクトリで、`HOST`・`USER`を置換して確認します。

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.config.home-manager.users.USER.programs.discord.package.version'
```

## 設定項目

| 独自option | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `modules.discord.enable` | bool | `false`。有効時の追加必須値なし |
| `modules.discord.commandLineArgs` | string | `""`。指定時、ホストのDiscord packageをこの引数でoverride |
| `modules.discord.service.killMode` | enum | `"control-group"`。他に `"mixed"` / `"process"` / `"none"` |

関連する標準HM option（`home-manager.users.<user>`以下）:

- `programs.discord.enable`、`programs.discord.package`。
- `systemd.user.services.discord`。`Wants = [ "fcitx5-daemon.service" ]`、Fcitx5と`graphical-session.target`の後に起動。
- `Service.ExecStart`は`discord --start-minimized`、再起動は`on-failure`、待ち時間3秒。`WantedBy`は`graphical-session.target`。

## 設定例

[共通設定](Home)の`shared.nixosModules.default`をimport済みのNixOS設定に追加します。

```nix
{ lib, ... }:
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice.home.stateVersion = "25.11"; # 既存値を保持
  nixpkgs.config.allowUnfreePredicate = p: lib.getName p == "discord";
  modules.discord = {
    enable = true;
    commandLineArgs = "--ozone-platform=wayland";
    service.killMode = "mixed";
  };
}
```

Fcitx5のenableを別途指定する必要はありません。起動確認は`systemctl --user status discord.service fcitx5-daemon.service`で行えます。

## 設定の注意

- `modules.fcitx5.enable = false;`という通常代入は依存設定と競合します。
- ユーザー作成、認証、Discordのデータは管理しません。設定は全HMユーザーに適用されます。
- デスクトップ側にもDiscordの自動起動を登録すると二重起動し得ます。グラフィカルセッションとuser systemdの接続はホストで確認してください。
- commandLineArgsは実行commandへの追記でなく、既存nixpkgsのpackage overrideへ渡します。KillMode/packageは標準HMで上書き可能な既定値です。無効時はどちらも設定しません。
- 共有の通常優先度設定を置き換える際は`lib.mkForce`等が必要です。評価テストは実機の日本語入力・起動成功を保証しません。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/discord/default.nix): enable、Fcitx5依存、HM接続。
- [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/discord/home.nix): packageとuser service。
- [tests/discord.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/discord.nix): 依存、unit、package、型、activationの評価を検証。
