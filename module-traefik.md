# traefik

[公開サービスAPI](module-public-services)からHTTP/HTTPSとMineOS/mailのTCP/UDP gatewayを生成します。scope: NixOS。依存: [Docker](module-docker)、[Swarm](module-swarm)。

[共通設定と対象範囲](Home)を参照してください。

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
| `publishedPortRanges` | null / range submoduleのlist、null | nullはlistenerごとの個別publish。明示listは順序を保持しDocker rangeへ変換 |
| `publishedPortRanges.*.start` | int 1–65535、必須 | host/container同一portの開始 |
| `publishedPortRanges.*.end` | int 1–65535、startと同じ | inclusive終了port |
| `publishedPortRanges.*.protocol` | enum tcp/udp、tcp | transport |
| `certificateDomains` | submodule list、`[]` | 明示的なwildcard等のcertificate要求。空ならhostname ruleから要求 |
| `certificateDomains.*.main` | 非空文字列、既定なし | certificate domain |
| `certificateDomains.*.sans` | 非空文字列のlist、`[]` | 追加domain / wildcard |

runtime pathには引用符付きの絶対文字列を使い、Nix path・store内・colon・改行は渡しません。HTTP upstreamはregistryから導出し、OCIサービスは内部DNS名・portが固定、native Groupware / code-server / Sunshineは到達可能な`backendUrl`を指定します。登録には共通の`enable`（既定false）、`host`（有効時必須）、`deploy`（既定true）、`private`（既定false）を使い、`enable && deploy && host == networking.hostName`のOSだけがlocal実体を作ります。gatewayは配備先にかかわらず有効な全登録を参照します。

Docker publicationは公開 `publishedPortRanges` で指定します。nullは80/443と登録TCP/UDP listenerを個別publishします。明示rangeは生成listenerの集合と正確に一致する必要があり、欠落・追加公開・重複・start>endを拒否します。host/containerのrangeは同一で、TCPはprotocol suffixなし、UDPは `/udp`、list順序を維持します。これはrouteやfirewallの別台帳ではなく、同じlistener集合のDocker表現だけを選ぶAPIです。Docker/Swarmのenable、mount・networkのsystemd起動順は必須のままです。

## 設定例

[共通設定](Home)のimport後、NixOS側へ追加します。

```nix
{
  modules.public-services."code.example.org".code-server = {
    enable = true;
    host = "development"; # backendを所有するOS
    deploy = false; # この例は管理外endpoint登録のみ
    private = true;
    backendUrl = "http://10.88.0.10:4444";
  };
  modules.traefik = {
    enable = true;
    dataDir = "/srv/traefik";
    environmentFile = "/run/secrets/cloudflare.env";
    privateNetworks = [ "10.252.0.0/24" ];
    certificateDomains = [ { main = "example.org"; sans = [ "*.example.org" ]; } ];
  };
  modules.swarm = {
    role = "manager";
    advertiseAddress = "10.250.0.1";
    networkSubnet = "10.251.0.0/24";
    networkGateway = "10.251.0.1";
  };
}
```

ACME連絡先を付ける場合は独自optionではなく、標準OCI `cmd`を通常代入します。既定のconfigFile引数も残します。

```nix
virtualisation.oci-containers.containers.traefik.cmd = [
  "--configFile=/etc/traefik/traefik.yml"
  "--certificatesresolvers.letsencrypt-wildcard.acme.email=operator@example.org"
];
```

Minecraft/mailが既定portで登録されている場合、旧Docker rangeを維持する公開入力の例:

```nix
modules.traefik.publishedPortRanges = [
  { start = 80; } { start = 443; }
  { start = 19132; end = 19137; protocol = "udp"; }
  { start = 25500; end = 25600; }
  { start = 25; } { start = 143; } { start = 465; }
  { start = 587; } { start = 993; } { start = 4190; }
];
```

`tests/server-infra-options.nix` はこのpublish引数の完全一致と不正rangeを評価します。route/backend/TCP/UDP生成は既存の公開serviceテストで確認します。

## 設定の注意

- static/dynamic設定を `/etc/traefik/{traefik,dynamic}.yml` に生成します。HTTPはHTTPSへredirect、証明書はCloudflare DNS-01です。
- runtime tokenを保護された `/run/traefik-acme/cloudflare.env` の `CF_DNS_API_TOKEN` に変換します。secretの配置・起動順はconsumerで設定します。
- 証明書stateは `${dataDir}/acme` です。既存 `acme-wildcard.json` を維持し、backupしてください。
- 80/443と登録されたmail/MineOS listenerのfirewallを開きます。backend・管理port・NAT・interface限定はconsumerの責務です。
- container自身の127.0.0.1はnative hostへの接続先ではありません。`backendUrl` をgatewayから到達できるaddressにしてください。
- 同じlistenerの複数backend/visibility、transport内port重複を拒否します。private MineOSは `udpPorts = []` が必要で、VPN-only UDP ingressはconsumerで管理します。
- privateはIP allowlistであって認証ではありません。upstream直通経路も閉じてください。
- Sunshineだけは自己署名Web UI用の内部transportに`insecureSkipVerify = true`を設定します。参照元の`sunshine-insecure`例外を維持するもので、共有実装のtransport名は登録FQDNです。公開registryに`insecureSkipVerify` optionはありません。他のHTTPS upstream（code-server / Groupware等）は証明書を検証します。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/traefik/default.nix)
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/traefik/nixos.nix)
- [public-services.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/public-services.nix): registry・TCP転送・Sunshine限定transport・通常OCI overrideの評価テスト。
- [参照元Traefik](https://forgejo.attodao.cc/AttODao/server-dotfiles/src/commit/492d18d88ec56135be1d9d5e9e50bd9e04d6b258/modules/features/services/traefik/nixos.nix): 固定した非秘密の旧設定。
