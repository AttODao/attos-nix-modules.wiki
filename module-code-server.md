# code-server

単独利用は `modules.code-server.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gatewayを不要にします（localhost既定: 4444）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN連携説明は公開record経由の場合です。

ブラウザー用開発環境を標準NixOS serviceで配備し、公開registryへ登録します。**Scope:** NixOS。DockerやHMユーザーは不要です。共通registryは[公開サービスAPI](module-public-services)。

## Packageとバージョン

| package / source | バージョン・契約 |
| --- | --- |
| 標準 `services.code-server.package` | 通常はホストの `pkgs.code-server`。nixpkgs依存 |
| `attopkgs.code-server { src = <release>; }` | consumerが固定したx86_64-linux standalone release。versionはsrc/package.jsonから読み取る |
| Nerd Font | helperの既定はホストの `pkgs.nerd-fonts.jetbrains-mono`。font source/versionもホストpin依存 |

共有側にstandalone releaseの取得URL/hash/versionの既定はありません。consumerは既存の供給元・version・検証済みhashを維持してください。helperはbinary releaseをautoPatchelfし、JetBrainsMono Nerd Fontをwoff2化してworkbenchへCSSを追加します。標準packageにこの加工は自動適用しません。

## 設定項目

prefix: `modules.public-services."<FQDN>".code-server`。

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.code-server.enable` | boolean | `false` | Whether to enable code-server web development environment. |
| `modules.code-server.environmentFile` | null or string | `null` | Runtime environment file with PASSWORD or HASHED_PASSWORD; required while services.code-server.auth is "password" (the default). Decryption, permissions and restart ordering belong to the consumer. |
| `modules.code-server.hostname` | string matching the pattern [a-zA-Z0-9]([a-zA-Z0-9.-]*[a-zA-Z0-9])? | `"localhost"` | Hostname advertised by the standalone service; does not register DNS or a proxy route. |
| `modules.code-server.packageSource` | null or absolute path | `null` | Consumer-pinned extracted standalone release directory, packaged with attopkgs.code-server (adds the JetBrainsMono Nerd Font to the workbench). Null keeps services.code-server.package. |
| `modules.public-services.<name>.code-server.backendUrl` | null or non-empty string | `null` | Gateway upstream http://&lt;address&gt;:&lt;port&gt;; required when enabled, also for deploy = false. The owner binds code-server to this address and port. |
| `modules.public-services.<name>.code-server.deploy` | boolean | `true` | Deploy on the owner host when enabled. False explicitly registers an externally managed endpoint without creating local dependencies or units. |
| `modules.public-services.<name>.code-server.enable` | boolean | `false` | Whether to enable code-server web development environment. |
| `modules.public-services.<name>.code-server.environmentFile` | null or string | `null` | Runtime environment file with PASSWORD or HASHED_PASSWORD; required while services.code-server.auth is "password" (the default). Decryption, permissions and restart ordering belong to the consumer. |
| `modules.public-services.<name>.code-server.host` | null or non-empty string | `null` | Owner's networking.hostName, required when enabled. Every fleet configuration imports the same registry; only this host deploys the service. |
| `modules.public-services.<name>.code-server.packageSource` | null or absolute path | `null` | Consumer-pinned extracted standalone release directory, packaged with attopkgs.code-server (adds the JetBrainsMono Nerd Font to the workbench). Null keeps services.code-server.package. |
| `modules.public-services.<name>.code-server.private` | boolean | `false` | Restrict this service's gateway HTTP/TCP routes to the configured private networks. The hostname is excluded from public CNAMEs only when every enabled service on it is private. |
| `modules.public-services.<name>.code-server.privateExtraNetworks` | list of non-empty string | `[ ]` | Additional source ranges admitted to this service's private HTTP gateway routes on top of modules.traefik.privateNetworks; requires private = true. Does not change TCP routes. |

<!-- attos-options:end -->

`enable && deploy && host == networking.hostName` のOSだけでnative serviceを有効化します。guestならguest自身のhostnameです。同一OSのlocal配備は1件まで。単独入口 `modules.code-server`（`host`/`deploy`/`private`/`backendUrl` なし、`hostname` 既定 `"localhost"`、listen `127.0.0.1`）と同じOSで公開local配備を併用すると拒否します。

共通package sourceは上記公開optionで指定します。実行account（`user`/`group`、既定 `code-server`）・package override・userDataDir/extensionsDir・host/port/authは標準 `services.code-server.*` で調整できます。共有側の値は上書き可能な既定値です。共有既定はlisten `backendUrl` のaddress:port（単独利用は `127.0.0.1:4444`）、telemetry/update check無効。authはupstream既定の `password` のままです。`extraEnvironment.HOME` は実行ユーザーのNixOS homeへ追従します。

## 設定例

```nix
{
  networking.hostName = "development";
  users.users.developer.isNormalUser = true;
  modules.public-services."code.example.org".code-server = {
    enable = true;
    host = "development";
    private = true;
    backendUrl = "http://10.0.0.4:4444";
    environmentFile = "/run/secrets/code-server.env";
  };
  services.code-server = {
    user = "developer";
    group = "users";
    userDataDir = "/srv/code/data";
    extensionsDir = "/srv/code/extensions";
  };
}
```

保存先のmount・作成・ownership、復号のrequires/after、rotation時の再起動は標準 `systemd.services.code-server` 等でconsumerが設定します。gatewayは別途 [Traefik](module-traefik) を有効化し、上のprivate登録なら `modules.traefik.privateNetworks` を指定します。

### 任意: consumer供給standalone release

consumerが取得/hash固定した**展開済みrelease directory**を `nixosSystem.specialArgs.codeServerSource` に渡す追加moduleです。raw flake input（flake=false）や固定したfetchzip等を使い、未確認のupstream URL/hashは共有側で補いません。

```nix
{ codeServerSource, ... }:
{
  modules.public-services."code.example.org".code-server.packageSource = codeServerSource;
}
```

srcにはpackage.json、実行可能なbin/code-server、src/browser/media、lib/vscode/out/vs/code/browser/workbench/workbench.htmlを含むstandalone layoutが必要です。HTMLの想定linkが変わるとreplace-failで失敗します。src/package.jsonの評価時読み取りはsourceの取得/実体化を伴い得ます。

helperの公開引数は**srcだけ**です。fontを変える場合はhelper自体の標準 `attopkgs.code-server.override { nerd-fonts = { jetbrains-mono = <consumerのfont package>; }; }` を使えますが、package内の `share/fonts/truetype/NerdFonts/JetBrainsMono/JetBrainsMonoNerdFontMono-Regular.ttf` とCSSのfont名/file名契約を満たす必要があります。任意のfont archiveをそのまま渡すAPIではありません。

## 設定の注意

- environmentFileは引用符付きの絶対パス文字列。Nix path literal・store path・colon/改行を拒否します。
- native `auth = "none"` ではenvironmentFileは必須でなくなりますが、認証を無効化します。
- serviceはUMask 0077、secretのConditionPathExists、secret/data/extensionsのRequiresMountsForを設定します。復号serviceへの依存は自動生成しません。既存のユーザー設定・認証・extensionsは可変stateとして保持します。
- listenは `backendUrl` のaddressだけで、`127.x` 以外ならfirewallはそのaddressのportだけを開けます。同じaddressへ届く他のclientはgatewayを経由せず接続できるので、backend側のnetworkはconsumerが限定します。
- backendUrlはnative/guest/管理外endpointでも明示が必要です。gatewayの127.0.0.1はgateway host自身で、所有OSとは限りません。
- HTTPS upstreamの証明書検証は維持します。公開optionにinsecureSkipVerifyはありません。
- 無効・別host・`deploy = false` ではpackageSourceを読み取らず、local package・identity設定を作りません。
- `deploy = false` ではlocal unit・environmentFileを要求せず、host/backendUrlは引き続き必須です。

## 実装

- [options](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/code-server/default.nix)、[native設定](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/code-server/nixos.nix)、[package](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/co/code-server/package.nix)（installPhaseを含む）。
