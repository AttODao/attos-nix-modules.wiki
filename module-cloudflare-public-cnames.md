# cloudflare-public-cnames

有効かつ非privateなサービスを1つ以上持つ [公開サービス](module-public-services)からCloudflare CNAMEを同期します。scope: NixOS。

## Packageとバージョン

| package | バージョン |
| --- | --- |
| `attopkgs.cloudflare-cnames` | repo内のGo program（標準libraryのみ、利用ホストのGoでbuild時だけcompile）。独立したrelease versionなし |

## 設定項目

| `modules.cloudflare-public-cnames` のoption | 型・既定値 | 内容 |
| --- | --- | --- |
| `enable` | bool、false | 起動・設定変更時のCNAME同期 |
| `environmentFile` | null / runtime絶対path文字列、null | 有効時必須。API token / zone IDのenv |
| `target` | null / 非空文字列、null | 有効時必須。通常DDNS A recordのdomain |
| `ttl` | 正整数、1 | 1はautomatic |
| `proxied` | bool、false | Cloudflare proxy |
| `comment` | 非空文字列、`"managed by attos public services"` | stale削除のownership marker |

`records` optionはありません。namespaceから導出し、target自身と、有効なサービスがすべてprivateのhostnameを除外します。

## 設定例

```nix
{
  modules.public-services."vault.example.org".vaultwarden = {
    enable = true;
    host = "attofort";
    deploy = false;
    backendUrl = "http://10.0.0.2:8222"; # deploy=falseのHTTP endpointでは必須
  };
  modules.cloudflare-public-cnames = {
    enable = true;
    target = "example.org";
    environmentFile = "/run/secrets/cloudflare.env";
    # 既存recordを引き継ぐ場合はそのrecordのownership commentを指定
    comment = "managed by attos public services";
  };
}
```

## 設定の注意

- envには `CLOUDFLARE_API_TOKEN` / `CLOUDFLARE_ZONE_ID` が必要です。
- stale削除は同じtarget・同じownership commentのCNAMEだけです。TXT/MX等は削除しません。
- target/commentを変更した際の変更前record整理は自動引継ぎされません。既存recordのmarkerを確認し、consumerで整理してください。
- DDNSのような定期timerはありません。起動時・生成設定変更時に同期し、失敗時は5分後に再試行します。
- 生成設定は `/etc/cloudflare/public-cnames.json`。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/cloudflare-public-cnames/default.nix) / [cloudflare-cnames](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/cl/cloudflare-cnames/main.go)
