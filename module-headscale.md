# headscale

Tailscale clientの制御サーバー（Headscale）を、公開service `modules.public-services."<FQDN>".headscale` として動かすNixOS専用module。Home Manager・Dockerの依存はなく、HMユーザーなしで使える。単独利用は `modules.headscale.enable = true`（localhost、`server_url`は`http://localhost:8080`）。共有importは[共通設定](Home)、hostname登録は[公開サービス](module-public-services)を参照。

## Packageとバージョン

- 標準 `services.headscale`（native systemd、`headscale` user、state `/var/lib/headscale`、SQLite）を使う。OCI image・独自取得versionはない。
- **利用ホストのnixpkgsに依存**。

## 設定項目

公開時は `modules.public-services."<FQDN>".headscale` 以下。「local」は `enable = true; deploy = true;` かつ `host` がそのOSの `networking.hostName` と一致するとき。

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.headscale.baseDomain` | null or string matching the pattern [a-z0-9]([a-z0-9-]*[a-z0-9])?(\.[a-z0-9]([a-z0-9-]*[a-z0-9])?)+ | `null` | MagicDNS base domain for node names (&lt;node&gt;.&lt;baseDomain&gt;); required when deployed. It must not contain the control hostname. |
| `modules.headscale.enable` | boolean | `false` | Whether to enable Headscale coordination server for Tailscale clients. |
| `modules.headscale.hostname` | string matching the pattern [a-zA-Z0-9]([a-zA-Z0-9.-]*[a-zA-Z0-9])? | `"localhost"` | Hostname advertised by the standalone service; does not register DNS or a proxy route. |
| `modules.headscale.ingressAddress` | null or non-empty string | `null` | Address that tailnet clients get, as MagicDNS extra records, for every other modules.public-services hostname (SSH endpoints get their ssh.address); null publishes no records. The consumer routes it into the tailnet and serves the gateway there. |
| `modules.headscale.nameservers` | list of non-empty string | `[ ]` | Resolvers that tailnet clients use, as split DNS, for every other modules.public-services hostname; empty leaves those names to the client's own DNS. The consumer routes these addresses into the tailnet (for example as a subnet route) and answers there with addresses reachable through it. |
| `modules.headscale.policy` | null or JSON value | `null` | Headscale policy (ACLs, autoApprovers) written as a JSON file; null runs without a policy, which allows all traffic and leaves routes to manual approval. |
| `modules.public-services.<name>.headscale.backendUrl` | null or non-empty string | `null` | HTTP upstream reachable by the gateway, with an explicit port (for example http://10.250.0.2:3000); required when enabled. The owner publishes the service on this address and port. |
| `modules.public-services.<name>.headscale.baseDomain` | null or string matching the pattern [a-z0-9]([a-z0-9-]*[a-z0-9])?(\.[a-z0-9]([a-z0-9-]*[a-z0-9])?)+ | `null` | MagicDNS base domain for node names (&lt;node&gt;.&lt;baseDomain&gt;); required when deployed. It must not contain the control hostname. |
| `modules.public-services.<name>.headscale.deploy` | boolean | `true` | Deploy on the owner host when enabled. False explicitly registers an externally managed endpoint without creating local dependencies or units. |
| `modules.public-services.<name>.headscale.enable` | boolean | `false` | Whether to enable Headscale coordination server for Tailscale clients. |
| `modules.public-services.<name>.headscale.host` | null or non-empty string | `null` | Owner's networking.hostName, required when enabled. Every fleet configuration imports the same registry; only this host deploys the service. |
| `modules.public-services.<name>.headscale.ingressAddress` | null or non-empty string | `null` | Address that tailnet clients get, as MagicDNS extra records, for every other modules.public-services hostname (SSH endpoints get their ssh.address); null publishes no records. The consumer routes it into the tailnet and serves the gateway there. |
| `modules.public-services.<name>.headscale.nameservers` | list of non-empty string | `[ ]` | Resolvers that tailnet clients use, as split DNS, for every other modules.public-services hostname; empty leaves those names to the client's own DNS. The consumer routes these addresses into the tailnet (for example as a subnet route) and answers there with addresses reachable through it. |
| `modules.public-services.<name>.headscale.policy` | null or JSON value | `null` | Headscale policy (ACLs, autoApprovers) written as a JSON file; null runs without a policy, which allows all traffic and leaves routes to manual approval. |
| `modules.public-services.<name>.headscale.private` | boolean | `false` | Restrict this service's gateway HTTP/TCP routes to the configured private networks. The hostname is excluded from public CNAMEs only when every enabled service on it is private. |
| `modules.public-services.<name>.headscale.privateExtraNetworks` | list of non-empty string | `[ ]` | Additional source ranges admitted to this service's private HTTP gateway routes on top of modules.traefik.privateNetworks; requires private = true. Does not change TCP routes. |

<!-- attos-options:end -->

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
