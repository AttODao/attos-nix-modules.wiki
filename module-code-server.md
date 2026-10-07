# code-server

標準NixOS code-serverの実体と、既存gateway登録を一つの公開namespaceで扱います。Scope: NixOS。別global enable aliasはありません。

## Packageと設定項目
namespace: `modules.public-services."<FQDN>".code-server`。
enable=false、host=null（有効時必須）、deploy=true、backendUrl=null（有効時必須）。hostは所有OSのnetworking.hostNameで、標準services.code-server.host（bind address）とは別です。
environmentFileはruntime絶対パス文字列またはnull。local password認証時必須で、PASSWORD/HASHED_PASSWORDをruntimeで供給します。
標準services.code-serverでpackage/user/group/port/userDataDir/extensionsDir/authを調整します。共有既定はbind=0.0.0.0:4444、password認証、telemetry/update check無効です。

## 設定例
```nix
{
  modules.public-services."code.example.org".code-server = {
    enable = true;
    host = "development"; # networking.hostNameに一致
    backendUrl = "http://10.88.0.10:4444";
    environmentFile = "/run/secrets/code-server.env";
  };
  services.code-server = {
    user = "dev"; # consumerで作成済みのユーザー
    group = "users";
    userDataDir = "/srv/code/data";
  };
}
```

## Package overrideと注意
通常はhost pkgsのcode-serverを使用します。旧standalone releaseのNerd Font patchは
`services.code-server.package = attopkgs.code-server { src = inputs.code-server-release; };`
で使用できます。consumerがrelease URL/hashを固定します。旧consumerは4.135.0です。
データ・認証を宣言的に上書きしません。env fileの復号・owner/permission・unit順序・rotation、保存先、ユーザー、firewallはconsumer。
enableとhostだけで所有OSの実体を起動します。deploy=false/host不一致なら実体・local必須envを要求しません。auth=noneへの変更は明示的なconsumerの認証policyです。共通catalogとserver-dotfiles統合は[公開サービス](module-public-services)を参照してください。
install check: `python3 packages/code-server/test-install.py`（mock assets/tools）。

## 実装
[modules/code-server](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/code-server)。
このページは未公開の追加作業ツリーを記述します。評価成功と実機適用は別です。
