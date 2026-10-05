# public-services

FQDNをキーに公開サービスを登録する共通APIです。DNS・CNAME・Traefikを同じnamespaceから導出します。scope: NixOS（local PaseoはHM）。別のホスト台帳は使いません。

**公開状態:** 作業ツリーの新規module（本体未コミット）。[対象範囲](Home)を確認してください。

## Packageとバージョン

このmodule自体にpackageはありません。各サービスのpackage / OCI imageはそれぞれのページに記載しています。外部管理のcode-server / Sunshine / remote SSHは、そのbackendホストの管理・versionに従います。

## 設定項目

namespace: `modules.public-services."<FQDN>".<service>`。rootはattrs、既定 `{}`。

| 共通option | 型・既定値 | 説明 |
| --- | --- | --- |
| `enable` | bool、false | サービス登録を有効化 |
| `deploy` | bool、通常true | local実装を有効化。falseならremote登録だけ。SSH / code-server / Sunshineは既定false |
| `private` | bool、通常false | 公開CNAMEから除外し、gatewayのHTTP/TCP allowlist対象。SSHは既定true |
| `backendUrl` | HTTP(S)の非空文字列、サービスごとの既定値 | gatewayから到達できるHTTP upstream。code-server / Sunshineはnullが既定、有効時必須 |

HTTP backendを持たないサービスに共通 `backendUrl` はありません。Groupwareの `backendUrl` はgateway有効時必須。local Paseoでは通常HM側のproxy設定を使います。

| このmoduleで定義するservice固有option | 型・既定値 | 条件 |
| --- | --- | --- |
| `ssh.address` | null / 非空文字列、null | 有効時必須。local DNSのaddress |
| `ssh.user` | null / 非空文字列、null | client用metadata。ユーザー作成・権限付与はしない |
| `ssh.port` | port、22 | client用metadata。sshd portは別設定 |
| `paseo.environmentFile` | null / runtime絶対path文字列、null | nullは各ユーザーの `~/paseo/daemon.env` |
| `code-server.insecureSkipVerify` / `sunshine.insecureSkipVerify` | bool、false | HTTPS upstreamの証明書検証を明示的に無効化 |

対応: Forgejo、Immich、Karakeep、Vaultwarden、OpenCloud、MineOS、Jellyfin、Open WebUI、SearXNG、Mailserver、Groupware、WireGuard、Paseo、SSH、code-server、Sunshine。その他のoptionはsidebarのサービスページを参照してください。独自global enable aliasは追加しません（既存Paseo bridgeのみ維持）。

## 設定例

remote guestの登録だけを行う例です。Traefik・DNS等は別途有効化します。

```nix
{
  modules.public-services = {
    "code.example.org".code-server = {
      enable = true;
      private = true;
      backendUrl = "http://10.88.0.10:4444";
    };
    "stream.example.org".sunshine = {
      enable = true;
      private = true;
      backendUrl = "https://10.88.0.11:47990";
      # 自己署名証明書をどうしても使う場合だけ指定
      insecureSkipVerify = true;
    };
    "ssh.example.org".ssh = {
      enable = true;
      address = "10.88.0.10";
      user = "operator";
      port = 2222;
    };
    "vault.example.org".vaultwarden = {
      enable = true;
      deploy = false;
      backendUrl = "http://10.88.0.12:80";
    };
  };
}
```

local Vaultwarden等の例は各ページ、gatewayは [Traefik](module-traefik)、DNSは [DNS](module-dns)、CNAMEは [Cloudflare public CNAMEs](module-cloudflare-public-cnames)を参照してください。

## 設定の注意

- FQDNは小文字の有効なDNS label、各label最大63文字・全体最大253文字です。同じhostnameの有効なサービスは同じvisibilityである必要があります。
- 1 hostnameにつきHTTP backendは1つ。同じbackendUrlのpublic/private alias混在も拒否します。
- 既存unit/container名を保持するため、同じserviceのlocal deploymentは1件まで。remote登録は複数可です。
- `deploy = false` はlocal依存・unit・保存先・秘密を要求しません。ただしgateway/DNSに必要なendpoint値は設定してください。
- privateは認証そのものではありません。Traefikでは `privateNetworks` が必須です。backendへ直接アクセスできる経路やUDPはconsumerで制限します。
- SSHの `deploy = true` は [OpenSSH](module-openssh)を有効にするだけで、`port` / `user` でserver設定を変更しません。
- code-server / Sunshineは `deploy = false` を維持します。guestのenable・データ・認証を変更しません。SunshineのWeb UI登録は、ゲームstreamingの全port公開を意味しません。
- local PaseoにはHMユーザーが正確に1名必要です。秘密pathはNixパスリテラルではなく文字列で指定します。

## 実装

本体未公開のため、以下のリンクは実装push後に有効になります。

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/public-services/default.nix)
- [lib.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/public-services/lib.nix)
