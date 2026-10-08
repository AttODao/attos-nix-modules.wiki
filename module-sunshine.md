# sunshine

単独利用は `modules.sunshine.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gateway/Swarmを不要にします（localhost既定: HTTPS47990）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN/Swarm連携説明は公開record経由の場合です。

Sunshine game streaming hostを標準NixOS serviceで配備し、Web UIを公開registryへ登録します。**Scope:** NixOS（native user service）。local時は[Hyprland](module-hyprland)・[Steam](module-steam)とその依存も有効化します。導入は[Home](Home)、registryは[公開サービスAPI](module-public-services)。

## Packageとバージョン

標準 `services.sunshine.package`（通常 `pkgs.sunshine`）を使います。Sunshine・Hyprland・Steam・util-linuxのversionはホストのnixpkgs依存です。Steamのunfree許可はconsumer所有です。

## 設定項目

prefix: `modules.public-services."<FQDN>".sunshine`。

| option | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `enable` | bool | false |
| `host` | null or non-empty string | null。有効時必須、所有OSの `networking.hostName` |
| `deploy` | bool | **true**。falseは管理外endpointの登録のみ |
| `private` | bool | false。公開CNAME除外・gateway allowlist制限 |
| `backendUrl` | null or non-empty string | null。有効時必須、gatewayから到達可能なWeb UI HTTP(S) URL |

`enable && deploy && host == networking.hostName` のOSだけでnative serviceと依存を有効化します。guestならguest自身のhostnameです。同一OSのlocal配備は1件まで。`modules.sunshine.enable` aliasはありません。

標準 `services.sunshine.*` の共有既定:

- `openFirewall = false`、`capSysAdmin = false`。
- settings: sunshine_nameはnetworking.hostName、csrf_allowed_originsは `https://<FQDN>`、captureは `wlr`、keyboard/mouse/native_pen_touchは `enabled`。
- applications.appsはDesktopとSteam Big Picture。後者はsetsidでSteam起動、終了時はBig Pictureを閉じます。
- 通常のsettings・apps・headless待機は下記public APIを使います。package、autoStart、API外のfieldは標準optionで調整可能。public値も標準optionへ`mkDefault`で渡します。

### Settings・apps・headless待機

同じregistry recordへ次を指定します。

| option | 型 | 既定値 |
| --- | --- | --- |
| `settings` | attrs of string/bool/int/float | {}（共有既定へmerge） |
| `apps` | null or list of typed app | null（Desktop/Steam既定維持） |
| `waitForHeadlessOutput` | bool | false |

appsの各要素は必須non-empty string `name`、null or non-empty string `image-path` / `cmd`（既定null）、list of non-empty strings `detached`（既定[]）、typed list `prep-cmd`（既定[]）です。prep-cmdの`do` / `undo`はstring、各既定`""`。未知fieldは拒否し、native設定への転送時null/空listは省略します。`apps = []`は明示的な空リスト、nullは既定リストです。commandやmonitor modeはconsumer入力のまま保持します。

`waitForHeadlessOutput = true`はlocal Sunshine unitへ`Requires/After=hyprland-headless-output.service`を追加し、所有OSで`modules.hyprland.headless.enable = true`を要求します（assertion）。native `services.sunshine.autoStart = true`時はheadless outputにも`Wants=sunshine.service`を追加し、output再作成によるSunshine停止後の再起動を行います。autoStart=falseとSunshine単独の手動停止は維持します。headlessを暗黙に有効化しません。remote/disabled/deploy=false登録はunit・依存・local assertionを作りません。

```nix
modules.public-services."sun.example.org".sunshine = {
  enable = true; host = "desktop"; backendUrl = "https://10.0.0.5:47990";
  settings = { audio_sink = "sink-sunshine-stereo"; output_name = "moonlight"; };
  waitForHeadlessOutput = true;
  apps = [
    { name = "Desktop"; image-path = "desktop.png"; }
    {
      name = "Low Res Desktop"; image-path = "desktop.png";
      prep-cmd = [{
        do = "${lib.getExe' pkgs.hyprland "hyprctl"} keyword monitor moonlight,1920x1080@60,auto,1";
        undo = "${lib.getExe' pkgs.hyprland "hyprctl"} keyword monitor moonlight,1920x1200@60,auto,1";
      }];
    }
  ];
};
modules.hyprland.headless.enable = true;
```

pairing/account/certificatesの可変stateは管理しません。秘密をsettings/appsへ埋め込まないでください。

## 設定例

[Home](Home)の共有入口をimport済み。**既存の稼働するWayland/GPU/audio環境への追加**です。

```nix
{
  networking.hostName = "desktop";
  nixpkgs.config.allowUnfree = true; # consumerの既存許可policyを保持
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice.home.stateVersion = "25.11"; # 既存値を保持
  modules.public-services."sun.example.org".sunshine = {
    enable = true;
    host = "desktop";
    private = true;
    backendUrl = "https://10.0.0.5:47990";
  };
  services.sunshine.openFirewall = false;
}
```

IP/FQDNは例です。gatewayは別途 [Traefik](module-traefik) を設定し、private登録にはprivateNetworksが必要です。Web UIのproxy登録だけではstreaming用TCP/UDPは開きません。consumerで必要なVPN/firewall/NATのみ設定してください。

## 設定の注意

- headless output実装は[Hyprland](module-hyprland)の明示的なheadless API、仮想sinkは[PipeWire](module-pipewire)のvirtualSinks APIで作成できます。Sunshine登録だけでは作成しません。GPU/capture driver・input/device/groupのIDとmembership・実行ユーザー/linger・storage・access・system.stateVersionはconsumer所有です。
- pairing・Web UI login・証明書・既存認証stateはruntimeで管理します。Nixへplaintext passwordやsecret内容を入れず、既存stateを保護してください。
- KMS等へのcapture変更やcapSysAdmin有効化は権限拡大を伴い得ます。native optionを実機条件に合わせ、無条件に有効化しないでください。
- Traefikは**Sunshine routeだけ**内部TLS transportでupstream証明書検証を省略します。他サービスへ適用せず、公開insecureSkipVerify optionもありません。gateway–Sunshine間は信頼できるnetwork/VPNへ制限してください。
- privateはgateway Web UI制限であり、backend直通やstreaming portの保護ではありません。
- `deploy = false` またはhost不一致ではlocal Sunshine/Hyprland/Steamを有効にしません。host/backendUrlは有効な登録すべてで必須です。

## 実装・検証

- [options/依存](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/sunshine/default.nix)、[native設定](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/sunshine/nixos.nix)、[gateway transport](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/traefik/nixos.nix)。
- [Nix評価](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/sunshine.nix): local/endpoint-only分離、標準上書き、依存。system/package build・pairing・headless/streamingの実機動作は未検証です。
