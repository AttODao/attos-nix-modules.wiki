# traefik

[公開サービスAPI](module-public-services)からHTTP/HTTPSとMineOS/mailのTCP/UDP gatewayを生成します。scope: NixOS。依存: [Docker](module-docker)、[Swarm](module-swarm)。

**公開状態:** 作業ツリーの新規module（本体未コミット）。[共通設定と対象範囲](Home)を参照してください。

## Packageとバージョン

| image | 既定tag・バージョン |
| --- | --- |
| `traefik:v3.7.13` | Traefik 3.7.13、version tag（digest固定ではない） |

```sh
nix eval --no-write-lock-file --raw '/path/to/dotfiles#nixosConfigurations.HOST.config.virtualisation.oci-containers.containers.traefik.image'
```

## 設定項目

| `modules.traefik` のoption | 型・既定値 | 内容 |
| --- | --- | --- |
| `enable` | bool、false | gateway |
| `dataDir` | null / runtime絶対path文字列、null | 有効時必須。`acme/`を含むroot |
| `environmentFile` | null / runtime絶対path文字列、null | 有効時必須。`CLOUDFLARE_API_TOKEN` |
| `privateNetworks` | 非空文字列のlist、`[]` | private HTTP/TCP routeがあれば非空必須、CIDR allowlist |
| `certificateDomains` | submodule list、`[]` | 明示的なwildcard等のcertificate要求。空ならhostname ruleから要求 |
| `certificateDomains.*.main` | 非空文字列、既定なし | certificate domain |
| `certificateDomains.*.sans` | 非空文字列のlist、`[]` | 追加domain / wildcard |
| `acmeEmail` | null / 非空文字列、null | ACME連絡先 |

imageは標準 `virtualisation.oci-containers.containers.traefik.image`（mkDefault）で変更できます。upstreamはサービスの `backendUrl` です。

## 設定例

[共通設定](Home)のimport後、NixOS側へ追加します。

```nix
{
  modules.public-services."code.example.org".code-server = {
    enable = true;
    private = true;
    backendUrl = "http://10.88.0.10:4444";
  };
  modules.traefik = {
    enable = true;
    dataDir = "/srv/traefik";
    environmentFile = "/run/secrets/cloudflare.env";
    privateNetworks = [ "10.252.0.0/24" ];
    certificateDomains = [ { main = "example.org"; sans = [ "*.example.org" ]; } ];
    acmeEmail = "operator@example.org";
  };
  modules.swarm = {
    role = "manager";
    advertiseAddress = "10.250.0.1";
    networkSubnet = "10.251.0.0/24";
    networkGateway = "10.251.0.1";
  };
}
```

## 設定の注意

- static/dynamic設定を `/etc/traefik/{traefik,dynamic}.yml` に生成します。HTTPはHTTPSへredirect、証明書はCloudflare DNS-01です。
- runtime tokenを保護された `/run/traefik-acme/cloudflare.env` の `CF_DNS_API_TOKEN` に変換します。secretの配置・起動順はconsumerで設定します。
- 証明書stateは `${dataDir}/acme` です。既存 `acme-wildcard.json` を維持し、backupしてください。
- 80/443と登録されたmail/MineOS listenerのfirewallを開きます。backend・管理port・NAT・interface限定はconsumerの責務です。
- container自身の127.0.0.1はnative hostへの接続先ではありません。`backendUrl` をgatewayから到達できるaddressにしてください。
- 同じlistenerの複数backend/visibility、transport内port重複を拒否します。private MineOSは `udpPorts = []` が必要で、VPN-only UDP ingressはconsumerで管理します。
- privateはIP allowlistであって認証ではありません。upstream直通経路も閉じてください。

## 実装

本体未公開のため、実装リンクは本体push後に有効になります。

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/traefik/default.nix)
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/traefik/nixos.nix)
