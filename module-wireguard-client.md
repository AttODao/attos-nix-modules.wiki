# wireguard-client

復号済みWireGuard設定をNetworkManagerへ一時importします。Scope: NixOS。依存: NetworkManager。

## Packageと設定項目
NetworkManager/Pythonはホストのpkgsを使用します。
- `modules.wireguard-client.enable`: bool、既定false。
- `modules.wireguard-client.tunnels`: interface名からruntime絶対パス文字列へのattrset、既定{}。名前は1～15文字の英数字・_・=・+・.・-（. / ..は禁止）。Nixパスリテラル・storeパスは拒否します。

## 設定例
```nix
{
  modules.wireguard-client = {
    enable = true;
    tunnels.wg0 = "/run/secrets/wireguard/wg0.conf";
  };
  systemd.services.wireguard-client-import = {
    requires = [ "sops-install-secrets.service" ];
    after = [ "sops-install-secrets.service" ];
  };
}
```

## 注意
秘密の探索・復号・権限・rotationはconsumer側。rotation時はこのunitをrestartしてください。
systemd LoadCredentialで読み、root専用runtime領域で扱います。autoconnectはfalse、接続名はWireGuard: <interface>。stop/失敗時は所有UUIDだけを削除し、秘密を含み得るnmcli出力を表示しません。
空tunnelsではimport unitを作りません。削除失敗時の所有記録は次回startで再試行できるよう保持します。unitを外す前に正常stopを確認してください。
runtime test: `python3 modules/wireguard-client/test-import-tunnels.py`。

## 実装
[modules/wireguard-client](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/wireguard-client)。
このページは未公開の追加作業ツリーを記述します。評価成功と実機適用は別です。
