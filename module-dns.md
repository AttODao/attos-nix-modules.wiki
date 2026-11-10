# dns

公開service namespaceからdnsmasqのlocal hostsを生成します。private hostnameもlocal DNSに登録します。scope: NixOS。依存: 標準dnsmasq。

## Packageとバージョン

| package | バージョン |
| --- | --- |
| dnsmasq | 利用ホストのnixpkgsに依存 |

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.dns.enable` | boolean | `false` | Whether to enable shared dnsmasq records generated from public-services. |
| `modules.dns.headscaleAddress` | null or non-empty string | `null` | Local DNS address for the Headscale control hostname, reachable directly by local clients without the tailnet; required when it is registered. |
| `modules.dns.ingressAddresses` | list of non-empty string | `[ ]` | Gateway addresses returned for every registered hostname other than SSH endpoints (their ssh.address) and the Headscale control hostname (headscaleAddress); required when such hostnames exist. A Forgejo hostname with sshAddresses gets only the addresses also listed there. |
| `modules.dns.listenAddresses` | list of non-empty string | `[ "127.0.0.1" ]` | dnsmasq listen addresses. The consumer opens port 53 in its own firewall. |

<!-- attos-options:end -->

SSH登録は `ssh.address`、Headscaleは `headscaleAddress`（Tailscale clientは制御サーバーへtunnelの外から接続するため1つだけ返す）、その他は `ingressAddresses` を使います。Forgejoの`sshAddresses`があるhostnameは、`ingressAddresses`のうちそのlistに含まれるaddressだけを返します（1つ以上の一致が必須）。listenerは公開入力 `modules.dns.listenAddresses` で指定します。共有既定はloopback listener、Cloudflare `1.1.1.1` / `1.0.0.1`、`bind-dynamic` / `localise-queries` / `no-resolv` / `domain-needed` / `bogus-priv` がtrueです。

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
- 通常serviceの登録には `ingressAddresses` が必要です。SSH/Headscaleだけの登録ならそれぞれ専用addressを使います。
- `private` はlocal DNSから除外する指定ではありません。アクセス制御はgateway/backendで行います。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/dns/default.nix)
