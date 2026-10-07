# dns

公開service namespaceからdnsmasqのlocal hostsを生成します。private hostnameもlocal DNSに登録します。scope: NixOS。依存: 標準dnsmasq。

[共通設定と対象範囲](Home)を参照してください。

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
| `modules.dns.listenAddresses` | 非空文字列のlist、`[ "127.0.0.1" ]` | dnsmasqのbind address。firewallは別途consumerが管理 |
| `modules.dns.ingressAddresses` | 非空文字列のlist、`[]` | 通常serviceのaddress。service登録がある場合は非空必須 |
| `modules.dns.wireguardAddress` | null / 非空文字列、null | WireGuard登録がある場合必須 |

SSH登録は `ssh.address`、WireGuardは `wireguardAddress`、その他は `ingressAddresses` を使います。listenerは公開入力 `modules.dns.listenAddresses` で指定します。共有既定はloopback listener、Cloudflare `1.1.1.1` / `1.0.0.1`、`bind-dynamic` / `localise-queries` / `no-resolv` / `domain-needed` / `bogus-priv` がtrueです。

## 設定例

[共通設定](Home)のimport後、NixOS側へ追加します。

```nix
{
  modules.public-services."code.example.org".code-server = {
    enable = true;
    host = "attofort";
    private = true;
  };
  modules.dns = {
    enable = true;
    ingressAddresses = [ "192.168.0.100" "10.250.0.1" ];
    listenAddresses = [ "127.0.0.1" "10.250.0.1" ];
  };
  # 必要なinterfaceにだけ53/TCP+UDPを許可
  networking.firewall.interfaces."wg0" = {
    allowedTCPPorts = [ 53 ];
    allowedUDPPorts = [ 53 ];
  };
}
```

## 設定の注意

- `/etc/dnsmasq-public-services` に生成します。serviceの登録変更でdnsmasqを再起動します。
- 通常serviceの登録には `ingressAddresses` が必要です。SSH/WireGuardだけの登録ならそれぞれ専用addressを使います。
- listenerとfirewallは利用側で設定します。外部へ再帰DNSを無制限に公開しないでください。
- `private` はlocal DNSから除外する指定ではありません。アクセス制御はgateway/backendで行います。
- 別のDNS daemonとの53番port競合、複数addressとquery interfaceの対応を確認してください。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/dns/default.nix)
