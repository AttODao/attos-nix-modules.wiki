# cloudflare-public-cnames

有効かつ非privateなサービスを1つ以上持つ [公開サービス](module-public-services)からCloudflare CNAMEを同期します。scope: NixOS。

## Packageとバージョン

| package | バージョン |
| --- | --- |
| `attopkgs.cloudflare-cnames` | repo内のGo program（標準libraryのみ、利用ホストのGoでbuild時だけcompile）。独立したrelease versionなし |

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.cloudflare-public-cnames.comment` | non-empty string | `"managed by attos public services"` | Ownership marker used for stale record deletion. Supply the old managed comment when migrating existing records. |
| `modules.cloudflare-public-cnames.enable` | boolean | `false` | Whether to enable shared Cloudflare CNAME synchronization from public-services. |
| `modules.cloudflare-public-cnames.environmentFile` | null or string | `null` | Runtime file containing CLOUDFLARE_API_TOKEN and CLOUDFLARE_ZONE_ID. |
| `modules.cloudflare-public-cnames.proxied` | boolean | `false` | Whether Cloudflare proxies declared CNAME records. |
| `modules.cloudflare-public-cnames.target` | null or non-empty string | `null` | Consumer-owned CNAME target (normally the DDNS A-record domain). |
| `modules.cloudflare-public-cnames.ttl` | positive integer, meaning &gt;0 | `1` | Cloudflare TTL; 1 means automatic. |

<!-- attos-options:end -->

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
