# wireguard-server

単独利用は `modules.wireguard-server.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gateway/Swarmを不要にします（localhost既定: native wg0）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN/Swarm連携説明は公開record経由の場合です。

native WireGuard interfaceにruntime keyからpeerを同期し、client設定とQR表示コマンドを生成するNixOS専用module。Home Manager・Docker・Swarmの依存はなく、HMユーザーなしで使える。interfaceのIP・listener・firewall・NAT・DNSとkey供給は利用側が設定する。共有importは[共通設定](Home)、hostname登録は[公開サービス](module-public-services)を参照。

## Packageとバージョン

- `networking.wireguard`のnative script backend、`pkgs.wireguard-tools`・`python3`・`iproute2`・`qrencode`を使う。共有scriptを包む`wireguard-peer-sync`・`wireguard-client-config-sync`・`wg-qr`を生成する。OCI image・独自取得version・`attopkgs`はない。
- **利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）**。執筆時のホスト`<nixpkgs>`（`lib.version = "26.11pre-git"`）の参考値: wireguard-tools `1.0.20260223`、Python `3.14.7`、iproute2 `7.1.0`、qrencode `4.1.1`。kernel側WireGuardのversionも利用ホストのkernelに依存する。

```sh
nix-instantiate --eval --strict --json --expr '
  let p = import <nixpkgs> {}; in
  { wireguard = p.wireguard-tools.version; python = p.python3.version;
    iproute2 = p.iproute2.version; qrencode = p.qrencode.version; }'
```

## 設定項目

すべて`modules.public-services."<FQDN>".wireguard-server`以下。globalな`modules.wireguard-server.enable`はない。「local」は`enable = true; deploy = true;`かつ`host`がそのOSの`networking.hostName`と一致するとき。HTTP `backendUrl` optionはない。

| 項目 | 型 | 既定値 | 用途・必須条件 |
| --- | --- | --- | --- |
| `enable` | bool | `false` | 登録・有効化 |
| `host` | null / 非空文字列 | `null` | 有効時必須の所有OS名 |
| `deploy` | bool | `true` | falseはendpoint登録のみ。local interface・unit・keyは不要 |
| `private` | bool | `false` | 公開CNAMEからhostnameを除外。WireGuard UDP listenerへのallowlistは作らない |
| `serverPublicKeyFile` | null または runtime絶対パス文字列 | `null` | local必須。client設定用server public key |
| `clients` | client submoduleのattrset | `{}` | client名はlocal時に`[a-z0-9][a-z0-9_-]*`を検査 |
| `clients.<name>.address` | 検査付きIPv4文字列 | 既定なし | clientを宣言したら必須。CIDRなし、0–255のoctet、不要な先頭ゼロなし。local client間で重複不可 |
| `clients.<name>.publicKeyFile` | null または runtime絶対パス文字列 | `null` | localでそのclientがある場合に必須。server peer同期用 |
| `clients.<name>.privateKeyFile` | null または runtime絶対パス文字列 | `null` | localでそのclientがある場合に必須。client設定生成用 |
| `clientDns` | null または singleLineStr | `null` | local必須。runtimeでIPv4/IPv6のIP addressを検査。hostname/listではない |
| `clientConfigsDirectory` | runtime絶対パス文字列 | `"/run/wireguard/client-configs"` | 秘密を含む生成client configの保存先。専用directoryを使用 |

| `peerSync.user` / `peerSync.group` | 非空文字列 | `"root"` / `"root"` | 既存peer同期identity。account/groupは作らない |
| `peerSync.ambientCapabilities` | `CAP_NET_ADMIN` / `CAP_SYS_ADMIN`のlist | `[]` | 非rootのpeer同期capability。namespaceへ入る場合はSYS_ADMINも必要 |
| `clientConfigSync.user` / `clientConfigSync.group` | 非空文字列 | `"root"` / `"root"` | 既存config生成identity・保存先group |
| `clientConfigSync.umask` | 4桁octal文字列 | `"0077"` | config生成processのumask |
| `clientConfigSync.runtimeDirectoryMode` | 4桁octal文字列 | `"0700"` | `/run/`配下の生成directoryのmode |
| `clientConfigSync.fileMode` | enum `0600` / `0640` / `0660` | `"0600"` | atomic公開前のconfig mode。groupアクセスはprivate keyを露出するため信頼したgroupのみ |
| `ipv4Forwarding` | bool | `false` | 所有OSのIPv4 all/default forwardingを有効化。address/NAT/firewallは別 |

runtime pathは引用符付き文字列。Nix path・store内・colon・改行を拒否する。keyの内容は評価時には読まない。各fileはruntimeでBase64 decode後32 byteであることを検査する。対応するpublic/private key pairの用意は利用側。

標準optionで必要・関連する設定:

- 対象は現行sourceと同じ`networking.wireguard.interfaces.wg0`です。`ips`は利用側で指定し、`listenPort`は`mkDefault 51820`で通常上書きできます。client endpointは登録FQDNと有効なnative listenPortから導出します。外側NATも同じportへ合わせてください。
- `networking.wireguard.useNetworkd`: 共有既定false、trueは拒否。interface `type`は`"wireguard"`必須。`peers`は空必須（runtime同期が所有）。
- server private keyは標準`networking.wireguard.interfaces.wg0.privateKeyFile`へ引用符付きruntime絶対pathを指定します。共有moduleはmanifest生成前にpathを検査し、不正値・store path・path literal・colon・改行をthrowで拒否します。native `privateKey`はnull、`generatePrivateKeyFile`はfalse必須です。
- `interfaceNamespace` / `socketNamespace`: peer同期のnamespaceをnative設定から導出する（interfaceNamespace優先）。namespace指定時は`ip netns exec`を使う。
- `networking.firewall` / `networking.nat`: listener公開・NATを利用側で設定する。IPv4 forwardingは公開 `ipv4Forwarding` で選ぶ。DNS resolverも自動構成しない。[DNS](module-dns)を使う場合は登録用`wireguardAddress`とresolver listenerを別途設定する。
- 実行identity・capability・configアクセスは公開 `peerSync` / `clientConfigSync` を使う。account作成、key読取権限、secret producerの起動順・rotationの再起動metadataはconsumerで管理する。

## 設定例

[共通設定](Home)をimport済みのNixOSホストへ追加する例。server/clientのkeyは利用側のsecret管理でruntimeに供給済みとする。IP・外部interface名・hostnameは実環境へ変更する。

```nix
{ ... }:
{
  modules.public-services."vpn.example.org".wireguard-server = {
    enable = true;
    host = "vpn-host";
    serverPublicKeyFile = "/run/secrets/wg-server-public";
    clientDns = "1.1.1.1";
    ipv4Forwarding = true;
    # 信頼した既存運用ユーザーに同期・閲覧を許す場合:
    peerSync = { user = "operator"; group = "operators"; ambientCapabilities = [ "CAP_NET_ADMIN" ]; };
    clientConfigSync = { user = "operator"; group = "operators"; umask = "0007"; runtimeDirectoryMode = "0770"; fileMode = "0660"; };
    clients.phone = {
      address = "10.252.0.2";
      publicKeyFile = "/run/secrets/wg-phone-public";
      privateKeyFile = "/run/secrets/wg-phone-private";
    };
  };
  networking.hostName = "vpn-host";
  networking.wireguard.interfaces.wg0 = {
    privateKeyFile = "/run/secrets/wg-server-private";
    ips = [ "10.252.0.1/24" ];
    listenPort = 51820;
    # peers/privateKey/generatePrivateKeyFileは別途宣言しない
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

DNSで`vpn.example.org`をserverへ向け、必要なら上位routerでもUDP 51820を転送する。public keyもfileとして用意するが、private key・生成configの閲覧権限は厳格に管理する。secret管理のunit依存で、native `wireguard-wg0`・peer同期・config生成より先にfileを配置する。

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

- サービスごとのlocal deploymentは1件まで。FQDNは小文字の有効なDNS label。同一hostnameの有効な他サービスとvisibilityを一致させる。`private`はWireGuardの認証やfirewallの代替ではない。
- runtime peer同期は`wg syncconf`を使い、各client public keyと`AllowedIPs = <address>/32`を設定する。native peersと二重管理しない。server key生成・client pair配布・rotation・subnet内のIP管理は利用側で行う。
- 生成client設定は`Address = <address>/32`、指定DNS、server public key、endpoint、`AllowedIPs = 0.0.0.0/0`、`PersistentKeepalive = 25`。split tunnelやIPv6 full tunnelを設定する独自optionはない。IPv6 DNSが型/runtime検査を通っても、生成IPv4 routeだけで到達できるとは限らない。
- client configは全入力を検査してからfile単位でatomic交換する（全file一括transactionではない）。既定directoryは0700、configは0600。`clientConfigSync.fileMode` で信頼したgroupの読取/書込を選べます。削除したclientに対応する`*.conf`は削除するため、他用途のconfigを同じdirectoryへ置かない。
- peer同期は一時fileを0600で作って`wg syncconf`に渡し、失敗時も削除する。namespace名はruntimeで安全な文字に制限する。
- `wireguard-peer-sync.service`はnative interface serviceをrequires/after/partOfで参照し、native targetから起動する。`wireguard-client-config-sync.service`はmulti-user.targetから起動する独立oneshot。両方はroot/root・UMask0077が共有既定で、peer同期にはnetwork管理capabilityを与える。
- config生成unitは`ProtectSystem = strict`等で保護し、出力先をReadWritePathsに指定する。`/run/`配下ではRuntimeDirectoryを作る。非runtime保存先の親directory・mount・ownershipや実行identity変更は利用側で検証する。
- 同一pathのkey rotationはmetadataの変更にならないため自動再実行を保証しない。secret管理のrestartUnits/起動順をnative interfaceと両同期unitに合わせる。`wg-qr`の実行・閲覧権限も利用側。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/wireguard-server/default.nix): 全option、native設定とのassertion、metadata・wrapper・unit。
- [wireguard-runtime.py](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/wireguard-server/wireguard-runtime.py): runtime key検査、peer同期、client設定・QR生成。
- [test-wireguard-runtime.py](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/wireguard-server/test-wireguard-runtime.py): 不正入力・duplicate拒否、mode、古いconfig削除、namespace、失敗時一時file削除、QR。
- [server-dynamic.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/server-dynamic.nix): local/remote、native peers/useNetworkd/duplicate address拒否、unit評価。
- [public-services.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/public-services.nix): WireGuard hostnameのDNS/CNAME登録。

`tests/server-infra-options.nix` は公開identity・mode・capability・forwardingとremote登録の非干渉を検証します。runtimeテストは既定0600と明示0640/0660のatomic公開・不正mode拒否を確認します。評価やmock成功は実機のkey読取権限・ネットワーク動作を保証しません。
