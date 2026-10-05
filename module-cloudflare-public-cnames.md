# cloudflare-public-cnames

有効かつ非privateな [公開サービス](module-public-services)からCloudflare CNAMEを同期します。scope: NixOS。DDNSと同じscriptを再利用します。

**公開状態:** 作業ツリーの新規module（本体未コミット）。[共通設定と対象範囲](Home)を参照してください。

## Packageとバージョン

| package | バージョン |
| --- | --- |
| Python 3 | 利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない） |
| `sync-dns.py` | `cloudflare-ddns` のrepo内script、独立したrelease versionなし |

## 設定項目

| `modules.cloudflare-public-cnames` のoption | 型・既定値 | 内容 |
| --- | --- | --- |
| `enable` | bool、false | 起動・設定変更時のCNAME同期 |
| `environmentFile` | null / runtime絶対path文字列、null | 有効時必須。API token / zone IDのenv |
| `target` | null / 非空文字列、null | 有効時必須。通常DDNS A recordのdomain |
| `ttl` | 正整数、1 | 1はautomatic |
| `proxied` | bool、false | Cloudflare proxy |
| `comment` | 非空文字列、`"managed by attos public services"` | stale削除のownership marker |

`records` optionはありません。namespaceから導出し、target自身とprivate hostnameを除外します。

## 設定例

[共通設定](Home)のimport後、NixOS側へ追加します。

```nix
{
  modules.public-services."vault.example.org".vaultwarden = {
    enable = true;
    deploy = false;
    backendUrl = "http://10.88.0.12:80";
  };
  modules.cloudflare-public-cnames = {
    enable = true;
    target = "example.org";
    environmentFile = "/run/secrets/cloudflare.env";
    # 旧recordを引き継ぐ場合は元のownership commentを指定
    comment = "managed by attos public services";
  };
}
```

## 設定の注意

- envには `CLOUDFLARE_API_TOKEN` / `CLOUDFLARE_ZONE_ID` が必要です。秘密の内容をNixへ書かないでください。
- stale削除は同じtarget・同じownership commentのCNAMEだけです。TXT/MX等は削除しません。
- target/commentを変更した際の旧record整理は自動引継ぎされません。既存recordのmarkerを確認し、consumerで整理してください。
- DDNSのような定期timerはありません。起動時・生成設定変更時に同期し、失敗時は5分後に再試行します。
- 生成設定は `/etc/cloudflare/public-cnames.json`。privateへの切替時はDNS伝播とbackendアクセス制御も確認してください。

## 実装

本体未公開のため、実装リンクは本体push後に有効になります。

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/cloudflare-public-cnames/default.nix)
