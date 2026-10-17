# traefik

[公開サービスAPI](module-public-services)からHTTP/HTTPSと、MCSManager game port（TCP/UDP）・mail（TCP）・Forgejo SSH（TCP 22）のgatewayを生成します。scope: NixOS。依存: [Docker](module-docker)、[Swarm](module-swarm)。

## Packageとバージョン

| image | 既定tag・バージョン |
| --- | --- |
| `traefik:v3.7.13@sha256:24841fe2de7304c149343d877d2923b4c8800a38ba015dea9174c23b20e344a0` | Traefik 3.7.13、version tag＋digest固定 |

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
| `nativeBackendNetwork` | null / submodule、null | native backend接続用の専用local Docker bridge。Traefikへ固定IPv4を割り当てegressで優先。address・firewallはconsumer管理 |
| `nativeBackendNetwork.{name,interface}` | 文字列、`traefik-native` / `br-traefik` | Docker network名 / Linux bridge名（15文字以内） |
| `nativeBackendNetwork.{subnet,gateway,address}` | IPv4文字列、既定なし | CIDR、host側gateway、Traefikの固定address（gatewayと別、backend overlay名と重複不可） |

runtime pathには引用符付きの絶対文字列を使い、Nix path・store内・colon・改行は渡しません。HTTP upstreamはregistryから導出し、OCIサービスは既定で内部DNS名・port（`backendUrl`で明示可、`deploy = false`では必須）、native Groupware / code-server / Sunshine / MCSManagerは到達可能な`backendUrl`を指定します（MCSManagerは`daemonBackendUrl`・game用`backendAddress`も）。登録には共通の`enable`（既定false）、`host`（有効時必須）、`deploy`（既定true）、`private`（既定false）を使い、`enable && deploy && host == networking.hostName`のOSだけがlocal実体を作ります。gatewayは配備先にかかわらず有効な全登録を参照します。

Docker publicationは公開 `publishedPortRanges` で指定します。nullは80/443と登録TCP/UDP listenerを個別publishします。Forgejoの`sshAddresses`で指定したaddress限定listenerは常に`<address>:22:22`で個別publishし、rangeの対象外です。明示rangeはそれ以外の生成listenerの集合と正確に一致する必要があり、欠落・追加公開・重複・start>endを拒否します。host/containerのrangeは同一で、TCPはprotocol suffixなし、UDPは `/udp`、list順序を維持します。これはrouteやfirewallの別台帳ではなく、同じlistener集合のDocker表現だけを選ぶAPIです。Docker/Swarmのenable、mount・networkのsystemd起動順は必須のままです。

## 設定例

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

MCSManagerにgame port（TCP 25500–25600、UDP 19132–19137）、mailに既定`tcpPorts`を登録している場合に、Docker rangeでまとめてpublishする例:

```nix
modules.traefik.publishedPortRanges = [
  { start = 80; } { start = 443; }
  { start = 19132; end = 19137; protocol = "udp"; }
  { start = 25500; end = 25600; }
  { start = 25; } { start = 143; } { start = 465; }
  { start = 587; } { start = 993; } { start = 4190; }
];
```

## 設定の注意

- static/dynamic設定を `/etc/traefik/{traefik,dynamic}.yml` に生成します。HTTPはHTTPSへredirect、証明書はCloudflare DNS-01です。
- runtime tokenを保護された `/run/traefik-acme/cloudflare.env` の `CF_DNS_API_TOKEN` に変換します。
- 証明書stateは `${dataDir}/acme/acme-wildcard.json` です。再発行を避けるため既存ファイルを保持してください。
- 80/443と登録されたmail/MCSManager game/Forgejo SSH listenerのfirewallを開きます。address限定listener（Forgejo `sshAddresses`）はDockerがINPUT前にDNATするため全体許可を追加せず、同じportの他addressのhost listener（sshd等）を露出しません。
- container自身の127.0.0.1はnative hostへの接続先ではありません。`backendUrl` をgatewayから到達できるaddressにしてください。
- `nativeBackendNetwork`のbridgeは共有[Docker](module-docker)の`modules.docker.networks`で`docker-network-<name>.service`として作成し、既存bridgeのdriver・scope・bridge名・IPAM（subnet/gatewayの1件）を検査します。不一致は再作成せず失敗し、Traefik起動前にも再検査します。
- 同じlistenerの複数backend/visibility、transport内port重複を拒否します。MCSManagerの管理UIはprivate必須で`backendUrl`・`daemonBackendUrl`が必要です（`/daemon/`はprefixを保持してdaemonへ転送）。管理portをgame portとして公開できません。game TCP/UDP listenerは`private`に関係なくallowlistなしで公開され、VPN-only game ingressはconsumerで管理します。mail TCP listenerはmail登録の`private`に従います。
- privateはIP allowlistであって認証ではありません。
- Sunshineだけは自己署名Web UI用の内部transportに`insecureSkipVerify = true`を設定します。transport名は登録FQDNです。公開registryに`insecureSkipVerify` optionはありません。他のHTTPS upstream（code-server / Groupware等）は証明書を検証します。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/traefik/default.nix)
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/traefik/nixos.nix)
