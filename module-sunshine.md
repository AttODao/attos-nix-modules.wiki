# sunshine

Sunshineのnative user serviceとWeb UIのgateway登録です。Scope: NixOS。local実体の依存: Hyprland・Steam。

## Packageと設定項目
package/versionはhost pkgsに従います。
namespace: `modules.public-services."<FQDN>".sunshine`。
enable=false、host=null（有効時必須）、deploy=true、backendUrl=null（有効時必須）。enableと所有OSのhostだけで実体・Hyprland・Steamを起動します。
標準services.sunshine.*で設定します。shared defaultsはwlr capture、hostName由来のname、公開FQDNのCSRF origin、Desktop/Steam Big Picture。openFirewall=false、capSysAdmin=falseです。

## 設定例
```nix
{
  modules.public-services."stream.example.org".sunshine = {
    enable = true;
    host = "desktop";
    backendUrl = "https://10.88.0.11:47990";
  };
  services.sunshine.settings = {
    output_name = "moonlight"; # consumerの実際の出力
    audio_sink = "consumer-sink";
  };
}
```

## 注意
Steamのunfree許可、GPU/device権限、headless unit、音声sink、解像度切替、pairing・認証・lingerはconsumer。
unit依存は標準systemd.user.services.sunshine.requires/afterへ設定します。
Web UI proxyだけでstreaming portは開きません。interface限定firewall等はconsumerで設定します。
設定/appsを宣言するとupstream Web UIからの変更は保持されないため、既存設定を移行前に比較してください。
deploy=false/host不一致ではHyprland/Steam/Sunshineを有効にしません。
現gatewayは自己署名upstreamのTLS証明書検証を無効にするtransportを使います。backend経路の隔離・信頼CAが必要な場合の設定はconsumer側で確認してください。共通catalogとserver-dotfiles統合は[公開サービス](module-public-services)を参照してください。

## 実装
[modules/sunshine](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/sunshine)。
このページは未公開の追加作業ツリーを記述します。評価成功と実機適用は別です。
