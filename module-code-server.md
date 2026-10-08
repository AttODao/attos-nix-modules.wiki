# code-server

単独利用は `modules.code-server.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gateway/Swarmを不要にします（localhost既定: 4444）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN/Swarm連携説明は公開record経由の場合です。

ブラウザー用開発環境を標準NixOS serviceで配備し、公開registryへ登録します。**Scope:** NixOS。Docker/SwarmやHMユーザーは不要です。導入は[Home](Home)、共通registryは[公開サービスAPI](module-public-services)。

## Packageとバージョン

| package / source | バージョン・契約 |
| --- | --- |
| 標準 `services.code-server.package` | 通常はホストの `pkgs.code-server`。nixpkgs依存 |
| `attopkgs.code-server { src = <release>; }` | consumerが固定したx86_64-linux standalone release。versionはsrc/package.jsonから読み取る |
| Nerd Font | helperの既定はホストの `pkgs.nerd-fonts.jetbrains-mono`。font source/versionもホストpin依存 |

共有側にstandalone releaseの取得URL/hash/versionの既定はありません。consumerは既存の供給元・version・検証済みhashを維持してください。helperはbinary releaseをautoPatchelfし、JetBrainsMono Nerd Fontをwoff2化してworkbenchへCSSを追加します。標準packageにこの加工は自動適用しません。

## 設定項目

prefix: `modules.public-services."<FQDN>".code-server`。

| option | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `enable` | bool | false |
| `host` | null or non-empty string | null。有効時必須、所有OSの `networking.hostName` |
| `deploy` | bool | **true**。falseは管理外endpointの登録のみ |
| `private` | bool | false。公開CNAME除外・gateway allowlist制限 |
| `backendUrl` | null or non-empty string | null。有効時必須、gatewayから到達可能なHTTP(S) URL |
| `packageSource` | null or path | null。指定時は固定済み展開releaseを `attopkgs.code-server { src = …; }` で加工。未指定はホストpackage |
| `user` / `group` | non-empty string | 各 `"code-server"`。既存のcustom account/groupはconsumerが用意 |
| `environmentFile` | null or absolute runtime path string | null。localでpassword認証の場合必須（PASSWORDまたはHASHED_PASSWORD） |

`enable && deploy && host == networking.hostName` のOSだけでnative serviceを有効化します。guestならguest自身のhostnameです。同一OSのlocal配備は1件まで。`modules.code-server.enable` 等の別aliasはありません。

共通package source・実行identityは上記公開optionで指定します。ユーザー固有のpackage override・userDataDir/extensionsDir・host/port/authは標準 `services.code-server.*` で調整できます。公開値は上書き可能な既定値です。共有既定はlisten `0.0.0.0:4444`、auth `password`、telemetry/update check無効。`extraEnvironment.HOME` は実行ユーザーのNixOS homeへ追従します。

## 設定例

[Home](Home)の共有入口をimport済み。既存hardware/storage/accessとsystem.stateVersionはconsumerが設定します。秘密fileはconsumerの復号処理等で別途用意し、Nixには内容を書きません。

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
    user = "developer";
    group = "users";
  };
  services.code-server = {
    userDataDir = "/srv/code/data";
    extensionsDir = "/srv/code/extensions";
  };
}
```

IP/FQDNは例です。保存先のmount・作成・ownership、復号のrequires/after、rotation時の再起動は標準 `systemd.services.code-server` 等でconsumerが設定します。gatewayは別途 [Traefik](module-traefik) を有効化し、上のprivate登録なら `modules.traefik.privateNetworks` を指定します。

### 任意: consumer供給standalone release

consumerが取得/hash固定した**展開済みrelease directory**を `nixosSystem.specialArgs.codeServerSource` に渡す追加moduleです。raw flake input（flake=false）や固定したfetchzip等を使い、未確認のupstream URL/hashは共有側で補いません。

```nix
{ codeServerSource, ... }:
{
  modules.public-services."code.example.org".code-server.packageSource = codeServerSource;
}
```

srcにはpackage.json、実行可能なbin/code-server、src/browser/media、lib/vscode/out/vs/code/browser/workbench/workbench.htmlを含むstandalone layoutが必要です。HTMLの想定linkが変わるとreplace-failで失敗します。src/package.jsonの評価時読み取りはsourceの取得/実体化を伴い得ます。

helperの公開引数は**srcだけ**です。fontを変える場合は返されたpackageの標準 `.override { nerdFont = <consumerのfont package>; }` を使えますが、package内の `share/fonts/truetype/NerdFonts/JetBrainsMono/JetBrainsMonoNerdFontMono-Regular.ttf` とCSSのfont名/file名契約を満たす必要があります。任意のfont archiveをそのまま渡すAPIではありません。

## 設定の注意

- environmentFileは引用符付きの絶対パス文字列。Nix path literal・store path・colon/改行を拒否します。plaintext password/hashをNix式・storeへ入れません。secret owner/mode、供給順とrotationはconsumer責任です。
- native `auth = "none"` ではenvironmentFileは必須でなくなりますが、認証を無効化します。公開/共有networkで安易に使わないでください。
- serviceはUMask 0077、secretのConditionPathExists、secret/data/extensionsのRequiresMountsForを設定します。復号serviceへの依存は自動生成しません。既存のユーザー設定・認証・extensionsは可変stateとして保持します。
- 既定listenは全interfaceです。private proxyだけではbackend直通を守れません。host側firewall、VPN、TLS、ユーザー権限と開発環境のアクセスをconsumerで制限してください。
- backendUrlはnative/guest/管理外endpointでも明示が必要です。gateway containerからの127.0.0.1は所有OSとは限りません。
- HTTPS upstreamの証明書検証は維持します。公開optionにinsecureSkipVerifyはありません。
- 無効・別host・`deploy = false` ではpackageSourceを読み取らず、local package・identity設定を作りません。
- `deploy = false` ではlocal unit・environmentFileを要求せず、host/backendUrlは引き続き必須です。登録だけではserviceの稼働を保証しません。

## 実装・検証

- [options](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/code-server/default.nix)、[native設定](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/code-server/nixos.nix)、[package](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/code-server.nix)、[install script](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/code-server/install.sh)。
- [Nix評価](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/code-server.nix)、[mock install test](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/code-server/test-install.py)。実release/fontの全体build・service起動・外部認証は未検証です。
