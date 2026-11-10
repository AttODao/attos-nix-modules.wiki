# steam

Steamと全Home Manager（HM）ユーザーのsteam/steamlink URI handlerを有効化します。**Scope:** NixOS + HM。自動依存は[Yazi](module-yazi)（Foot経由でFonts）。導入は[Home](Home)。

## Packageとバージョン

標準NixOS `programs.steam.package`（通常 `pkgs.steam`）を使います。version・runtimeはホストのnixpkgsに依存します。Steamはunfreeで、許可はconsumer所有です。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.steam.enable` | boolean | `false` | Whether to enable shared Steam configuration. |
| `modules.steam.firewall.dedicatedServer` | boolean | `false` | Whether to enable Steam dedicated server firewall ports. |
| `modules.steam.firewall.localNetworkGameTransfers` | boolean | `false` | Whether to enable Steam local network transfer firewall ports. |
| `modules.steam.firewall.remotePlay` | boolean | `false` | Whether to enable Steam Remote Play firewall ports. |

<!-- attos-options:end -->

- NixOS `programs.steam.enable = true`。
- HM `xdg.mimeApps.enable = true`。steam/steamlink handlerは既定 `steam.desktop`。
- 公開firewall入力をそれぞれ標準 `programs.steam.remotePlay.openFirewall`、`dedicatedServer.openFirewall`、`localNetworkGameTransfers.openFirewall` へ `mkDefault` で転送します。Steam enableだけではこれらのportを開放しません。

## 設定例

```nix
{
  nixpkgs.config.allowUnfree = true; # 広い許可。必要ならconsumerの許可predicateへ
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice.home.stateVersion = "25.11"; # 既存値を保持
  modules.steam.enable = true;
  modules.steam.firewall.remotePlay = false; # 必要なホストだけtrue
}
```

## 設定の注意

- GPU driver・32bit graphics/runtime・audio・controller/device権限・storage・実行ユーザー/access・stateVersionはconsumer所有です。
- Steam library、Proton prefix、ログイン・認証情報は配布/初期化しません。
- Yaziの依存先（Foot・Fonts）も有効になります。
- URI handlerは全HMユーザーへ適用されます。

## 実装

- [module](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/steam/default.nix)、[NixOS設定](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/steam/nixos.nix)、[HM設定](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/steam/home.nix)。
