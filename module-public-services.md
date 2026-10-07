# public-services

FQDNをキーに公開サービスを登録する共通APIです。DNS・CNAME・Traefikを同じnamespaceから導出します。scope: NixOS（local PaseoはHM）。別のホスト台帳は使いません。

[対象範囲](Home)を確認してください。

## Packageとバージョン

このmodule自体にpackageはありません。各サービスのpackage / OCI imageはそれぞれのページに記載しています。外部管理のcode-server / Sunshine / remote SSHは、そのbackendホストの管理・versionに従います。

## 設定項目

namespace: `modules.public-services."<FQDN>".<service>`。rootはattrs、既定 `{}`。

| 共通option | 型・既定値 | 説明 |
| --- | --- | --- |
| `enable` | bool、false | サービス登録を有効化 |
| `host` | null / 非空文字列、null | 現行実装の配置先`networking.hostName`。登録有効時に必須。同じregistryを配置先とgatewayへ読み込む |
| `deploy` | bool、通常true | `host`に一致するホストでlocal実装を有効化。falseならendpoint登録だけ。現行の共通既定はtrue |
| `private` | bool、通常false | 公開CNAMEから除外し、gatewayのHTTP/TCP allowlist対象。SSHは既定true |

DockerサービスのHTTP upstreamは現行server構成のcontainer名・portへ固定して導出します。`backendUrl`を公開するのはnative/guestのcode-server・Sunshine・Groupwareだけです。code-server / Sunshineは有効時、Groupwareはgateway有効時に到達可能なURLが必要です。local PaseoではHM側のproxy設定を使います。

| このmoduleで定義するservice固有option | 型・既定値 | 条件 |
| --- | --- | --- |
| `ssh.address` | null / 非空文字列、null | 有効時必須。local DNSのaddress |
| `ssh.user` | null / 非空文字列、null | [SSH client](module-ssh)有効時にFQDNのHost blockへ反映。ユーザー作成・権限付与はしない |
| `paseo.environmentFile` | null / runtime絶対path文字列、null | nullは各ユーザーの `~/paseo/daemon.env` |

対応: Forgejo、Immich、Karakeep、Vaultwarden、OpenCloud、MineOS、Jellyfin、Open WebUI、SearXNG、Mailserver、Groupware、WireGuard、Paseo、SSH、code-server、Sunshine。その他のoptionはsidebarのサービスページを参照してください。独自global enable aliasは追加しません（既存Paseo bridgeのみ維持）。

## 複数OSでの共通registry

物理ホスト・guestは同じnamespaceを読み込み、通常は`enable`と`host`だけで配置を決めます。
local判定は`enable && deploy && host == networking.hostName`です。
別ホストのrecordに`deploy = false`を付ける必要はありません。falseは管理外endpointの登録専用です。
`host`は実体が動くOS自身のhostnameで、SSH alias、親ホスト名、flakeのimage出力名ではありません。
保存先・runtime secret等のlocal必須値は所有OSだけで要求します。
Groupwareの暗黙Mailserver依存も同じhostを継承します。

## 設定例

共有moduleで実体を管理しないendpointを登録する例です。Traefik・DNS等は別途有効化します。
共有管理するguestならこの例の`deploy = false`を使わず、既定trueの同じregistryをguestとgatewayへ読み込ませます。guestのlocal必須入力も渡し、host一致で配置します。

```nix
{
  modules.public-services = {
    "code.example.org".code-server = {
      enable = true;
      host = "development";
      deploy = false;
      private = true;
      backendUrl = "http://10.88.0.10:4444";
    };
    "stream.example.org".sunshine = {
      enable = true;
      host = "desktop";
      deploy = false;
      private = true;
      backendUrl = "https://10.88.0.11:47990";
    };
    "ssh.example.org".ssh = {
      enable = true;
      host = "development";
      deploy = false;
      address = "10.88.0.10";
      user = "operator";
    };
    "vault.example.org".vaultwarden = {
      enable = true;
      host = "app-host";
      deploy = false;
    };
  };
}
```

### Dockerサービスをlocal配置する例

共有moduleをimport済みのNixOS設定です。VaultwardenがDockerとSwarmを依存として有効化するため、個別の`docker.enable`は不要です。例は単一Swarm managerの構成です。保存先のmount・所有権とruntime secretの復号・権限はconsumerで準備します。

```nix
{
  networking.hostName = "app-host";
  modules.swarm = {
    role = "manager";
    advertiseAddress = "10.250.0.2";
    networkSubnet = "10.251.0.0/24";
    networkGateway = "10.251.0.1";
  };
  modules.public-services."vault.example.org".vaultwarden = {
    enable = true;
    host = "app-host";
    dataDir = "/srv/vaultwarden";
    environmentFile = "/run/secrets/vaultwarden.env";
  };
}
```

このregistryをgatewayにも読み込めます。`host`が異なるgatewayではVaultwarden container・保存先・秘密を要求せず、`http://vaultwarden:80`をHTTP upstreamとして使用します。gatewayは同じSwarm overlayへ参加させ、[Traefik](module-traefik)・[DNS](module-dns)・[Cloudflare public CNAMEs](module-cloudflare-public-cnames)を別途有効化します。既存clusterのworkerへ配置する場合は[Swarm](module-swarm)のruntime join token設定を使い、managerを新設しないでください。別workerからreadinessを確認する構成ではmanagerの`readinessAddress`とport 2378の到達許可もconsumerで用意します。

image・volume layout等は[Vaultwarden](module-vaultwarden)および各Dockerサービスのページを参照してください。

## 設定の注意

- FQDNは小文字の有効なDNS label、各label最大63文字・全体最大253文字です。同じhostnameの有効なサービスは同じvisibilityである必要があります。
- 1 hostnameにつきHTTP backendは1つ。同じbackendUrlのpublic/private alias混在も拒否します。
- 既存unit/container名を保持するため、同じownerの同種localサービスは1件まで。remote登録は複数可です。OCIの固定DNS upstreamはhostごとには分かれず、同種を複数ownerへ置いてもFQDN別の接続先分離にはなりません。
- `deploy = false` はlocal依存・unit・保存先・秘密を要求しません。ただしgateway/DNSに必要なendpoint値は設定してください。
- privateは認証そのものではありません。Traefikでは `privateNetworks` が必須です。backendへ直接アクセスできる経路やUDPはconsumerで制限します。
- SSHの`deploy = true`は[OpenSSH](module-openssh)を有効にします。`user`はclient設定用で、server側のユーザー作成・権限付与は行いません。portの調整は標準SSH client / OpenSSH optionを使います。
- code-server / Sunshineの管理外endpoint登録だけなら`deploy = false`を明示します。SunshineのWeb UI登録は、ゲームstreamingの全port公開を意味しません。
- TLS証明書検証の例外は現行server-dotfilesと同じくSunshine upstreamだけに固定しています。`insecureSkipVerify`は公開optionではありません。code-serverなど他のHTTPS upstreamは検証を無効化しません。Sunshineは信頼するbackendネットワークでのみ使い、private経路・backendへの直接アクセスもconsumerで制限してください。
- local PaseoにはHMユーザーが正確に1名必要です。秘密pathはNixパスリテラルではなく文字列で指定します。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/public-services/default.nix)
- [lib.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/public-services/lib.nix)
