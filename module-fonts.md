# fonts

日本語Noto CJKフォントとInconsolata Nerd Fontをシステム・ユーザー環境に導入し、fontconfigの既定fontを揃えます。現在の作業ツリーを記述しています（moduleはgit HEADにも存在）。

**Scope:** NixOS + Home Manager（HM）。自動依存なし。[Foot](module-foot)から自動有効化されます。HMの準備は[共通設定](Home)を参照してください。

## Packageとバージョン

`pkgs.nerd-fonts.inconsolata`、`pkgs.noto-fonts-cjk-sans`、`pkgs.noto-fonts-cjk-serif`をNixOSとHM双方に登録します。利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）。NixOS標準の追加font群も既定で有効です。

利用ホストのflakeで`HOST`を置換すると、実際のfont package一覧とversionを確認できます。

```sh
nix eval --json --no-write-lock-file '.#nixosConfigurations.HOST.config.fonts.packages' \
  --apply 'ps: map (p: { name = p.pname or p.name; version = p.version or "unknown"; }) ps'
```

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

[共通設定](Home)の共有moduleをimport済みのNixOS設定です。追加fontを導入し、システム・ユーザーのmonospaceを変更します。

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

- `mkDefault`のfont設定と標準package群の有効化は通常代入で変更可能です。packageリストへの通常代入は共有リストへ追加され、削除には優先度の調整が必要です。
- HMを使わないユーザーにもNixOS側のfont導入は適用されます。HM側の設定は全HMユーザーに適用されます。
- アプリが独自font設定を持つ場合はそちらが優先されます。[Foot](module-foot)のfont名は別途指定されています。
- `fc-match monospace`や`fc-match 'Noto Sans CJK JP'`で実際の解決を確認してください。評価成功だけで表示品質は検証できません。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/fonts/default.nix): enable、NixOS import、HM接続。
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/fonts/nixos.nix): システムfont設定。
- [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/fonts/home.nix): ユーザーfont設定。
- [tests/modules.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/modules.nix): Fonts単独、Foot依存、package、既定値上書きを評価。
