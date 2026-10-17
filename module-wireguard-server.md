# wireguard-server

単独利用は `modules.wireguard-server.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gateway/Swarmを不要にします（localhost既定: native wg0）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN/Swarm連携説明は公開record経由の場合です。

clientをnative WireGuard interfaceのpeerとして宣言し、client設定とQR表示コマンドを生成するNixOS専用module。Home Manager・Docker・Swarmの依存はなく、HMユーザーなしで使える。interfaceのIP・listener・firewall・NAT・DNSとkey供給は利用側が設定する。共有importは[共通設定](Home)、hostname登録は[公開サービス](module-public-services)を参照。

## Packageとバージョン

- 標準`networking.wireguard`、Go program `attopkgs.wireguard-runtime`（標準libraryのみ）・`qrencode`を使う。`wireguard-client-config-sync`のExecStartと、binary wrapperの`wg-qr`を生成する。OCI image・独自取得versionはない。
- **利用ホストのnixpkgsに依存**。
## 設定項目

公開時は`modules.public-services."<FQDN>".wireguard-server`以下。「local」は`enable = true; deploy = true;`かつ`host`がそのOSの`networking.hostName`と一致するとき。HTTP `backendUrl` optionはない。

| 項目 | 型 | 既定値 | 用途・必須条件 |
| --- | --- | --- | --- |
| `enable` | bool | `false` | 登録・有効化 |
| `host` | null / 非空文字列 | `null` | 有効時必須の所有OS名 |
| `deploy` | bool | `true` | falseはendpoint登録のみ。local interface・unit・keyは不要 |
| `private` | bool | `false` | 公開CNAMEからhostnameを除外。WireGuard UDP listenerへのallowlistは作らない |
| `serverPublicKeyFile` | null または runtime絶対パス文字列 | `null` | local必須。client設定用server public key |
| `clients` | client submoduleのattrset | `{}` | client名はlocal時に`[a-z0-9][a-z0-9_-]*`を検査 |
| `clients.<name>.address` | 検査付きIPv4文字列 | 既定なし | clientを宣言したら必須。CIDRなし、0–255のoctet、不要な先頭ゼロなし。local client間で重複不可 |
| `clients.<name>.ipv6Address` | null または小文字canonical IPv6文字列 | `null` | 任意。CIDRなし。native peerの`allowedIPs`へ`/128`、生成client設定の`Address`へ`/128`と`AllowedIPs`へ`::/0`を追加。IPv4を含む全client addressで重複不可。wg0のIPv6 address・forwarding・NAT66/routingは利用側が設定する |
| `clients.<name>.publicKey` | base64 WireGuard公開鍵 | 既定なし | clientを宣言したら必須。`wg0`のnative peer（名前はclient名）として宣言。秘密ではなくNix storeへ入る |
| `clients.<name>.presharedKeyFile` | null または runtime絶対パス文字列 | `null` | 任意。native peerと生成client設定の両方で使うpreshared key |
| `clients.<name>.privateKeyFile` | null または runtime絶対パス文字列 | `null` | localでそのclientがある場合に必須。client設定生成用 |
| `clientDns` | null または singleLineStr | `null` | local必須。runtimeでIPv4/IPv6のIP addressを検査。hostname/listではない |
| `clientConfigsDirectory` | runtime絶対パス文字列 | `"/run/wireguard/client-configs"` | 秘密を含む生成client configの保存先。専用directoryを使用 |
| `clientConfigSync.user` / `clientConfigSync.group` | 非空文字列 | `"root"` / `"root"` | 既存config生成identity・保存先group |
| `clientConfigSync.umask` | 4桁octal文字列 | `"0077"` | config生成processのumask |
| `clientConfigSync.runtimeDirectoryMode` | 4桁octal文字列 | `"0700"` | `/run/`配下の生成directoryのmode |
| `clientConfigSync.fileMode` | enum `0600` / `0640` / `0660` | `"0600"` | atomic公開前のconfig mode。groupアクセスはprivate keyを露出するため信頼したgroupのみ |
| `ipv4Forwarding` | bool | `false` | 所有OSのIPv4 all/default forwardingを有効化。address/NAT/firewallは別 |

runtime pathは引用符付き文字列。Nix path・store内・colon・改行を拒否する。keyの内容は評価時には読まない。各fileはruntimeでBase64 decode後32 byteであることを検査する。対応するpublic/private key pairの用意は利用側。

標準optionで必要・関連する設定:

- 対象interfaceは`networking.wireguard.interfaces.wg0`固定です。`ips`は利用側で指定し、`listenPort`は`mkDefault 51820`で通常上書きできます。client endpointは登録FQDNと有効なnative listenPortから導出します。
- `networking.wireguard.interfaces.wg0.peers`: 共有moduleが`clients`から生成する（`allowedIPs = [ "<address>/32" ]`）。追加peerは同じoptionへ通常どおり宣言できる。networkd backendも使える。
- server private keyは標準`networking.wireguard.interfaces.wg0.privateKeyFile`へ引用符付きruntime絶対pathを指定します。native `privateKey`はnull、`generatePrivateKeyFile`はfalse必須です。
- `networking.firewall` / `networking.nat`: listener公開・NATを利用側で設定する。IPv4 forwardingは公開 `ipv4Forwarding` で選ぶ。DNS resolverも自動構成しない。[DNS](module-dns)を使う場合は登録用`wireguardAddress`とresolver listenerを別途設定する。
- config生成の実行identity・configアクセスは公開 `clientConfigSync` を使う。

## 設定例

server/clientのkeyは利用側のsecret管理でruntimeに供給済みとする。

```nix
{ ... }:
{
  modules.public-services."vpn.example.org".wireguard-server = {
    enable = true;
    host = "vpn-host";
    serverPublicKeyFile = "/run/secrets/wg-server-public";
    clientDns = "1.1.1.1";
    ipv4Forwarding = true;
    # 信頼した既存運用ユーザーに閲覧を許す場合:
    clientConfigSync = { user = "operator"; group = "operators"; umask = "0007"; runtimeDirectoryMode = "0770"; fileMode = "0660"; };
    clients.phone = {
      address = "10.252.0.2";
      publicKey = "<phone public key>";
      privateKeyFile = "/run/secrets/wg-phone-private";
    };
  };
  networking.hostName = "vpn-host";
  networking.wireguard.interfaces.wg0 = {
    privateKeyFile = "/run/secrets/wg-server-private";
    ips = [ "10.252.0.1/24" ];
    listenPort = 51820;
    # privateKey/generatePrivateKeyFileは宣言しない
  };
  networking.firewall.allowedUDPPorts = [ 51820 ];
  # 生成clientはIPv4 full tunnel。外向き通信を許す構成例。
  networking.nat = {
    enable = true;
    externalInterface = "enp1s0";
    internalInterfaces = [ "wg0" ];
  };
}
```

secret管理のunit依存で、native `wireguard-wg0`・config生成より先にfileを配置する。

```sh
sudo wg-qr --list
sudo wg-qr phone
# QRはclient private keyを含む設定そのもの。画面・ログへ不用意に保存しない。
```

remote登録だけならlocal必須入力は不要:

```nix
modules.public-services."vpn.example.org".wireguard-server = {
  enable = true;
  host = "vpn-host";
  deploy = false;
};
```

この登録はDNS/CNAME等のmetadataであり、remote WireGuardの起動やUDP proxyを作らない。

## 設定の注意

- サービスごとのlocal deploymentは1件まで。FQDNは小文字の有効なDNS label。同一hostnameの有効な他サービスとvisibilityを一致させる。
- peerは標準のnative peer unit（`wireguard-wg0-peer-<client>`、networkd backendではnetdev）で設定される。client追加・削除はrebuildで反映する。
- 生成client設定は`Address = <address>/32`（`ipv6Address`指定時は`, <ipv6Address>/128`を追加）、指定DNS、server public key、（指定時）preshared key、endpoint、`AllowedIPs = 0.0.0.0/0`（`ipv6Address`指定時は`, ::/0`を追加）、`PersistentKeepalive = 25`。split tunnelを設定する独自optionはない。IPv6 DNSが型/runtime検査を通っても、生成IPv4 routeだけで到達できるとは限らない。
- client configは全入力を検査してからfile単位でatomic交換する（全file一括transactionではない）。既定directoryは0700、configは0600。`clientConfigSync.fileMode` で信頼したgroupの読取/書込を選べます。削除したclientに対応する`*.conf`は削除するため、他用途のconfigを同じdirectoryへ置かない。
- `wireguard-client-config-sync.service`はmulti-user.targetから起動する独立oneshot。root/root・UMask0077が共有既定。
- config生成unitは`ProtectSystem = strict`等で保護し、出力先をReadWritePathsに指定する。`/run/`配下ではRuntimeDirectoryを作る。
- 同一pathのkey rotationはmetadataの変更にならないため自動再実行を保証しない。secret管理のrestartUnits/起動順をnative interfaceとconfig生成unitに合わせる。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/wireguard-server/default.nix): 全option、native peer生成、native設定とのassertion、metadata・wrapper・unit。
- [wireguard-runtime](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/wi/wireguard-runtime/main.go): runtime key検査、client設定・QR生成。
