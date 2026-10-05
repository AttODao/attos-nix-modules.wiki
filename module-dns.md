# dns

公開service namespaceからdnsmasqのlocal hostsを生成します。private hostnameもlocal DNSに登録します。scope: NixOS。依存: 標準dnsmasq。

**公開状態:** 作業ツリーの新規module（本体未コミット）。[共通設定と対象範囲](Home)を参照してください。

## Packageとバージョン

| package | バージョン |
| --- | --- |
| dnsmasq | 利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない） |

```sh
nix eval --no-write-lock-file --raw --expr '(import /path/to/nixpkgs {}).dnsmasq.version'
```

利用ホストと同じnixpkgs source・config・overlayを使ってください。

## 設定項目

| option | 型・既定値 | 内容 |
| --- | --- | --- |
| `modules.dns.enable` | bool、false | dnsmasqとhosts生成 |
| `modules.dns.ingressAddresses` | 非空文字列のlist、`[]` | 通常serviceのaddress。service登録がある場合は非空必須 |
| `modules.dns.wireguardAddress` | null / 非空文字列、null | WireGuard登録がある場合必須 |

SSH登録は `ssh.address`、WireGuardは `wireguardAddress`、その他は `ingressAddresses` を使います。listener/upstreamは標準 `services.dnsmasq.settings` で調整します。共有既定はloopback listener、Cloudflare `1.1.1.1` / `1.0.0.1`、`bind-dynamic` / `localise-queries` / `no-resolv` / `domain-needed` / `bogus-priv` がtrueです。

## 設定例

[共通設定](Home)のimport後、NixOS側へ追加します。

```nix
{
  modules.public-services."code.example.org".code-server = {
    enable = true;
    private = true;
    backendUrl = "http://10.88.0.10:4444";
  };
  modules.dns = {
    enable = true;
    ingressAddresses = [ "192.168.0.100" "10.250.0.1" ];
  };
  services.dnsmasq.settings.listen-address = [ "127.0.0.1" "10.250.0.1" ];
  # 必要なinterfaceにだけ53/TCP+UDPを許可
  networking.firewall.interfaces."wg0" = {
    allowedTCPPorts = [ 53 ];
    allowedUDPPorts = [ 53 ];
  };
}
```

## 設定の注意

- `/etc/dnsmasq-public-services` に生成します。serviceの登録変更でdnsmasqを再起動します。
- hostname登録があれば、SSH/WireGuardのみの場合でも現実装は `ingressAddresses` の非空指定を要求します。
- listenerとfirewallは利用側で設定します。外部へ再帰DNSを無制限に公開しないでください。
- `private` はlocal DNSから除外する指定ではありません。アクセス制御はgateway/backendで行います。
- 別のDNS daemonとの53番port競合、複数addressとquery interfaceの対応を確認してください。

## 実装

本体未公開のため、実装リンクは本体push後に有効になります。

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/dns/default.nix)
