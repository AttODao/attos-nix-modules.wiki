# jellyfin

単独利用は `modules.jellyfin.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gatewayを不要にします（localhost既定: 8096）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN連携説明は公開record経由の場合です。

Jellyfinメディアサーバーを標準NixOS `services.jellyfin`（native systemd）で動かし、consumer所有の音楽・動画を公式imageと同じpathで見せます。NixOS scopeのみ、HMユーザー不要です。Dockerは使いません。自動有効化する依存moduleはありません。`mediaDirs`は[AttOTube](module-attotube)などの保存先を実pathのまま見せます。

## Packageとバージョン

| 対象 | sourceの既定値 | 固定状況 |
| --- | --- | --- |
| Jellyfin | 利用ホストのnixpkgsの`pkgs.jellyfin`（`services.jellyfin.package`） | 利用側のlockに従う |

既存のconfig・DBを作ったversionより古いJellyfinへ戻さないよう、nixpkgsの更新・固定時にversionを確認します。

## 設定項目

ローカル配備は`enable && deploy && host == networking.hostName`のときだけです。別hostの登録や`deploy = false`では保存先・secret・ローカル依存を要求しません。各OSは同じ登録をimportし、通常は`deploy = true`のまま所有hostを選びます。`false`は管理外backendの登録用です。有効な公開登録では`backendUrl = "http://<address>:8096"`が必須です。gatewayのHTTP upstreamで、portは既存server設定が待ち受ける8096以外を拒否します。listen addressはJellyfin自身の設定（`network.xml`）に従います。

すべて`modules.public-services."<FQDN>".jellyfin`に指定します。

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.jellyfin.dataDir` | null or string | `null` | Service root in the official image layout: cache, config, fonts, music and video directories (created when missing); required when deployed locally. |
| `modules.jellyfin.enable` | boolean | `false` | Whether to enable Jellyfin media server. |
| `modules.jellyfin.hostname` | string matching the pattern [a-zA-Z0-9]([a-zA-Z0-9.-]*[a-zA-Z0-9])? | `"localhost"` | Hostname advertised by the standalone service; does not register DNS or a proxy route. |
| `modules.jellyfin.mediaDirs` | list of string | `[ ]` | Media directories visible read-only at the same path inside the service (libraries then use the real host paths), each required to be mounted before the service starts. |
| `modules.public-services.<name>.jellyfin.backendUrl` | null or non-empty string | `null` | HTTP upstream reachable by the gateway, with an explicit port (for example http://10.250.0.2:3000); required when enabled. The owner publishes the service on this address and port. |
| `modules.public-services.<name>.jellyfin.dataDir` | null or string | `null` | Service root in the official image layout: cache, config, fonts, music and video directories (created when missing); required when deployed locally. |
| `modules.public-services.<name>.jellyfin.deploy` | boolean | `true` | Deploy on the owner host when enabled. False explicitly registers an externally managed endpoint without creating local dependencies or units. |
| `modules.public-services.<name>.jellyfin.enable` | boolean | `false` | Whether to enable Jellyfin media server. |
| `modules.public-services.<name>.jellyfin.host` | null or non-empty string | `null` | Owner's networking.hostName, required when enabled. Every fleet configuration imports the same registry; only this host deploys the service. |
| `modules.public-services.<name>.jellyfin.mediaDirs` | list of string | `[ ]` | Media directories visible read-only at the same path inside the service (libraries then use the real host paths), each required to be mounted before the service starts. |
| `modules.public-services.<name>.jellyfin.private` | boolean | `false` | Restrict this service's gateway HTTP/TCP routes to the configured private networks. The hostname is excluded from public CNAMEs only when every enabled service on it is private. |
| `modules.public-services.<name>.jellyfin.privateExtraNetworks` | list of non-empty string | `[ ]` | Additional source ranges admitted to this service's private HTTP gateway routes on top of modules.traefik.privateNetworks; requires private = true. Does not change TCP routes. |

<!-- attos-options:end -->

指定した値の型検査は無効時にも適用されます。runtime pathは引用符付き絶対文字列とし、Nix path literal・store内・colon・改行を拒否します。

関連する標準optionは`services.jellyfin.{package,user,group}`、`systemd.services.jellyfin`、`networking.firewall`です。GPUのdevice・driver・unfree policyはconsumer側で指定します。

## 設定例

```nix
{
  networking.hostName = "server"; # hostと一致させる
  modules.public-services."media.example.org".jellyfin = {
    enable = true;
    host = "server";
    backendUrl = "http://10.250.0.2:8096";
    dataDir = "/srv/jellyfin";
    mediaDirs = [ "/srv/media/attotube" ];
  };
}
```

外部HTTPS公開には別途[Traefik](module-traefik)・DNS/CNAME設定が必要です。

別ホストの登録だけなら保存先は要求されません:

```nix
modules.public-services."media.example.org".jellyfin = {
  enable = true;
  host = "app-node";
  deploy = false;
  backendUrl = "http://10.0.0.20:8096";
};
```

## 設定の注意

- local配置は各所有hostで1件まで。小文字FQDN、HTTP backend重複・aliasの制約は[公開サービス](module-public-services)に従います。
- 保存レイアウトは公式imageと同じです。`dataDir`は`${dataDir}/config`、`configDir`は`${dataDir}/config/config`、`logDir`は`${dataDir}/config/log`、`cacheDir`は`${dataDir}/cache`です。tmpfilesは`dataDir`と`cache/config/fonts/music/video`をjellyfin:jellyfin 0750で作成します（中身の再帰的なowner修正はしません）。
- `mediaDirs`（絶対pathのlist、既定`[]`）の各directoryは同じpathのままread-onlyでbindし（`BindReadOnlyPaths = <dir>`）、`RequiresMountsFor`にも入れます。Jellyfinのlibraryは実pathを指すので、保存する側（AttOTubeの`jellyfinPathMap`など）でpathの読み替えが要りません。Jellyfinのuserが読めるよう、保存側はgroup/otherに読み取り権を残します。
- 既存libraryのpathを保つため、unit内で公式imageと同じpathをbindします。`config → /config`・`cache → /cache`・`music → /music`はread-write、`video → /video`・`fonts → /usr/local/share/fonts/custom`はread-onlyです。DBはlibraryのroot（`/config/root/default/<library>`）や画像を`/config`・`/cache`の絶対pathで保持するため、この2つを外すとlibraryが空になります。
- 公開時、`backendUrl`のaddressが`127.x`以外なら、firewallはそのaddress宛ての8096だけを開けます。単独時はfirewallを開けません。DLNA用のport、GPU passthroughはこのmoduleからは追加しません。
- `private`はproxy側の制限で、直接backendへの経路は別途閉じます。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/jellyfin/default.nix): 公開option、port検査、`services.jellyfin`設定・bind・firewall。
