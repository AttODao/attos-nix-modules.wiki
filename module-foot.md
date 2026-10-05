# foot

WaylandターミナルFootとFoot serverを全Home Manager（HM）ユーザーに設定します。現在の作業ツリーを記述しています（moduleはgit HEADにも存在）。

**Scope:** HM。自動依存は[Fonts](module-fonts)（NixOS + HM）。[Hyprland](module-hyprland)からも有効化されます。導入基盤は[共通設定](Home)を参照してください。

## Packageとバージョン

HMの`programs.foot.package`（標準では`pkgs.foot`）を使用します。利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）。Fontsの3 packageもホスト依存です。

利用ホストのflakeで`HOST`・`USER`を置換します。

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.config.home-manager.users.USER.programs.foot.package.version'
```

## 設定項目

| 独自option | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `modules.foot.enable` | bool | `false`。有効時の追加必須値なし |

関連する標準HM option（`home-manager.users.<user>`以下）:

- `programs.foot.enable = true`、`programs.foot.server.enable = true`。
- `programs.foot.package`、`programs.foot.settings`でpackage・INI設定を調整。
- `settings.main.font`は`mkDefault "Inconsolata Nerd Font Mono:size=11"`。
- `settings.colors-dark.alpha`は`mkDefault 0.65`。
- 標準HMが`foot/foot.ini`と`systemd.user.services.foot`（`foot --server`）を構成。

## 設定例

共有moduleを[共通設定](Home)に従いimport済みのNixOS設定です。

```nix
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  modules.foot.enable = true;
  home-manager.users.alice = {
    home.stateVersion = "25.11"; # 既存値を保持
    programs.foot.settings = {
      main.font = "Inconsolata Nerd Font Mono:size=13";
      colors-dark.alpha = 1.0;
    };
  };
}
```

`footclient`はserverへ接続して開きます。単独起動は`foot`です。[Hyprland](module-hyprland)の`SUPER + Return`は`footclient`を使用します。

## 設定の注意

- font・alphaは通常代入で変更できます。enableやserver enableは通常優先度で共有設定されるため、無効化には優先度の調整が必要です。
- `modules.fonts.enable = false;`という通常代入は依存と競合します。
- Waylandセッションが必要です。serverが起動しない場合は`systemctl --user status foot.service`とセッション環境を確認してください。
- ログインシェル・ユーザー作成・stateVersionは利用側の責任です。Footはシェル設定を自動変更しません。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/foot/default.nix): enable、Fonts依存、HM接続。
- [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/foot/home.nix): Foot serverと既定font・透過度。
- [tests/modules.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/modules.nix): 依存、unit、INI、上書き、型を評価。
