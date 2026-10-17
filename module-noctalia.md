# noctalia

Wayland shell・bar・dock・calendarをNoctaliaで設定し、Everforest paletteと任意の画面録画機能を配布します。

**Scope:** Home Manager（HM）のみ。独自moduleの自動依存なし。[Hyprland](module-hyprland)・[Solaar](module-solaar)から有効化されます。

## Packageとバージョン

- HM nativeの`programs.noctalia`を使用し、packageは標準の`pkgs.noctalia`。`modules.noctalia.package`で別inputの固定packageを渡せます（host側の既存versionを更新せず保持する用途など）。常に`pkgs.wl-clipboard`、録画有効時のみNixOSの`programs.gpu-screen-recorder.package`（既定`pkgs.gpu-screen-recorder`）を追加。保存先作成には`pkgs.coreutils`。
- HM sourceは共有flakeがrevision `acd21c5a3420a9d5fd0ed06299b10828267ef9ba`に固定していますが、Noctalia package versionを固定するものではありません。
- EverforestはJSONを同梱。出典はcommunity-palettes revision `0132bda247fb305e6d4829917563f4505a64a9a0`。palette専用flake inputは不要です。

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

`calendar.accounts.<id>`のfields:

| field | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `name` | non-empty string | 必須（表示名） |
| `color` | non-empty string | 必須（Noctaliaが理解する色） |
| `serverUrl` | non-empty string | 必須（CalDAV URL） |
| `username` | non-empty string | 必須 |
| `calendars` | list of string | `[]` |
| `passwordFile` | null or absolute runtime path string | `null`。Nix store path（store rootも）、`:`、改行・CRを拒否 |

通常のlocation、CalDAV account、dock、録画source/codecの選択にはpublic `modules.noctalia.*`を推奨します。source/codecはenumではなく空でない文字列で、plugin・GPUが理解する値かはconsumerが確認します。

accountsはすべてのHMユーザーへ`programs.noctalia.settings.calendar.account.<id>`の調整可能な既定として渡されます。`type = "caldav"`、`provider = "custom"`、`server_url = serverUrl`と他のfieldsを生成し、`passwordFile != null`時だけ`credential_source = "file"`と`password_file`を追加します。nullは資格情報を生成しません。

関連する標準HM option（`home-manager.users.<user>`以下）:

- `programs.noctalia.{enable,package,settings,customPalettes,systemd.enable,checkConfig}`。共有ではenableをtrue、Everforestをcustom paletteとして登録。systemd serviceは自動有効化しません。
- `xdg.userDirs.videos`: 録画先の基準。既定は`${config.xdg.userDirs.videos}/Recordings`。標準`programs.noctalia.settings.plugin_settings."noctalia/screen_recorder".directory`で変更した場合、標準HM `systemd.user.tmpfiles.rules`もその有効な保存先を0755で作成します（activationとログイン時）。既存の録画内容は削除・置換しません。
- 録画時はplugin `noctalia/screen_recorder`、widget、bar項目、`gpu-screen-recorder`をまとめて追加。directory / source / codec、dockのpinned list、accountの各field、非nullのlocation addressは`mkDefault`です。

### Package・launcher・依存

| option | 型 | 既定値 |
| --- | --- | --- |
| `modules.noctalia.package` | null or package | null（host package維持） |
| `modules.noctalia.systemd.enable` | bool | false |
| `modules.noctalia.systemd.requires` | list of non-empty strings | [] |
| `modules.noctalia.systemd.after` | list of non-empty strings | [] |

package/launcherは全HMユーザーの標準optionへ`mkDefault`で渡します。requires/afterは**実効HM systemd launcherがtrueの場合だけ**Noctalia unitへ追加し、upstreamのgraphical-session依存を保持します。unit名は`.service`等を含む完全名。requiresに`hyprland-headless-output.service`があるlauncherは同unitのWantedByにも登録し、output再作成後に起動を復帰します。Sunshineと同様に単独の手動停止は維持します。依存先の作成はしません。Noctalia無効時はpackage/dependencyを指定してもserviceを作りません。

Hyprlandの共有compositor hookは実効launcherを見て直接起動を省略するため、systemdとの二重起動を避けます。別inputの固定packageを使う例:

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

packageの取得元・pinはconsumerに残し、sourceの再取得やversion更新は行いません。

### 共有の見た目・挙動

上bar（thickness 34・opacity 0.92・radius 10）にはlauncher、clock、sysmon、active window、workspaces、media、tray、notifications、clipboard、network、bluetooth、volume、brightness、battery、control-center、sessionを配置。録画有効時だけrecorderを追加します。

dockは下、running appとdots表示、全monitor対象。darkのEverforest、時刻24時間（`{:%H:%M}`）、日付`%Y-%m-%d`、avatarは各HOMEの`.face`、アプリはsystemd serviceとして起動。weatherは摂氏、calendarは15分更新、nightlightはforce有効で昼6500K/夜4500Kです。

## 設定例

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
    };
  };
  modules.foot.enable = true; # pinned appの導入は自動ではない
}
```

[Hyprland](module-hyprland)の共有hookは実効 `programs.noctalia.systemd.enable` がtrueなら直接起動しません。共通のlauncher選択は `modules.noctalia.systemd.enable`を使えます。録画時のXDG保存先を明示したい場合は[userDirs](module-userDirs)も選択します。

## 設定の注意

- このmoduleだけではNoctaliaを自動起動しません。consumerのcompositor起動設定、標準HM service、または共有Hyprland hookのいずれか一つで起動します。Solaarの依存で有効になっても起動は別途必要です。
- pinned IDのアプリ、`.face`、secretは導入・生成しません。public account/locationはすべてのHMユーザーへ適用するため、ユーザー限定なら標準HM設定を使います。runtime secretの存在・ユーザーが読める権限はconsumerが用意します（path型は存在を検証しません）。
- 独自`extraConfig` optionはありません。通常の選択はpublic APIを使い、追加設定・ユーザー別差分は標準`programs.noctalia.settings`やNixOS optionをescape hatchとして使います。他の固定appearance設定を変える場合は`lib.mkForce`等を使います。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/noctalia/default.nix): public API、型付きaccount、HM接続。
- [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/noctalia/home.nix): 見た目、account/location転送、録画package、保存先のtmpfiles rule。
- [Everforest.json](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/noctalia/Everforest.json): 同梱palette。[upstream出典](https://github.com/noctalia-dev/community-palettes/blob/0132bda247fb305e6d4829917563f4505a64a9a0/Everforest/Everforest.json)。
