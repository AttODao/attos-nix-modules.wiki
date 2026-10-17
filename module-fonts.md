# fonts

日本語Noto CJKフォントとInconsolata Nerd Fontをシステム・ユーザー環境に導入し、fontconfigの既定fontを揃えます。

**Scope:** NixOS + Home Manager（HM）。自動依存なし。[Foot](module-foot)から自動有効化されます。

## Packageとバージョン

`pkgs.nerd-fonts.inconsolata`、`pkgs.noto-fonts-cjk-sans`、`pkgs.noto-fonts-cjk-serif`をNixOSとHM双方に登録します。NixOS標準の追加font群も既定で有効です。

## 設定項目

| 独自option | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `modules.fonts.enable` | bool | `false`。有効時の追加必須値なし |

関連する標準option:

| Scope | Option | 共有設定 |
| --- | --- | --- |
| NixOS | `fonts.enableDefaultPackages` | `mkDefault true` |
| NixOS | `fonts.packages` | 上記3 package |
| NixOS | `fonts.fontconfig.defaultFonts` | 下記font名を`mkDefault` |
| HM | `home.packages` | 上記3 package |
| HM | `fonts.fontconfig.enable` | `true` |
| HM | `fonts.fontconfig.defaultFonts` | 下記font名を`mkDefault` |

既定は`sansSerif = [ "Noto Sans CJK JP" ]`、`serif = [ "Noto Serif CJK JP" ]`、`monospace = [ "Inconsolata Nerd Font Mono" ]`です。

## 設定例

追加fontを導入し、システム・ユーザーのmonospaceを変更します。

```nix
{ pkgs, ... }:
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  modules.fonts.enable = true;
  fonts.packages = [ pkgs.dejavu_fonts ];
  fonts.fontconfig.defaultFonts.monospace = [ "DejaVu Sans Mono" ];
  home-manager.users.alice = {
    home.stateVersion = "25.11"; # 既存値を保持
    fonts.fontconfig.defaultFonts.monospace = [ "DejaVu Sans Mono" ];
  };
}
```

## 設定の注意

- [Foot](module-foot)のfont名は別途指定されています。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/fonts/default.nix): enable、NixOS import、HM接続。
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/fonts/nixos.nix): システムfont設定。
- [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/fonts/home.nix): ユーザーfont設定。
