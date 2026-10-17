# zsh

Zshのautosuggestion・syntax highlightingとStarshipのGruvbox風promptをNixOS / Home Manager（HM）の両scopeで有効化します。別moduleの依存はなく、Starshipを同梱します。ログインシェルの選択は利用側です。

NixOS側にもHMと同じStarship設定を適用します。

## Packageとバージョン

Zsh・Starship・autosuggestion / syntax highlighting pluginは標準NixOS / HM moduleから供給します。**利用ホストのnixpkgsに依存**。custom derivationやOCI imageはありません。

## 設定項目

| 独自option | 型 | 既定値 | 必須条件 |
| --- | --- | --- | --- |
| `modules.zsh.enable` | boolean | `false` | 使用時に`true` |

有効時の標準option:

| scope | option・設定値 |
| --- | --- |
| NixOS | `programs.zsh.enable=true`、`autosuggestions.enable=true`、`syntaxHighlighting.enable=true` |
| NixOS | `programs.starship.enable=true`と共通`settings` |
| HM | `programs.zsh.enable=true`、`autosuggestion.enable=true`、`syntaxHighlighting.enable=true` |
| HM | `programs.starship.enable=true`、`enableZshIntegration=true`と共通`settings` |

NixOSの`autosuggestions`は複数形、HMの`autosuggestion`は単数形です。promptは`gruvbox_dark` palette、常時username、OS icon、directory（3階層省略・名前置換）、Git、言語version、Docker/Conda/Pixi、時刻`%R`、改行とstatus文字を表示します。

## 設定例

```nix
{ pkgs, lib, ... }:
{
  users.users.alice = {
    isNormalUser = true;
    shell = pkgs.zsh; # ログインシェルは利用側が明示
  };
  modules.home-manager.users = [ "alice" ];
  modules.zsh.enable = true;
  home-manager.users.alice = {
    home.stateVersion = "25.11";
    programs.zsh.shellAliases.ll = "ls -lah";
    programs.starship.settings.time.time_format = lib.mkForce "%T";
  };
}
```

ホスト全体にも同じ時刻表示を使う場合は`programs.starship.settings.time.time_format = lib.mkForce "%T";`をNixOS側に追加します。HMなしでもNixOS側のZsh / Starshipは有効化できます。

## 設定の注意

- enableだけでは`users.defaultUserShell`や各ユーザーのshellを変更しません。
- NixOS側はsystem-wide shell設定、HM側は全HMユーザーへ適用します。HMだけの変更がNixOSのprompt設定も変えるわけではありません。
- promptはNerd Font glyphを多数使用します。fontの導入・terminalのfont指定は別設定です。[fonts](module-fonts)等を利用側で選択します。
- 現在は両scopeでZsh plugin / Starshipを有効化します。既存の手書きinitや別promptとの二重初期化を移行時に確認してください。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/zsh/default.nix): enable、静的NixOS import、HM接続。
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/zsh/nixos.nix): system側plugin・Starship。
- [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/zsh/home.nix): HM側plugin・Starship。
