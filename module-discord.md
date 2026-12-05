# discord

Discordクライアントを全Home Manager（HM）ユーザーへ導入し、グラフィカルセッションで最小化起動する機能です。

**Scope:** HM。自動依存は[Fcitx5](module-fcitx5)。

## Packageとバージョン

- HMの`programs.discord.package`（`lib.mkDefault`）。利用ホストのnixpkgsの`pkgs.discord`に依存。
- Discord 1.0.171以降のhostは、`resources/build_info.json`に`disableUpdater`と`localModulesRoot`がないと同梱moduleを読まず、`Cannot find module 'discord_desktop_core'`で起動直後に終了します。nixpkgsの該当修正（nixpkgs#596428）が入っていない`pkgs.discord`では、この機能がunwrapped packageの`postInstall`へ同じ2 keyを足したpackageを既定にします。修正済みのnixpkgsでは`pkgs.discord`をそのまま使います（`postInstall`に`localModulesRoot`があるかで判定）。
- `programs.discord.package`を利用側で`pkgs.discord.override { ... }`に置き換えると、この補正は外れます。
- Discordのunfree許可は利用側が設定します。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.discord.enable` | boolean | `false` | Whether to enable shared Discord configuration. |

<!-- attos-options:end -->

関連する標準HM option（`home-manager.users.<user>`以下）:

- `programs.discord.enable`、`programs.discord.package`（起動引数を足すなら`pkgs.discord.override { commandLineArgs = "..."; }`）、`programs.discord.settings`。
- `systemd.user.services.discord`。`Wants = [ "fcitx5-daemon.service" ]`、Fcitx5と`graphical-session.target`の後に起動。`Requisite`・`PartOf`も`graphical-session.target`で、ログアウト後の再起動ではセッション外に起動しない（Fcitx5も巻き込まない）。
- `Service.ExecStart`は`discord --start-minimized`、再起動は`on-failure`、待ち時間3秒。`WantedBy`は`graphical-session.target`。`KillMode`はsystemdの既定（`control-group`）で、変えるなら`systemd.user.services.discord.Service.KillMode`を書きます。
- `~/.config/discord/settings.json`はリンクせず、activationで`programs.discord.settings`のkeyだけをDiscordが書き換える既存のJSONへmergeします（Discordが自分のkeyを足すため、リンクにするとbackupの衝突でactivationが止まる）。

## 設定例

```nix
{ lib, ... }:
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice.home.stateVersion = "25.11"; # 既存値を保持
  nixpkgs.config.allowUnfreePredicate = p: lib.getName p == "discord";
  modules.discord.enable = true;
  home-manager.users.alice = { pkgs, ... }: {
    programs.discord.package = pkgs.discord.override {
      commandLineArgs = "--ozone-platform=wayland";
    };
    systemd.user.services.discord.Service.KillMode = "mixed";
  };
}
```

Fcitx5のenableを別途指定する必要はありません。

## 設定の注意

- `modules.fcitx5.enable = false;`という通常代入は依存設定と競合します。
- ユーザー作成、認証、Discordのデータは管理しません。
- デスクトップ側にもDiscordの自動起動を登録すると二重起動し得ます。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/discord/default.nix): enable、Fcitx5依存、HM接続。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/discord/home.nix): package（build_info.jsonの補正）、settings.jsonのmerge、user service。
