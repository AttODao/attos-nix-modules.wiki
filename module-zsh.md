# zsh

Zshのautosuggestion・syntax highlightingとStarshipのGruvbox風promptをNixOSのsystem zshrcで有効化します（rootを含む全ユーザー）。Home Manager（HM）側は各HMユーザーの`programs.zsh`だけを有効化し、session変数や他moduleのshell integrationを読み込みます。別moduleの依存はなく、Starshipを同梱します。ログインシェルの選択は利用側です。

## Packageとバージョン

Zsh・Starship・autosuggestion / syntax highlighting pluginは標準NixOS / HM moduleから供給します。**利用ホストのnixpkgsに依存**。custom derivationやOCI imageはありません。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.zsh.enable` | boolean | `false` | Whether to enable shared Zsh configuration with Starship. |

<!-- attos-options:end -->

有効時の標準option:

| scope | option・設定値 |
| --- | --- |
| NixOS | `programs.zsh.enable=true`、`autosuggestions.enable=true`、`syntaxHighlighting.enable=true` |
| NixOS | `programs.starship.enable=true`と共通`settings` |
| HM | `programs.zsh.enable=true`のみ（plugin・Starshipは有効化しない） |

Starshipの`settings`は、共有repoへコピーしたupstream preset（`modules/zsh/gruvbox-rainbow.toml`。写し元のStarship versionは`settings.nix`のコメント）を読み込み、次の差分だけを上書きします。評価時に`pkgs.starship`の中身は読みません（IFDを避けるため）。

- `os.symbols.NixOS`をNixOS icon `󱄅`に変更
- `c` / `cpp` / `haskell` / `pixi`のsymbolを変更し、`cpp`を有効化
- `conda`のsymbolと`format`を変更

preset本体はコピーなので、Starshipを更新してもpromptの設定は変わりません。upstream presetの変更を取り込むときはファイルを差し替えます。

## 設定例

```nix
{ pkgs, ... }:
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
  };
  # promptはNixOS側で調整する（共有値は各leafがmkDefault）
  programs.starship.settings.time.time_format = "%T";
}
```

HMなしでもNixOS側のZsh / Starshipは有効化できます。

## 設定の注意

- enableだけでは`users.defaultUserShell`や各ユーザーのshellを変更しません。
- plugin・promptはNixOSのsystem-wide設定だけで、HM側の`programs.starship`は有効化しません。prompt調整はNixOSの`programs.starship.settings`へ書きます。共有値（presetを含む）は各leafが`mkDefault`のため、通常代入で一部のキーだけ変えられます。`autosuggestions`・`syntaxHighlighting`のenableも`mkDefault`です。
- promptはNerd Font glyphを多数使用します。fontの導入・terminalのfont指定は別設定です。[fonts](module-fonts)等を利用側で選択します。
- HMユーザー側で`programs.starship.enable`や手書きinitにより別途promptを初期化すると、system zshrcのStarshipと二重初期化になります。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/zsh/default.nix): enable、静的NixOS import、HM接続。
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/zsh/nixos.nix): system側plugin・Starship。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/zsh/home.nix): HM側`programs.zsh`の有効化。
- [settings.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/zsh/settings.nix): upstream presetと差分のStarship設定。
