# discord

Discordクライアントを全Home Manager（HM）ユーザーへ導入し、グラフィカルセッションで最小化起動する機能です。

**Scope:** HM。自動依存は[Fcitx5](module-fcitx5)。

## Packageとバージョン

- HMの`programs.discord.package`（標準では`pkgs.discord`）。利用ホストのnixpkgsに依存。
- Discordのunfree許可は利用側が設定します。

## 設定項目

| 独自option | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `modules.discord.enable` | bool | `false`。有効時の追加必須値なし |
| `modules.discord.commandLineArgs` | string | `""`。指定時、ホストのDiscord packageをこの引数でoverride |
| `modules.discord.service.killMode` | enum | `"control-group"`。他に `"mixed"` / `"process"` / `"none"` |

関連する標準HM option（`home-manager.users.<user>`以下）:

- `programs.discord.enable`、`programs.discord.package`。
- `systemd.user.services.discord`。`Wants = [ "fcitx5-daemon.service" ]`、Fcitx5と`graphical-session.target`の後に起動。`Requisite`・`PartOf`も`graphical-session.target`で、ログアウト後の再起動ではセッション外に起動しない（Fcitx5も巻き込まない）。
- `Service.ExecStart`は`discord --start-minimized`、再起動は`on-failure`、待ち時間3秒。`WantedBy`は`graphical-session.target`。

## 設定例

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

Fcitx5のenableを別途指定する必要はありません。

## 設定の注意

- `modules.fcitx5.enable = false;`という通常代入は依存設定と競合します。
- ユーザー作成、認証、Discordのデータは管理しません。
- デスクトップ側にもDiscordの自動起動を登録すると二重起動し得ます。
- commandLineArgsは実行commandへの追記でなく、既存nixpkgsのpackage overrideへ渡します。KillMode/packageは標準HMで上書き可能な既定値です。無効時はどちらも設定しません。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/discord/default.nix): enable、Fcitx5依存、HM接続。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/discord/home.nix): packageとuser service。
