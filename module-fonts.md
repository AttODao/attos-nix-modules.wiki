# fonts

日本語Noto CJKフォントとInconsolata Nerd Fontをシステムに導入し、system fontconfigの既定fontを揃えます。

**Scope:** NixOS。自動依存なし。[Foot](module-foot)から自動有効化されます。

## Packageとバージョン

`pkgs.nerd-fonts.inconsolata`、`pkgs.noto-fonts-cjk-sans`、`pkgs.noto-fonts-cjk-serif`をNixOSの`fonts.packages`に登録します。NixOS標準の追加font群も既定で有効です。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.fonts.enable` | boolean | `false` | Whether to enable shared system fonts. |

<!-- attos-options:end -->

関連する標準option:

| Scope | Option | 共有設定 |
| --- | --- | --- |
| NixOS | `fonts.enableDefaultPackages` | `mkDefault true` |
| NixOS | `fonts.packages` | 上記3 package |
| NixOS | `fonts.fontconfig.defaultFonts` | 下記font名を`mkDefault` |

既定は`sansSerif = [ "Noto Sans CJK JP" ]`、`serif = [ "Noto Serif CJK JP" ]`、`monospace = [ "Inconsolata Nerd Font Mono" ]`です。

## 設定例

追加fontを導入し、システムのmonospaceを変更します。

```nix
{ pkgs, ... }:
{
  modules.fonts.enable = true;
  fonts.packages = [ pkgs.dejavu_fonts ];
  fonts.fontconfig.defaultFonts.monospace = [ "DejaVu Sans Mono" ];
}
```

## 設定の注意

- HM側のfont packageやuser fontconfigは設定しません。ユーザー別に変更する場合は標準`home-manager.users.<name>.fonts.fontconfig`等を利用側で設定します。

- [Foot](module-foot)のfont名は別途指定されています。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/fonts/default.nix): enable、NixOS import。
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/fonts/nixos.nix): システムfont設定。
