# wireguard-client

宣言したWireGuard tunnelをNetworkManagerのruntime profileとして作成します。**Scope:** NixOS。NetworkManagerを有効化します。serverは別の[WireGuard server](module-wireguard-server)。導入は[Home](Home)。

## Packageとバージョン

NetworkManagerはホストのnixpkgs依存です。profileは標準の`networking.networkmanager.ensureProfiles.profiles`で生成し、秘密鍵は標準`NetworkManager-ensure-profiles.service`のscript先頭でruntime fileから読み、envsubstでprofileへ埋め込みます。独自serviceはありません。

## 設定項目

| 独自option | 型 | 既定値・条件 |
| --- | --- | --- |
| `modules.wireguard-client.enable` | bool | false |
| `modules.wireguard-client.tunnels` | attrset of submodule | `{}`。interface名 → tunnel定義（下表） |

interface名は1–15文字の英数字・`_`・`=`・`+`・`.`・`-`。`.` と `..` 単独は拒否します。

`tunnels.<interface>`のfields:

| field | 型 | 既定値・条件 |
| --- | --- | --- |
| `autoconnect` | bool | `false`。trueならNetworkManagerが起動時（login前）から自動で接続する。全経路tunnel（`0.0.0.0/0`）ではmachineの全通信がtunnelを通る |
| `privateKeyFile` | absolute runtime path string | 必須。復号済みclient秘密鍵。Nix path literal、store path、colon/改行を拒否 |
| `addresses` | non-empty list of string | 必須。CIDR付きinterface address（IPv4/IPv6、`:`を含むものをIPv6として扱う） |
| `dns` | list of string | `[]`。接続中に使うDNS server |
| `peers` | non-empty list of submodule | 必須。下表 |

`peers`の各要素:

| field | 型 | 既定値・条件 |
| --- | --- | --- |
| `publicKey` | base64 WireGuard公開鍵 | 必須。秘密ではなくNix storeへ入ります |
| `endpoint` | null or string | `null`。`host:port` |
| `allowedIPs` | list of string | 必須。CIDR付き |
| `persistentKeepalive` | null or 1–65535 | `null` |

## 設定例

秘密鍵fileの取得・復号・rootからの読み取り権限はconsumerが別途設定します。

```nix
{
  modules.wireguard-client = {
    enable = true;
    tunnels.wg0 = {
      privateKeyFile = "/run/secrets/wireguard/wg0.key";
      addresses = [ "10.252.0.2/32" ];
      dns = [ "10.252.0.1" ];
      peers = [
        {
          publicKey = "<server public key>";
          endpoint = "wg.example.org:51820";
          allowedIPs = [ "0.0.0.0/0" ];
          persistentKeepalive = 25;
        }
      ];
    };
  };
}
```

既存のwg-quick形式`.conf`からは、`[Interface]`の`Address`/`DNS`、`[Peer]`の`PublicKey`/`Endpoint`/`AllowedIPs`/`PersistentKeepalive`をそれぞれのfieldへ移し、`PrivateKey`だけを単独のruntime fileにします。

## Runtime動作・注意

- `networking.networkmanager.enable = true` は通常優先度の代入です。consumerの通常代入falseと競合します。
- profileは`wireguard-<interface>`、表示名`WireGuard: <interface>`、`autoconnect`はtunnelの`autoconnect`（既定false）で、標準の`NetworkManager-ensure-profiles.service`が`/run/NetworkManager/system-connections`へ書きます。rebootで消え、起動時に再作成されます。`autoconnect = false`のtunnelは、moduleがactivateしません。
- 秘密鍵は`NetworkManager-ensure-profiles.service`実行時にruntime fileから読み、`UMask=0177`のroot専用profileへ書きます。秘密鍵の内容はNix storeへ入りません。rotation後は`NetworkManager-ensure-profiles.service`を再起動します（sops-nixなら`restartUnits`）。
- secret agent（nm-file-secret-agent等）方式は使いません。NetworkManagerはユーザーが要求した接続では同じuidのagentにしか問い合わせないため、rootのagentでは`nmcli`やUIからの接続が`No agents were available`で失敗します。
- consumerの接続権限に応じてNM UIまたは `nmcli connection up "WireGuard: wg0"` で接続します。
- 共有の生成値以外のprofile keyは、標準`networking.networkmanager.ensureProfiles.profiles."wireguard-<interface>"`へ追加できます。

## 実装

- [options](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/wireguard-client/default.nix)、[profile生成](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/wireguard-client/nixos.nix)。
