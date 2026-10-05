# cloudflare-ddns

consumerが指定したCloudflare A recordをpublic IPv4へ定期更新します。scope: NixOS。共通DNS同期scriptを使用します。

**公開状態:** 作業ツリーの新規module（本体未コミット）。[共通設定と対象範囲](Home)を参照してください。

## Packageとバージョン

| package | バージョン |
| --- | --- |
| Python 3 | 利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない） |
| `sync-dns.py` | このrepoのscript。独立したrelease versionなし |

```sh
nix eval --no-write-lock-file --raw --expr '(import /path/to/nixpkgs {}).python3.version'
```

## 設定項目

| `modules.cloudflare-ddns` のoption | 型・既定値 | 内容 |
| --- | --- | --- |
| `enable` | bool、false | 更新unit/timer |
| `environmentFile` | null / runtime絶対path文字列、null | 有効時必須、`CLOUDFLARE_API_TOKEN` / `CLOUDFLARE_ZONE_ID` |
| `records` | 非空文字列のlist、`[]` | 有効時は非空必須。consumer所有のA-record名 |
| `ttl` | 正整数、1 | 1はCloudflare automatic |
| `proxied` | bool、false | Cloudflare proxy |
| `comment` | 非空文字列、`"managed by attos cloudflare-ddns"` | ownership marker |

timerは標準 `systemd.timers.cloudflare-ddns.timerConfig` で調整可。共有既定: boot後2分、10分ごと、accuracy 1分、random delay 30秒、persistent true。

## 設定例

[共通設定](Home)のimport後、NixOS側へ追加します。

```nix
{
  modules.cloudflare-ddns = {
    enable = true;
    records = [ "example.org" ];
    environmentFile = "/run/secrets/cloudflare.env";
    ttl = 1;
    proxied = false;
  };
}
```

## 設定の注意

- envの内容はsecret管理で配置します。必要なzoneだけに権限を限定したAPI tokenを使用してください。
- IPv4 A record用です。AAAA/MX/SPF/DKIM/DMARC/逆引きは管理しません。
- 生成設定は `/etc/cloudflare/ddns.json`、oneshot serviceはDynamicUserで実行します。
- A/CNAMEのtype変換はCloudflare batch transactionを使い、失敗前に既存recordを削除しません。DNSの外部伝播自体はatomicではありません。
- 公開CNAMEの登録は別の [cloudflare-public-cnames](module-cloudflare-public-cnames)です。

## 実装

本体未公開のため、実装リンクは本体push後に有効になります。

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/cloudflare-ddns/default.nix)
