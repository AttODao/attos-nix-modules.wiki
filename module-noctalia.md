# noctalia

Wayland shell・bar・dock・calendarをNoctaliaで設定し、Everforest paletteと任意の画面録画機能を配布します。

**Scope:** Home Manager（HM）＋条件付きNixOS recorder設定。独自moduleの自動依存なし。[Hyprland](module-hyprland)・[Solaar](module-solaar)から有効化されます。共有flake・HMの準備は[共通設定](Home)を参照してください。

## Packageとバージョン

- HM nativeの`programs.noctalia`を使用し、packageは標準の`pkgs.noctalia`。`modules.noctalia.package`で別inputの固定packageを渡せます（desktopの5.1.0を更新せず保持する用途など）。常に`pkgs.wl-clipboard`、録画有効時のみNixOSの`programs.gpu-screen-recorder.package`（既定`pkgs.gpu-screen-recorder`）を追加。保存先作成には`pkgs.coreutils`。
- `screenRecorder.convertToX.enable`時は`pkgs.ffmpeg-full`を使う`recording-to-x`と、`lib.hiPrio`の`gpu-screen-recorder` wrapperを追加。同名binaryの衝突を避け、wrapperは上記NixOS選択packageの絶対pathを呼びます。この分岐ではNixOSの`programs.gpu-screen-recorder.enable = true`も設定します（録画enableだけでは設定しません）。
- すべて利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）。HM sourceは共有flakeがrevision `acd21c5a3420a9d5fd0ed06299b10828267ef9ba`に固定していますが、Noctalia package versionを固定するものではありません。
- EverforestはJSONを同梱。出典はcommunity-palettes revision `0132bda247fb305e6d4829917563f4505a64a9a0`。palette専用flake inputは不要です。

利用ホストのflakeで`HOST`・`USER`を置換します。

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.config.home-manager.users.USER.programs.noctalia.package.version'
```

## 設定項目

| 独自option | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `modules.noctalia.enable` | bool | `false` |
| `modules.noctalia.dock.pinned` | list of string | `[]`。指定desktop entry IDのリストで置換 |
| `modules.noctalia.location.address` | null or string | `null`。未指定ならaddressを生成しない |
| `modules.noctalia.calendar.accounts` | attrs of typed submodule | `{}`。account IDをkeyにする（下表） |
| `modules.noctalia.screenRecorder.enable` | bool | `false`。Noctalia有効時のみ録画設定を追加 |
| `modules.noctalia.screenRecorder.source` | non-empty string | `"portal"` |
| `modules.noctalia.screenRecorder.codec` | non-empty string | `"h264"` |
| `modules.noctalia.screenRecorder.convertToX.enable` | bool | `false`。有効なNoctaliaでは`screenRecorder.enable = true`が必要（assertion） |

`calendar.accounts.<id>`のfields:

| field | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `name` | non-empty string | 必須（表示名） |
| `color` | non-empty string | 必須（Noctaliaが理解する色） |
| `serverUrl` | non-empty string | 必須（CalDAV URL） |
| `username` | non-empty string | 必須 |
| `calendars` | list of string | `[]` |
| `passwordFile` | null or absolute runtime path string | `null`。Nix store path（store rootも）、`:`、改行・CRを拒否 |

通常のlocation、CalDAV account、dock、録画source/codec、HDR変換の選択にはpublic `modules.noctalia.*`を推奨します。source/codecはenumではなく空でない文字列で、plugin・GPUが理解する値かはconsumerが確認します。個人情報・secretの共有範囲もconsumerが決めてください。

accountsはすべてのHMユーザーへ`programs.noctalia.settings.calendar.account.<id>`の調整可能な既定として渡されます。`type = "caldav"`、`provider = "custom"`、`server_url = serverUrl`と他のfieldsを生成し、`passwordFile != null`時だけ`credential_source = "file"`と`password_file`を追加します。nullは資格情報を生成しません。secretは復号済みruntimeファイルを引用符付きpathで参照し、平文password・secret内容をNix設定やstoreへ埋め込まないでください。

関連する標準HM option（`home-manager.users.<user>`以下）:

- `programs.noctalia.{enable,package,settings,customPalettes,systemd.enable,checkConfig}`。共有ではenableをtrue、Everforestをcustom paletteとして登録。systemd serviceは自動有効化しません。標準HMは設定のbuild時validationを既定で行います。
- `xdg.userDirs.videos`: 録画先の基準。既定は`${config.xdg.userDirs.videos}/Recordings`。標準`programs.noctalia.settings.plugin_settings."noctalia/screen_recorder".directory`で変更した場合、activationもその有効な保存先を`install -d -m 755`で作成します。既存の録画内容は削除・置換しません。変換scriptsも同じ保存先を使用します。
- 録画時はplugin `noctalia/screen_recorder`、widget、bar項目、`gpu-screen-recorder`をまとめて追加。directory / source / codec、dockのpinned list、accountの各field、非nullのlocation addressは`mkDefault`です。標準HM設定への通常代入でユーザーごとに上書きできます。

### Package・launcher・依存

| option | 型 | 既定値 |
| --- | --- | --- |
| `modules.noctalia.package` | null or package | null（host package維持） |
| `modules.noctalia.systemd.enable` | bool | false |
| `modules.noctalia.systemd.requires` | list of non-empty strings | [] |
| `modules.noctalia.systemd.after` | list of non-empty strings | [] |

package/launcherは全HMユーザーの標準optionへ`mkDefault`で渡します。ユーザー別標準HMで上書き可能です。requires/afterは**実効HM systemd launcherがtrueの場合だけ**Noctalia unitへ追加し、upstreamのgraphical-session依存を保持します。unit名は`.service`等を含む完全名。requiresに`hyprland-headless-output.service`があるlauncherは同unitのWantedByにも登録し、output再作成後に起動を復帰します。Sunshineと同様に単独の手動停止は維持します。依存先の作成はしません。Noctalia無効時はpackage/dependencyを指定してもserviceを作りません。

Hyprlandの共有compositor hookは実効launcherを見て直接起動を省略するため、systemdとの二重起動を避けます。別inputのversion 5.1.0を維持する例:

```nix
modules.noctalia = {
  package = inputs.desktop-noctalia.packages.${pkgs.stdenv.hostPlatform.system}.default;
  systemd = {
    enable = true;
    requires = [ "hyprland-headless-output.service" ];
    after = [ "hyprland-headless-output.service" ];
  };
};
```

packageの取得元・pinはconsumerに残し、sourceの再取得やversion更新は行いません。calendar/passwordFileの契約は変わりません。

### 共有の見た目・挙動

上bar（thickness 34・opacity 0.92・radius 10）にはlauncher、clock、sysmon、active window、workspaces、media、tray、notifications、clipboard、network、bluetooth、volume、brightness、battery、control-center、sessionを配置。録画有効時だけrecorderを追加します。

dockは下、running appとdots表示、全monitor対象。darkのEverforest、時刻24時間（`{:%H:%M}`）、日付`%Y-%m-%d`、avatarは各HOMEの`.face`、アプリはsystemd serviceとして起動。weatherは摂氏、calendarは15分更新、nightlightはforce有効で昼6500K/夜4500Kです。

## 設定例

共有moduleを[共通設定](Home)に従いimport済みのNixOS設定です。secretの復号とユーザーが読める権限設定は別途必要です。

```nix
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice = {
    home.stateVersion = "25.11"; # 既存値を保持
  };
  modules.noctalia = {
    enable = true;
    systemd.enable = true;
    dock.pinned = [ "footclient" ];
    location.address = "Tokyo, Japan";
    calendar.accounts.work = {
      name = "Work Calendar";
      color = "#89b482";
      serverUrl = "https://calendar.example.org/";
      username = "alice@example.org";
      calendars = [ ];
      passwordFile = "/run/secrets/calendar-password";
    };
    screenRecorder = {
      enable = true;
      source = "portal";
      codec = "h264";
      convertToX.enable = false;
    };
  };
  modules.foot.enable = true; # pinned appの導入は自動ではない
}
```

この例のservice起動には別途Waylandセッションが必要です。[Hyprland](module-hyprland)の共有hookは実効 `programs.noctalia.systemd.enable` がtrueなら直接起動しません。共通のlauncher選択は `modules.noctalia.systemd.enable`を使えます。録画時のXDG保存先を明示したい場合は[userDirs](module-userDirs)も選択します。

ユーザーごとに異なるaccount/locationを使う場合は、共有値を未指定のまま`home-manager.users.<user>.programs.noctalia.settings`で設定できます。共有の既定値をユーザーごとに上書きすることも可能です。public APIのない設定にも標準HM optionを使います。

### 任意のHDR録画変換

対応するGPU・セッションでHDR録画を選ぶ場合の例です。これらは共有の既定値ではありません。

```nix
{
  modules.noctalia = {
    enable = true;
    screenRecorder = {
      enable = true;
      source = "focused";
      codec = "hevc_hdr";
      convertToX.enable = true;
    };
  };
}
```

変換scriptsとmock回帰testはconsumer assetsではなく共有`modules/noctalia/`にあります。wrapperは録画成功後、明示された出力file（なければ保存先で録画開始後に更新された最新の非`-x.mp4`）をバックグラウンド変換し、`*-x.log`を残します。元recorderの引数・終了statusを保持します。

`recording-to-x [INPUT [OUTPUT]]`はHDRをSDR/BT.709へtone-mapし、1280×720に収めたH.264/AAC MP4を既定の`*-x.mp4`へ出力します。INPUT省略時は保存先の最新MP4（非`-x.mp4`優先）を選択。元の録画は保持し、一時fileで変換成功後に出力を置換します（同じ出力先への再実行は上書き）。HDR検出や実機での対応保証はしません。

mock回帰testの実行場所は**共有repo**です（consumer repoではありません）。実際の録画・ffmpegの検証ではありません。このWiki更新では実行していません。

```sh
cd /home/attodao/attos-nix-modules
python3 modules/noctalia/test-recording.py
```

## 設定の注意

- このmoduleだけではNoctaliaを自動起動しません。consumerのcompositor起動設定、標準HM service、または共有Hyprland hookのいずれか一つで起動します。Solaarの依存で有効になっても起動は別途必要です。
- pinned IDのアプリ、`.face`、secretは導入・生成しません。public account/locationはすべてのHMユーザーへ適用するため、ユーザー限定なら標準HM設定を使います。runtime secretの存在・ユーザーが読める権限はconsumerが用意します（path型は存在を検証しません）。
- accountの平文passwordはNix storeへ入る危険があります。共有moduleはruntime secretを読み込まずpathを渡すだけです。
- HDR変換wrapperは共有moduleが提供しますが、codec/sourceの機器差、GPU・portalの権限やセッション設定、実際の録画結果はconsumerで確認してください。
- 独自`extraConfig` optionはありません。通常の選択はpublic APIを使い、追加設定・ユーザー別差分は標準`programs.noctalia.settings`やNixOS optionをescape hatchとして使います。他の固定appearance設定を変える場合は`lib.mkForce`等を使います。GUIで変更できても宣言設定の再適用で保持されるとは限りません。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/noctalia/default.nix): public API、型付きaccount、HM接続。
- [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/noctalia/home.nix): 見た目、account/location転送、録画・変換package、保存先activation。
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/noctalia/nixos.nix): 変換のassertionと条件付きrecorder有効化。
- [gpu-screen-recorder-auto-x.sh](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/noctalia/gpu-screen-recorder-auto-x.sh)・[recording-to-x.sh](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/noctalia/recording-to-x.sh): 自動変換wrapperと変換処理。
- [test-recording.py](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/noctalia/test-recording.py): recorder/ffmpegをmockする回帰test。
- [Everforest.json](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/noctalia/Everforest.json): 同梱palette。[upstream出典](https://github.com/noctalia-dev/community-palettes/blob/0132bda247fb305e6d4829917563f4505a64a9a0/Everforest/Everforest.json)。
- [tests/noctalia.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/noctalia.nix): 型、置換、転送、録画と保存先、palette、activationを評価。実機描画・録画は別途確認します。
