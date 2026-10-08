# mineos

単独利用は `modules.mineos.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gateway/Swarmを不要にします（localhost既定: 3002）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN/Swarm連携説明は公開record経由の場合です。

MineOSのAPI・Web UIをDockerコンテナで動かし、Minecraft serverの保存先と公開endpointを構成するNixOS専用module。Home Manager設定はなく、HMユーザーなしで使える。local有効化で[Docker](module-docker)・[Swarm](module-swarm)を自動有効化するが、Swarmのrole・network入力は利用側で必須。HTTPとゲームportのgateway公開には別途[Traefik](module-traefik)を使う。共有importは[共通設定](Home)、登録規則は[公開サービス](module-public-services)を参照。

## Packageとバージョン

| コンテナ | 実装のOCI image | 固定状態 |
| --- | --- | --- |
| `mineos-api` | `ghcr.io/freeman412/mineos-api:latest` | 未固定（floating tag、digestなし） |
| `mineos-web` | `ghcr.io/freeman412/mineos-web:latest` | 未固定（floating tag、digestなし） |

両方`pull = "always"`を共有既定にする。imageは標準OCI optionで上書き可能。Minecraft本体・各profileのversionは共有moduleで固定しない。

Docker・systemd等のhost packageは **利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）**。このサービス用の`attopkgs`はない。執筆時のホスト`<nixpkgs>`のDocker参考値は`29.8.1`（`nix-instantiate --eval --strict --expr '(import <nixpkgs> {}).docker.version'`）。gatewayのTraefik imageは[Traefik](module-traefik)を参照。

## 設定項目

ローカル配備は`enable && deploy && host == networking.hostName`のときだけです。別hostの登録や`deploy = false`では保存先・secret・ローカル依存を要求しません。各OSは同じ登録をimportし、通常は`deploy = true`のまま所有hostを選びます。`false`は管理外backendの登録用です。HTTP経路は内部の`http://web:3000`で固定され、任意endpoint用の独自optionはありません。gatewayから同じ`traefik` overlay上のbackendに到達できる構成が前提です。
同種OCIサービスの内部名は共通なので、FQDNごとに別hostのbackendを分離する仕組みではありません。

すべて`modules.public-services."<FQDN>".mineos`以下。globalな`modules.mineos.enable`はない。「local」は前述の配備条件を満たすとき。

| 項目 | 型 | 既定値 | 用途・必須条件 |
| --- | --- | --- | --- |
| `enable` | bool | `false` | 登録・有効化 |
| `deploy` | bool | `true` | 所有hostに配備（既定true）。`false`は登録のみ |
| `private` | bool | `false` | 公開CNAMEから除外。gateway HTTP/TCP allowlist。UDPは保護できない |
| `host` | null またはnonEmptyStr | `null` | 有効時必須。配備所有者の`networking.hostName` |
| `dataDir` | null または runtime絶対パス文字列 | `null` | local必須。data・archives・backups・imports・profiles・serversのroot |
| `environmentFile` | null または runtime絶対パス文字列 | `null` | local必須。両コンテナで読むcredential等のenv file |
| `tcpPorts` | portのlist | 25500–25600（両端含む） | gateway Minecraft TCP listener |
| `udpPorts` | portのlist | 19132–19137（両端含む） | gateway Bedrock UDP listener。private時は`[]`必須 |
| `uid` | null または unsigned int | `null` | local必須。MineOSが管理するserver fileのowner UID |
| `gid` | null または unsigned int | `null` | local必須。同GID |

runtime pathはNix pathではなく引用符付き絶対文字列。store内・colon・改行を拒否する。型は無効時にも検査される。

関連標準optionは`virtualisation.oci-containers.containers.{mineos-api,mineos-web}`の`image`・`environmentFiles`・`environment`・`volumes`・`networks`・`extraOptions`・`autoRemoveOnStop`等（フィールドごとの`mkDefault`、通常代入で置換可能）、`virtualisation.docker`、`systemd.services.{docker-mineos-api,docker-mineos-web}`、`networking.firewall`。APIへの必須`dependsOn`・依存enable・unit順序/mount要件は保持する。

特にportを変える場合、標準OCI `environment`の`mineos-api.MC_PORT_RANGE` / `BEDROCK_PORT_RANGE`と`mineos-web.PUBLIC_MC_PORT_RANGE`を`tcpPorts` / `udpPorts`に合わせる。公開port listを変更してもbackend割当範囲は自動変更されない。`Host__OwnerUid` / `Host__OwnerGid`、CORS origin、Web origin等は共有`mkDefault`で通常上書きできる。

## 設定例

[共通設定](Home)のimport済みホストで、Swarm managerとgatewayを同時に構成する例。**[Swarm](module-swarm)の設定が前提**で、例はmanagerの必須入力をすべて含む。実際のhost IP・network・UID/GID・runtime secret pathへ置き換える。

```nix
{ ... }:
{
  networking.hostName = "server"; # hostと一致させる
  modules.swarm = {
    role = "manager";
    advertiseAddress = "10.250.0.1";
    networkSubnet = "10.251.0.0/24";
    networkGateway = "10.251.0.1";
  };
  modules.public-services."mine.example.org".mineos = {
    enable = true;
    host = "server";
    dataDir = "/srv/minecraft";
    environmentFile = "/run/secrets/mineos.env";
    uid = 1500;
    gid = 1501;
    tcpPorts = [ 25565 ];
    udpPorts = [ 19132 ];
  };
  virtualisation.oci-containers.containers = {
    mineos-api.environment = {
      MC_PORT_RANGE = "25565-25565";
      BEDROCK_PORT_RANGE = "19132-19132";
    };
    mineos-web.environment.PUBLIC_MC_PORT_RANGE = "25565-25565";
  };
  modules.traefik = {
    enable = true;
    dataDir = "/srv/traefik";
    environmentFile = "/run/secrets/cloudflare.env";
    certificateDomains = [
      { main = "example.org"; sans = [ "*.example.org" ]; }
    ];
  };
}
```

`mineos.env`は採用imageの認証要件に従って利用側のsecret管理で供給する（共有moduleはcredential変数名や内容を検査・生成しない）。`cloudflare.env`にはTraefik用`CLOUDFLARE_API_TOKEN`をruntimeで用意する。両fileの起動前供給・権限、保存先のmount/ownership、DNS、Swarm内部portのLAN-only許可は利用側。Docker/Swarm enableは依存で有効になるので二重指定は不要。

remote登録だけなら:

```nix
modules.public-services."mine.example.org".mineos = {
  enable = true;
  host = "app-node";
  deploy = false;
  tcpPorts = [ 25565 ];
  udpPorts = [ 19132 ];
};
```

この例は登録のみであり、所有host側の起動とoverlay経路は別途構成する。private運用では`private = true; udpPorts = [ ];`にしてgatewayの`modules.traefik.privateNetworks`を指定し、必要なUDP ingressは利用側でVPN専用にする。

## 設定の注意

- サービスごとのlocal deploymentは各所有hostで1件まで。FQDNは小文字の有効なDNS label。同一hostnameの他サービスともvisibilityを一致させる。HTTP backendは1 hostnameにつき1件、同じbackendのpublic/private alias混在は不可。
- gatewayはWeb UIへ`http://web:3000`、ゲームのTCP/UDPへ`api:<port>`で接続する。これらは`traefik` overlay内の固定network aliasで、登録だけでは到達性を作らない。
- Traefikは同じゲームlistenerへのbackend・port list・visibility不一致やlistener衝突を拒否する。HTTP/TCP allowlistでUDPを制限できない。local MineOSだけではgateway/firewallを自動有効化しない。
- rootと各subdirectoryはtmpfilesで0755 root/rootとして作成する。UID/GIDはfile管理用API envへ渡す値で、NixOSユーザー作成や保存先の再帰chownではない。既存データの権限を確認する。
- APIは`<dataDir>:/var/games/minecraft`、`<dataDir>/data:/app/data`をmountし、SQLiteを`/app/data/mineos.db`に保存する。archives・backups・imports・profiles・serversのレイアウトを維持する。
- **APIには`/var/run/docker.sock`をmountする。Docker socketへのアクセスはhost root相当**。Web UIの認証・公開範囲・imageの信頼性を確認する。
- API portは5078、Web UIは3000。WebからAPIへ`http://api:5078`で接続し、起動依存も保持する。両unitにdataDir/env fileの`RequiresMountsFor`とoverlay待機を設定する。
- APIのshutdown timeoutは600秒、unitの共有既定stop timeoutは10分。`autoRemoveOnStop = false`、restart policyは`unless-stopped`。`:latest`は常時pullし、Docker共有activationで稼働中の該当unitのみtry-restartする。浮動image更新によるstate変更・rollbackは利用側で検証する。
- 依存enableに通常代入のfalseを指定すると競合する。利用側のsecret管理、stateVersion、network/firewall、既存serverの移行は共有moduleでは行わない。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/mineos/default.nix): 公開option、依存、OCI image/env/mount、tmpfiles・unit設定。
- [public-apps.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/public-apps.nix): local/remote、必須入力、保存先・UID/GID・origin・標準override。
- [public-services.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/public-services.nix): Minecraft TCP/UDP転送・private UDP拒否。

このディレクトリには独立runtime script/testはない。評価成功はimageのビルド・実機起動・consumer移行の保証ではなく、これらは別作業。
