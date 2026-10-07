# public-services

FQDNをキーに公開サービスを登録する共通APIです。物理ホスト・guestが同じ一覧をimportし、DNS・CNAME・Traefikとサービス配置をこのnamespaceから導出します。scope: NixOS（local PaseoはHM）。別のホスト台帳・resolverは作りません。

[対象範囲](Home)を確認してください。このページのhost APIと追加moduleは未公開の作業ツリーを記述します。

## Packageとバージョン

このmodule自体にpackageはありません。各サービスのpackage / OCI imageはそれぞれのページを参照してください。native packageは所有OSのpkgs、管理外endpointはbackend側の管理・versionに従います。

## 設定項目

namespace: `modules.public-services."<FQDN>".<service>`。rootはattrs、既定 `{}`。

| 共通option | 型・既定値 | 説明 |
| --- | --- | --- |
| `enable` | bool、false | 登録を有効化し、所有OSでは実体・依存も有効化 |
| `host` | null / 非空文字列、null | 有効時必須。実体が動くOSの `networking.hostName` |
| `deploy` | bool、true | falseは管理外endpointの登録のみ。全サービスで同じ既定値 |
| `private` | bool、false（SSHはtrue） | 公開CNAMEから除外し、gateway allowlist対象にする |

local判定は `enable && deploy && host == networking.hostName` です。
`host` は文字列で指定します。`"development"` / `"desktop"` はguest自身のhostnameであり、親の `"attofort"`、SSH aliasの `"devcon"`、flake出力の `"incus-development"` ではありません。
無効時のhostはnullでも構いませんが、有効時に省略するとassertionに失敗します。未公開draftの `machine` とnull時の全マシン配備は廃止しました。

| service固有option | 型・既定値 | 条件 |
| --- | --- | --- |
| `ssh.address` | null / 非空文字列、null | 有効時必須。local DNSのaddress |
| `ssh.user` | null / 非空文字列、null | client metadata。ユーザー作成・権限付与はしない |
| `paseo.environmentFile` | null / runtime絶対path文字列、null | nullはユーザーの `~/paseo/daemon.env` |
| `code-server.backendUrl` / `sunshine.backendUrl` | null / HTTP(S)文字列、null | 有効時必須。gatewayから到達できるupstream |
| `groupware.backendUrl` | null / HTTP(S)文字列、null | Traefik gatewayが転送する場合に必須 |
| `code-server.environmentFile` | null / runtime絶対path文字列、null | local password認証時必須。PASSWORD/HASHED_PASSWORDを供給 |

OCIサービスのupstreamは内部DNS名・portで固定され、公開 `backendUrl` optionはありません。URL・addressをhost名から推測する仕組みもありません。SSHのserver portは標準 `services.openssh.ports`、client portは標準SSH設定で調整します。

対応: Forgejo、Immich、Karakeep、Vaultwarden、OpenCloud、MineOS、Jellyfin、Open WebUI、SearXNG、Mailserver、Groupware、WireGuard、Paseo、SSH、code-server、Sunshine。その他の入力はサービスページを参照してください。独自global enable aliasは追加しません。既存Paseoの互換bridgeは残しますが、統合後のconsumerでは呼び出しません。

## 共通catalogの設定例

```nix
# server-dotfiles/public-services.nix: 物理ホスト・guestが同じものをimport
{
  modules.public-services = {
    "vault.example.org".vaultwarden = {
      enable = true;
      host = "attobox";
    };
    "search.example.org".searxng = {
      enable = true;
      host = "attofort";
    };
    "code.example.org".code-server = {
      enable = true;
      host = "development";
      backendUrl = "http://10.88.0.10:4444";
    };
    "stream.example.org".sunshine = {
      enable = true;
      host = "desktop";
      backendUrl = "https://10.88.0.11:47990";
    };
    "dev.example.org".ssh = {
      enable = true;
      host = "development";
      address = "10.88.0.10";
      user = "dev";
    };
  };
}
```

上のcode-serverをdevelopment以外のOSで評価しても実体は起動しません。別ホストの登録に `deploy = false` を付ける必要はありません。全OSで同じenable値を共有し、移動するときはhostだけを変更します。ただしデータ・鍵の移送は別作業です。

attoboxにのみ `vaultwarden.{dataDir,environmentFile}`、attofortにのみ `searxng.environmentFile`、developmentにのみ `code-server.environmentFile` と標準 `services.code-server.{user,group,userDataDir}` を追加します。保存先・秘密・ユーザー・hardwareはcatalogの有効/無効と分離し、所有OSのconsumer設定へ残せます。Groupwareの暗黙Mailserver依存も同じhostを継承します。

管理外の登録はownerを記録した上で `deploy = false` を明示します。所有OSで評価してもlocal依存・unit・必須pathは作りません。gateway/DNSに必要なendpoint値は必要です。

## server-dotfilesへのdevelopment / desktop統合設計

```text
server-dotfiles/
  flake.nix
  public-services.nix
  hosts/{attofort,attobox}/
  containers/incus/
    shared/base.nix
    development/   # dev-dotfiles由来のOS/HM・ユーザー・保存先・runtime入力
    desktop/       # remote-dotfiles由来のOS/HM・GPU/音声/headless差分
```

- 物理2ホストとguest2台の共通入口はserver-dotfilesの一つのflakeです。各構成は共有module入口と `public-services.nix` をimportします。ホスト別feature選択や標準 `services.<name>.enable` へ公開サービスのenableを重複させません。
- 既存の `mkHost` / `mkIncusContainer` と標準 `lib.nixosSystem` を使い、旧guestの最終OS/HM設定を `containers/incus/<name>` に取り込みます。guest起動時に別repoをcloneする `dev-dotfiles-bootstrap` / `remote-dotfiles-bootstrap` は廃止します。
- guest固有のnixpkgs・package inputsは統合時に勝手に更新・一本化しません。共有Home Manager供給とのrevision差は別途判断・検証します。秘密の内容、cookie、履歴、可変configは移植資産としてstoreへ入れません。
- 同じguest設定から、稼働後のtarget用 `nixosConfigurations.development` / `.desktop` とimage用 `.incus-development` / `.incus-desktop` を生成します。image側だけ既存の `nixos/maintainers/scripts/incus/incus-container-image.nix` を追加します。
- 既存 `packages.<system>.incus-<name>-metadata` / `-rootfs` を [Incus](module-incus)の `modules.incus.containers.<name>.{metadata,rootfs}` へ渡します。alias・launchConfig・managedDeviceNames、pool、stateDir、IP・device割当はconsumerが指定します。新しい生成wrapperやguest台帳は不要です。

imageとtargetの接続は標準NixOS構成の生成だけです（inputsの固定・OS/HM module本体はconsumerで移植する前提）:

```nix
let
  mkGuest = name: source: extraModules: source.lib.nixosSystem {
    system = "x86_64-linux";
    specialArgs = { inherit inputs; hostName = name; };
    modules = [ ./containers/incus/${name} ] ++ extraModules;
  };
in {
  nixosConfigurations.development = mkGuest "development" inputs.dev-nixpkgs [ ];
  nixosConfigurations.incus-development = mkGuest "development" inputs.dev-nixpkgs [
    "${inputs.dev-nixpkgs}/nixos/maintainers/scripts/incus/incus-container-image.nix"
  ];
  # desktopも同じ構成で、そのguestの固定nixpkgsを渡す。
  packages.x86_64-linux.incus-development-metadata =
    self.nixosConfigurations.incus-development.config.system.build.metadata;
  packages.x86_64-linux.incus-development-rootfs =
    self.nixosConfigurations.incus-development.config.system.build.squashfs;
}
```

共有Incusはcreate-onlyです。image aliasを更新しても既存guestのrootfs/dataは置き換えません。既存guestへの設定更新は、同じserverflakeのtarget構成をSSH switchする別手順です。SSH/authorizedKeys・秘密鍵配置・device passthrough・rollbackを確認してから適用し、guestを再作成してデータを消す方法は取りません。

これは統合先の設計です。利用側の移行・lock更新・image build・実機適用は未実施です。残作業は[台帳](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/docs/inventory.md)を参照してください。

## 制約・安全性

- FQDNは小文字の有効なDNS label、各label最大63文字・全体最大253文字。同じFQDNの有効なサービスはvisibilityが一致する必要があります。1 FQDNにつきHTTP backendは1つで、同backendのpublic/private alias混在は拒否します。
- 同一ownerの同種localサービスは1件までです。OCIの固定DNS upstreamはhostごとに分かれないため、同種を複数ownerへ置くとFQDN別の接続先分離にはなりません。実際のoverlay/DNS到達性はconsumerで検証します。
- privateは認証ではありません。[Traefik](module-traefik)の `privateNetworks` を指定し、backend直通・UDPもconsumerのnetwork/firewallで制限します。
- 現在のgatewayは自己署名のSunshine upstream用transportでTLS証明書検証を無効にします。公開option `insecureSkipVerify` はありません。backend経路を信頼・隔離し、証明書による本人性が必要ならconsumerのTraefik設定で検証・信頼CAを管理してください。
- SSH登録のlocal実体は [OpenSSH](module-openssh) presetです。client userはserverユーザーの作成や権限を変更しません。
- [code-server](module-code-server) / [Sunshine](module-sunshine)はnamespaceのenableとhostだけで起動します。認証状態・ユーザー・hardware・streaming firewallはconsumerで管理します。Web UI proxyだけでstreaming portは開きません。
- local PaseoはHMユーザーが正確に1名必要です。秘密pathは文字列で指定し、復号・所有権・起動順をconsumerで設定します。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/public-services/default.nix)
- [lib.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/public-services/lib.nix)
