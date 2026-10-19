# traefik

[公開サービスAPI](module-public-services)からHTTP/HTTPSと、MCSManager game port（TCP/UDP）・mail（TCP）・Forgejo SSH（TCP 22）のgatewayを生成します。scope: NixOS。標準`services.traefik`（native systemd service）を使い、Dockerは不要です。

## Packageとバージョン

| package | バージョン |
| --- | --- |
| `services.traefik.package`（既定`pkgs.traefik`） | 利用ホストのnixpkgsに追従 |

## 設定項目

| `modules.traefik` のoption | 型・既定値 | 内容 |
| --- | --- | --- |
| `enable` | bool、false | gateway |
| `environmentFile` | null / runtime絶対path文字列、null | 有効時必須。`CLOUDFLARE_API_TOKEN` |
| `privateNetworks` | 非空文字列のlist、`[]` | private HTTP/TCP routeがあれば非空必須、CIDR allowlist |
| `certificateDomains` | submodule list、`[]` | 明示的なwildcard等のcertificate要求。空ならhostname ruleから要求 |
| `certificateDomains.*.main` | 非空文字列、既定なし | certificate domain |
| `certificateDomains.*.sans` | 非空文字列のlist、`[]` | 追加domain / wildcard |

runtime pathには引用符付きの絶対文字列を使い、Nix path・store内・colon・改行は渡しません。HTTP upstreamは各登録の`backendUrl`です。Docker・nativeのHTTPサービス（Forgejo・Immich・Vaultwarden・OpenCloud・Jellyfin・SearXNG等）は有効時に`http://<address>:<port>`形式の`backendUrl`が必須で、所有OSはそのaddress/portでlisten（Dockerはcontainerをpublish）します。native Groupware / code-server / Sunshine / MCSManagerも到達可能な`backendUrl`を指定します（MCSManagerは`daemonBackendUrl`・game用`backendAddress`も）。登録には共通の`enable`（既定false）、`host`（有効時必須）、`deploy`（既定true）、`private`（既定false）を使い、`enable && deploy && host == networking.hostName`のOSだけがlocal実体を作ります。gatewayは配備先にかかわらず有効な全登録を参照します。

Forgejo SSHはTCP 22で受け、Forgejoの`backendUrl`のaddressの2222へ転送します。`sshAddresses`を指定するとaddressごとにentrypointを作ってそのaddressだけでlistenし、`[]`なら全addressでlistenします。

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
    environmentFile = "/run/secrets/cloudflare.env";
    privateNetworks = [ "10.252.0.0/24" ];
    certificateDomains = [ { main = "example.org"; sans = [ "*.example.org" ]; } ];
  };
}
```

## 設定の注意

- static設定は`services.traefik.staticConfigFile`、dynamic設定は`/etc/traefik/dynamic.yml`（file provider、watch有効）に生成します。HTTPはHTTPSへredirect、証明書はCloudflare DNS-01です。
- unitは`traefik.service`です。`environmentFile`の`CLOUDFLARE_API_TOKEN`を、起動wrapper（`ExecStart`）が`CF_DNS_API_TOKEN`としてexportします。tokenはファイルへ書き出しません。
- 証明書stateは `${services.traefik.dataDir}/acme-wildcard.json`（既定`/var/lib/traefik`）です。再発行を避けるため既存ファイルを保持してください。
- 80/443と、address限定でない登録TCP/UDP listener（mail/MCSManager game/Forgejo SSH）のfirewallを全体で開きます。address限定listener（Forgejo `sshAddresses`）はそのdestination addressだけを許可し（nftablesは`extraInputRules`、iptablesは`extraCommands`）、同じportの他addressのhost listener（sshd等）を露出しません。address限定listenerのため`network-online.target`後に起動します。interfaceの作成が遅い場合の起動順は利用側で追加します。
- Traefikはhost上で動くため、`backendUrl`の127.0.0.1はgateway host自身です。別OSのbackendはgatewayから到達できるaddressを指定してください。backend側のfirewallは利用側で管理します。
- 同じlistenerの複数backend/visibility、transport内port重複を拒否します。MCSManagerの管理UIはprivate必須で`backendUrl`・`daemonBackendUrl`が必要です（`/daemon/`はprefixを保持してdaemonへ転送）。管理portをgame portとして公開できません。game TCP/UDP listenerは`private`に関係なくallowlistなしで公開され、VPN-only game ingressはconsumerで管理します。mail TCP listenerはmail登録の`private`に従います。
- privateはIP allowlistであって認証ではありません。
- Sunshineだけは自己署名Web UI用の内部transportに`insecureSkipVerify = true`を設定します。transport名は登録FQDNです。公開registryに`insecureSkipVerify` optionはありません。他のHTTPS upstream（code-server / Groupware等）は証明書を検証します。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/traefik/default.nix)
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/traefik/nixos.nix)
