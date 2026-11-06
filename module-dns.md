# dns

公開service namespaceからdnsmasqのlocal hostsを生成します。private hostnameもlocal DNSに登録します。scope: NixOS。依存: 標準dnsmasq。

## Packageとバージョン

| package | バージョン |
| --- | --- |
| dnsmasq | 利用ホストのnixpkgsに依存 |

## 設定項目

| option | 型・既定値 | 内容 |
| --- | --- | --- |
| `modules.dns.enable` | bool、false | dnsmasqとhosts生成 |
| `modules.dns.listenAddresses` | 非空文字列のlist、`[ "127.0.0.1" ]` | dnsmasqのbind address。firewallは別途consumerが管理 |
| `modules.dns.ingressAddresses` | 非空文字列のlist、`[]` | 通常serviceのaddress。service登録がある場合は非空必須 |
| `modules.dns.wireguardAddress` | null / 非空文字列、null | WireGuard登録がある場合必須 |
| `modules.dns.headscaleAddress` | null / 非空文字列、null | Headscale登録がある場合必須。tailnetを通らず届くaddress（LAN等） |

SSH登録は `ssh.address`、WireGuardは `wireguardAddress`、Headscaleは `headscaleAddress`（Tailscale clientは制御サーバーへtunnelの外から接続するため1つだけ返す）、その他は `ingressAddresses` を使います。Forgejoの`sshAddresses`があるhostnameは、`ingressAddresses`のうちそのlistに含まれるaddressだけを返します（1つ以上の一致が必須）。listenerは公開入力 `modules.dns.listenAddresses` で指定します。共有既定はloopback listener、Cloudflare `1.1.1.1` / `1.0.0.1`、`bind-dynamic` / `localise-queries` / `no-resolv` / `domain-needed` / `bogus-priv` がtrueです。

## 設定例

```nix
{
  modules.public-services."code.example.org".code-server = {
    enable = true;
    host = "attofort";
    private = true;
    backendUrl = "http://10.250.0.1:4444"; # code-serverでは必須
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
- 通常serviceの登録には `ingressAddresses` が必要です。SSH/WireGuard/Headscaleだけの登録ならそれぞれ専用addressを使います。
- `private` はlocal DNSから除外する指定ではありません。アクセス制御はgateway/backendで行います。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/dns/default.nix)
