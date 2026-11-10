# cloudflare-ddns

consumerが指定したCloudflare A recordをpublic IPv4へ定期更新します。scope: NixOS。nixpkgs標準の`services.cloudflare-ddns`（favonia）へ渡します。

## Packageとバージョン

| package | バージョン |
| --- | --- |
| `pkgs.cloudflare-ddns`（favonia） | 利用ホストのnixpkgsに依存 |

## 設定項目

| `modules.cloudflare-ddns` のoption | 型・既定値 | 内容 |
| --- | --- | --- |
| `enable` | bool、false | 標準`services.cloudflare-ddns`を有効化 |
| `environmentFile` | null / runtime絶対path文字列、null | 有効時必須、`CLOUDFLARE_API_TOKEN=...`を含むenv |
| `records` | 非空文字列のlist、`[]` | 有効時は非空必須。consumer所有のA-record名 |
| `comment` | 非空文字列、`"managed by attos cloudflare-ddns"` | recordへ書くcomment |

`comment`は標準`services.cloudflare-ddns.recordComment`へ`mkDefault`で渡します。`provider.ipv6`は`mkDefault "none"`でAAAAを管理しません。TTL（既定1＝automatic）・proxy（既定`"false"`）・IP取得元（既定`cloudflare.trace`）・更新間隔（既定`@every 5m`）などは標準`services.cloudflare-ddns.*`で調整します。

## 設定例

```nix
{
  modules.cloudflare-ddns = {
    enable = true;
    records = [ "example.org" ];
    environmentFile = "/run/secrets/cloudflare.env";
  };
}
```

## 設定の注意

- IPv4 A record用です。AAAA/MX/SPF/DKIM/DMARC/逆引きは管理しません。
- zoneはAPI tokenから解決するため、`CLOUDFLARE_ZONE_ID`は不要です（[cloudflare-public-cnames](module-cloudflare-public-cnames)と同じenvを共有してもかまいません）。tokenは対象zoneのDNS編集権限が必要です。
- 常駐serviceで、標準の`cloudflare-ddns` system userで動きます。env fileはsystemdが読み込みます。
- 同名のCNAMEがある場合、A recordへの自動置換はしません。先にCNAMEを削除してください。
- 公開CNAMEの登録は別の [cloudflare-public-cnames](module-cloudflare-public-cnames)です。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/cloudflare-ddns/default.nix)
