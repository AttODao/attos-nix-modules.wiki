# steam

Steamと全Home Manager（HM）ユーザーのsteam/steamlink URI handlerを有効化します。**Scope:** NixOS + HM。自動依存は[PCManFM](module-pcmanfm)。導入は[Home](Home)。

## Packageとバージョン

標準NixOS `programs.steam.package`（通常 `pkgs.steam`）を使います。version・runtimeはホストのnixpkgsに依存します。Steamはunfreeで、許可はconsumer所有です。

## 設定項目

| 独自option | 型 | 既定値・条件 |
| --- | --- | --- |
| `modules.steam.enable` | bool | `false`。unfree許可とhardware設定はconsumer責任 |
| `modules.steam.firewall.remotePlay` | bool | `false` |
| `modules.steam.firewall.dedicatedServer` | bool | `false` |
| `modules.steam.firewall.localNetworkGameTransfers` | bool | `false` |

- NixOS `programs.steam.enable = true`。
- HM `xdg.mimeApps.enable = true`。steam/steamlink handlerは既定 `steam.desktop`。
- 公開firewall入力をそれぞれ標準 `programs.steam.remotePlay.openFirewall`、`dedicatedServer.openFirewall`、`localNetworkGameTransfers.openFirewall` へ `mkDefault` で転送します。Steam enableだけではこれらのportを開放しません。標準NixOS optionでの上書きも可能です。

## 設定例

[Home](Home)の共有入口をimport済み。既存のunfree許可policyがある場合は保持してください。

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

Remote Play等が必要な場合のみ対応する公開firewall optionをtrueにし、consumerのnetwork/access policyと照合します。

## 設定の注意

- GPU driver・32bit graphics/runtime・audio・controller/device権限・storage・実行ユーザー/access・stateVersionはconsumer所有です。
- Steam library、Proton prefix、ログイン・認証情報は配布/初期化しません。保存先のmount/ownership、既存データを確認してください。
- PCManFMの依存先も有効になります。依存先へ通常代入でfalseを指定すると競合します。
- URI handlerは全HMユーザーへ適用されます。firewall開放は認証や公開範囲の保証ではありません。

## 実装・検証

- [module](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/steam/default.nix)、[NixOS設定](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/steam/nixos.nix)、[HM設定](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/steam/home.nix)。
- [Nix評価](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/steam.nix): 依存、handler、標準firewall指定。実Steam build・ログイン・ゲーム実行は別検証です。
