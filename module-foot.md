# foot

WaylandターミナルFootとFoot serverを全Home Manager（HM）ユーザーに設定します。

**Scope:** HM。自動依存は[Fonts](module-fonts)（NixOS）。[Hyprland](module-hyprland)・[Yazi](module-yazi)からも有効化されます。

## Packageとバージョン

HMの`programs.foot.package`（標準では`pkgs.foot`）を使用します。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.foot.enable` | boolean | `false` | Whether to enable shared Foot configuration. |

<!-- attos-options:end -->

関連する標準HM option（`home-manager.users.<user>`以下）:

- `programs.foot.enable = true`、`programs.foot.server.enable = true`。
- `programs.foot.package`、`programs.foot.settings`でpackage・INI設定を調整。
- `settings.main.font`は`mkDefault "Inconsolata Nerd Font Mono:size=11"`。
- `settings.colors-dark.alpha`は`mkDefault 0.65`。
- 標準HMが`foot/foot.ini`と`systemd.user.services.foot`（`foot --server`）を構成。

## 設定例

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

- enableやserver enableは通常優先度で共有設定されるため、無効化には優先度の調整が必要です。
- `modules.fonts.enable = false;`という通常代入は依存と競合します。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/foot/default.nix): enable、Fonts依存、HM接続。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/foot/home.nix): Foot serverと既定font・透過度。
