# headscale

Tailscale clientの制御サーバー（Headscale）を、公開service `modules.public-services."<FQDN>".headscale` として動かすNixOS専用module。Home Manager・Dockerの依存はなく、HMユーザーなしで使える。単独利用は `modules.headscale.enable = true`（localhost、`server_url`は`http://localhost:8080`）。共有importは[共通設定](Home)、hostname登録は[公開サービス](module-public-services)を参照。

## Packageとバージョン

- 標準 `services.headscale`（native systemd、`headscale` user、state `/var/lib/headscale`、SQLite）を使う。OCI image・独自取得versionはない。
- **利用ホストのnixpkgsに依存**。

## 設定項目

公開時は `modules.public-services."<FQDN>".headscale` 以下。「local」は `enable = true; deploy = true;` かつ `host` がそのOSの `networking.hostName` と一致するとき。

| 項目 | 型 | 既定値 | 用途・必須条件 |
| --- | --- | --- | --- |
| `enable` / `host` / `deploy` / `private` / `privateExtraNetworks` | 共通 | — | [公開サービス](module-public-services)と同じ。clientが外から接続するので通常は `private = false` |
| `backendUrl` | null / `http://<address>:<port>` | `null` | 有効時必須。Headscaleはこのaddress:portでlistenし、`127.x`以外ならfirewallをこの宛先だけ開ける |
| `baseDomain` | null / FQDN | `null` | local必須。MagicDNSのnode名（`<node>.<baseDomain>`）の親domain。制御hostname自身を含んではいけない |
| `nameservers` | 非空文字列のlist | `[]` | 公開registryの他の全hostnameを、tailnetのclientがsplit DNSで問い合わせるresolver。空ならsplit DNSを作らない |
| `ingressAddress` | null / 非空文字列 | `null` | 公開registryの他の全hostnameを、MagicDNSのextra record（client自身が解決）でこのaddressにする。SSH endpointは`ssh.address`。nullならrecordを作らない |
| `policy` | null / JSON値 | `null` | Headscaleのpolicy（ACL・`autoApprovers`等）。nullはpolicyなし（全通信許可、routeとexit nodeは手動承認） |

共有側が固定する値:

- `server_url = "https://<FQDN>"`、`listen_addr` は `backendUrl` のaddress:port。
- `dns.magic_dns`はupstream既定のtrue、`dns.override_local_dns = false`。`nameservers` 以外の名前は端末自身のDNSで引く。
- `metrics_listen_addr` は `127.0.0.1:9098`（upstream既定の9090はPrometheusと重なるため）。
- DERPはnixpkgs既定（Tailscale社の公開DERP map）、addressは100.64.0.0/10・fd7a:115c:a1e0::/48から登録順（sequential）。

## 名前解決の設計

- clientは制御サーバーへ**tunnelの外から**接続する。そのため制御hostnameはsplit DNSから外し、[DNS](module-dns)の `modules.dns.headscaleAddress`（登録時必須）の1つだけを内部DNSで返す。LANの端末はこのaddressで、外の端末は公開DNSのglobal addressで制御サーバーへ届く。ルーターがNATループバックに対応していなくても、LAN内外で同じURLのまま使える。
- `nameservers` のresolverをtailnetへ届ける（subnet routeとして広告する等）のはconsumer。dnsmasqの `localise-queries` は**受信interface**でaddressを選ぶため、tailnetから転送された問い合わせ（tailscale0から届く）には一致するaddressが無く、全ingress addressを返してしまう。公開registryの名前は `ingressAddress` のextra recordでclient自身に解決させ、split DNSはroutingと他の名前に使う。
- exit nodeを使う端末では、split DNS以外の名前をexit nodeのresolverで引くことがある。exit nodeのresolverが制御hostnameを内部addressで返すと、外にいる端末は制御サーバーへ届かない（data planeは動き続ける）。

## consumerが行うこと

- user作成・端末登録: `headscale users create <name>`、`headscale preauthkeys create --user <ID> --expiration 1h`。端末側は `tailscale login --login-server https://<FQDN> --auth-key <key>`（Android等はアプリで別serverを指定）。
- Tailscale client（標準 `services.tailscale`。route・exit nodeの広告は `extraSetFlags`）、firewall（`tailscale0` の許可、UDP 41641）、ルーターのport転送、private routeの許可範囲（`modules.traefik.privateNetworks` にtailnetのprefix）。

## 設定例

```nix
modules.public-services."headscale.example.org".headscale = {
  enable = true;
  host = "gateway";
  backendUrl = "http://127.0.0.1:8085";
  baseDomain = "tail.example.org";
  nameservers = [ "10.0.0.1" ];
  ingressAddress = "10.0.0.1";
  policy = {
    acls = [ { action = "accept"; src = [ "*" ]; dst = [ "*:*" ]; } ];
    autoApprovers = {
      routes."192.168.1.0/24" = [ "alice@" ];
      exitNode = [ "alice@" ];
    };
  };
};
modules.dns.headscaleAddress = "192.168.1.10";
```
