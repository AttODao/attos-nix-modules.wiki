# wireguard-client

復号済みruntime configをNetworkManagerへ一時WireGuard profileとしてimportします。**Scope:** NixOS。NetworkManagerを有効化します。serverは別の[WireGuard server](module-wireguard-server)。導入は[Home](Home)。

## Packageとバージョン

NetworkManager（libnm・NM typelib・cleanup用nmcli）とPython 3 + PyGObjectはホストのnixpkgs依存です。`python3.withPackages (ps: [ ps.pygobject3 ])` とNetworkManagerの `lib/girepository-1.0` を使います。共有flakeはnixpkgsを固定しません。native WireGuard importerはlibnm 1.40以降が必要で、今回のAPI確認対象はNetworkManager 1.58.1です。独自WireGuard parserはありません。

## 設定項目

| 独自option | 型 | 既定値・条件 |
| --- | --- | --- |
| `modules.wireguard-client.enable` | bool | false |
| `modules.wireguard-client.tunnels` | attrset of absolute runtime path strings | `{}`。interface名 → 復号済みWireGuard configの引用符付き絶対パス |
| `modules.wireguard-client.secretService` | null またはservice名文字列 | `null`。既存復号unitを非空tunnels時のrequires/afterへ追加 |

interface名は1–15文字の英数字・`_`・`=`・`+`・`.`・`-`。`.` と `..` 単独は拒否します。pathはNix path literal、store path、colon/改行、相対pathを拒否します。Nixはsecret内容を読みません。

## 設定例

[Home](Home)の共有入口をimport済み。指定fileの取得・復号・rootからの読み取り権限はconsumerが別途設定します。hardware/network/access/system.stateVersionもconsumer所有です。

```nix
{
  modules.wireguard-client = {
    enable = true;
    tunnels.wg0 = "/run/secrets/wireguard/wg0.conf";
  };
}
```

SOPSの既定はactivation scriptでの復号で、サービス再起動前にsecretを配置します。
`sops-install-secrets.service` は `sops.useSystemdActivation = true` の場合だけ存在します。
SOPSをimport済みのconsumerでは、公開APIで実際の復号方式に応じて選択します。

```nix
{ config, ... }:
{
  modules.wireguard-client.secretService =
    if config.sops.useSystemdActivation then
      "sops-install-secrets.service"
    else
      null;
}
```

service名は `[-a-zA-Z0-9@_.:]+[.]service` に一致する必要があります。存在しないunitを指定しないでください。moduleはSOPSや復号unitを作らず、enableかつ非空tunnels時だけ依存を追加します。

復号unit名は実環境に合わせてください。rotation時もconsumer側のsecret管理からwireguard-client-import.serviceをrestartします。SOPSなら該当secretの `restartUnits = [ "wireguard-client-import.service" ];` をconsumerで指定します。

## Runtime動作・注意

- `networking.networkmanager.enable = true` は通常優先度の代入です。consumerの通常代入falseと競合します。既存networkd/NM管理範囲・DNS/routes・接続権限をconsumerで確認してください。
- 空のtunnelsではNetworkManagerだけ有効化し、import unitは作りません。空でなければrootのoneshot unitがmulti-user.targetで起動し、NetworkManagerをrequires/after/partOfで参照します。
- systemd `LoadCredential` で開始時のsecretを渡し、0700の `/run/wireguard-client`、UMask 0077で一時copyを扱います。copyはimport後/失敗時に削除し、secretをNix storeへcopyしません。
- libnmの `NM.conn_wireguard_import` でローカルに読み込み、**daemonへ追加する前に** profile名を `WireGuard: wg0`、interface名を `wg0`、autoconnectをfalseへ設定します。`NM.Client.add_connection2` は `IN_MEMORY | BLOCK_AUTOCONNECT`（0x22）で追加します。追加直後にも自動接続対象にならず、import後のmodifyに依存しません。**moduleはVPNをactivateしません。**
- consumerの接続権限に応じてNM UIまたは `nmcli connection up "WireGuard: wg0"` で接続します。重複名がある場合はUUIDを使ってください。経路/DNS/endpoint/鍵と実際の接続確認はconsumer責任です。
- native importerが生成したUUIDをdaemon追加前に所有記録へ保存します。stop/失敗時はそのUUIDだけをnmcliで削除し、既存の無関係なprofileは削除しません。空のpending記録はrandom IDでcleanupし、旧CLI importerの記録も扱います。削除失敗時は記録を保持して次回startで再試行します。
- profileは非永続です。再起動/NetworkManager再起動/secret rotation後のimport・再接続を確認してください。secret由来のnmcli出力・libnm例外内容はerror logへ出さず、generic errorだけを表示します。
- secret内容・鍵・passwordをNix式やstoreへ入れず、fileの権限、復号順、rotation、バックアップをconsumerで管理します。moduleはsecretの探索/取得/復号をしません。

## 実装・検証

- [options](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/wireguard-client/default.nix)、[unit](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/wireguard-client/nixos.nix)、[import script](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/wireguard-client/import-tunnels.py)。
- [Nix評価](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/wireguard-client.nix)、[mock libnm/nmcli test](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/wireguard-client/test-import-tunnels.py)。実NetworkManager/WireGuard接続・secret供給・VPN経路の検証ではありません。
