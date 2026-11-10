# noctalia

Wayland shell・bar・dock・calendarをNoctaliaで設定し、Everforest palette、スクリーンショット、idle、任意の録画・Headroom・systemd unit launcher・W Engineを提供します。

**Scope:** Home Manager（HM）のみ。独自moduleの自動依存なし。[Hyprland](module-hyprland)・[Solaar](module-solaar)から有効化されます。

## Packageとバージョン

- HM nativeの`programs.noctalia`を使用し、packageは標準の`pkgs.noctalia`（変えるときは標準HM `programs.noctalia.package`）。常に`pkgs.wl-clipboard`、録画有効時のみNixOSの`programs.gpu-screen-recorder.package`（既定`pkgs.gpu-screen-recorder`）を追加。保存先作成には`pkgs.coreutils`。
- HM sourceの固定は共有`flake.nix`・`flake.lock`を参照してください。Noctalia package versionを固定するものではありません。
- Everforestは[community-palettes](https://github.com/noctalia-dev/community-palettes)由来のJSONを同梱します。palette専用flake inputは不要です。W Engine有効時はlinux-wallpaperengine・util-linux・procpsを追加し、pluginがPATHから呼ぶengine・setsid・kill・pkillを供給します。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.noctalia.calendar.accounts.<name>.calendars` | list of string | `[ ]` | Calendar identifiers selected for this account. |
| `modules.noctalia.calendar.accounts.<name>.color` | non-empty string | — | Calendar color understood by Noctalia. |
| `modules.noctalia.calendar.accounts.<name>.name` | non-empty string | — | Display name of the CalDAV account. |
| `modules.noctalia.calendar.accounts.<name>.passwordFile` | null or string | `null` | Absolute runtime password file path (not a Nix store path); null leaves credentials unspecified. The consumer supplies the file and permissions. |
| `modules.noctalia.calendar.accounts.<name>.serverUrl` | non-empty string | — | CalDAV server URL. |
| `modules.noctalia.calendar.accounts.<name>.username` | non-empty string | — | CalDAV login username. |
| `modules.noctalia.dock.pinned` | list of string | `[ ]` | Desktop entry IDs pinned to the dock, in order (replaces the default list). The dock matches windows to entries by ID, so a pinned app's window app-id must equal its entry ID. |
| `modules.noctalia.enable` | boolean | `false` | Whether to enable shared Noctalia configuration. |
| `modules.noctalia.headroom.enable` | boolean | `false` | Whether to enable Headroom AI plan usage in the Noctalia bar. |
| `modules.noctalia.idle.lockAfter` | null or (positive integer, meaning &gt;0) | `null` | Idle seconds before locking; null leaves the behavior unspecified. |
| `modules.noctalia.idle.screenOffAfter` | null or (positive integer, meaning &gt;0) | `null` | Idle seconds before turning screens off; null leaves the behavior unspecified. |
| `modules.noctalia.idle.suspendAfter` | null or (positive integer, meaning &gt;0) | `null` | Idle seconds before locking and suspending; null leaves the behavior unspecified. |
| `modules.noctalia.location.address` | null or string | `null` | Address Noctalia uses as its location (location.address), for example for weather; null leaves it unset. |
| `modules.noctalia.screenRecorder.codec` | one of "h264", "hevc", "av1", "vp8", "vp9" | `"h264"` | Video codec understood by the Noctalia recorder plugin. |
| `modules.noctalia.screenRecorder.enable` | boolean | `false` | Whether to enable Noctalia screen recorder. |
| `modules.noctalia.screenRecorder.source` | non-empty string | `"portal"` | video_source of the Noctalia recorder plugin. Any source other than "portal" records through gpu-screen-recorder's KMS helper, so it also enables programs.gpu-screen-recorder. |
| `modules.noctalia.systemdUnits.enable` | boolean | `false` | Whether to enable systemd unit management through the Noctalia /svc launcher. |
| `modules.noctalia.tailscale.enable` | boolean | `false` | Whether to enable Tailscale status, peers and exit-node control in the Noctalia bar (requires services.tailscale; changing preferences needs the user as tailscale operator). |
| `modules.noctalia.wallpaperEngine.enable` | boolean | `false` | Whether to enable Wallpaper Engine through the Noctalia W Engine plugin. |

<!-- attos-options:end -->

`calendar.accounts.<id>`のfields:

| field | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `name` | non-empty string | 必須（表示名） |
| `color` | non-empty string | 必須（Noctaliaが理解する色） |
| `serverUrl` | non-empty string | 必須（CalDAV URL） |
| `username` | non-empty string | 必須 |
| `calendars` | list of string | `[]` |
| `passwordFile` | null or absolute runtime path string | `null`。Nix store path（store rootも）、`:`、改行・CRを拒否 |

通常のlocation、CalDAV account、dock、録画source/codecの選択にはpublic `modules.noctalia.*`を推奨します。codecはrecorder pluginの`video_codec`の選択肢に限るenumです（範囲外はNoctaliaが警告してh264で録るため）。sourceは空でない文字列で、pluginが理解する値かはconsumerが確認します。`"portal"`以外のsourceはgpu-screen-recorderのKMS helperを使うため、`programs.gpu-screen-recorder`も既定で有効にします。

accountsはすべてのHMユーザーへ`programs.noctalia.settings.calendar.account.<id>`の調整可能な既定として渡されます。`type = "caldav"`、`provider = "custom"`、`server_url = serverUrl`と他のfieldsを生成し、`passwordFile != null`時だけ`credential_source = "file"`と`password_file`を追加します。nullは資格情報を生成しません。

関連する標準HM option（`home-manager.users.<user>`以下）:

- `programs.noctalia.{enable,package,settings,customPalettes,systemd.enable,checkConfig}`。共有ではenableをtrue、Everforestをcustom paletteとして登録。`systemd.enable`はHMの既定（false）のままで、使う場合はユーザーごとに標準optionで有効にし、追加の依存は`systemd.user.services.noctalia.Unit`へ書きます。
- `xdg.userDirs.videos`: 録画先の基準。既定は`${config.xdg.userDirs.videos}/Recordings`。標準`programs.noctalia.settings.plugin_settings."noctalia/screen_recorder".directory`で変更した場合、標準HM `systemd.user.tmpfiles.rules`もその有効な保存先を0755で作成します（activationとログイン時）。既存の録画内容は削除・置換しません。
- 録画時はplugin `noctalia/screen_recorder`、widget、bar項目、`gpu-screen-recorder`をまとめて追加。directory / source / codec、dockのpinned list、accountの各field、非nullのlocation addressは`mkDefault`です。

### Idleとcommunity plugin

非nullのidle入力だけ`idle.behavior.lock` / `screen-off` / `lock-and-suspend`へ`enabled = true`・`timeout`・`action`を各leafの`mkDefault`で生成します。actionはそれぞれ`lock` / `screen_off` / `lock_and_suspend`。全入力nullならidleを生成せず、Noctaliaの無効な既定behaviorを補わせます。サーバーguest等の挙動は変えず、consumerが必要なtimeoutを選びます。[Hyprland](module-hyprland)のfullscreen idle inhibitはcontroller操作中のlockを避けます。

- Headroom（`ayagmar/headroom`）はsysmonの後に`headroom` widget（`ayagmar/headroom:usage`）を置きます。共有で導入するClaude Codeだけを対象にするため、`provider_codex` / `provider_antigravity`は`off`、Claudeはplugin既定の`bar`のままです。認証情報は配置しません。
- systemd（`srounce/systemd`）はwidget無しで`/svc`を追加します。system unitの操作認証はNoctaliaのpolkit agentを使います。
- [attos-jobs](module-attos-jobs)の`noctalia.enable`が有効なhostでは、path source `attos`（Nix store）にplugin `attos/jobs`を置き、barの`end`の先頭に`attos_jobs` widgetを足します。`plugins.source`を明示すると既定のsource一覧が置き換わるため、`official`・`community`も同じ値で並べます。
- community pluginは初回有効化時にNoctaliaがgitから取得します。`plugins.auto_update = "official"`なのでcommunityは自動更新せず、手動で`noctalia msg plugins update community`を実行します。取得物はNixでrevision固定していないため、更新後の互換性は別途確認します。

### W Engine

`wallpaperEngine.enable`は`"tadomika_ari/w-engine"`、barの`wallpaper_engine` widget（`tadomika_ari/w-engine:w-engine-widget`）をrecorderの後、trayの前に追加します。panelは`w-engine-panel`、serviceは`start`です。Everforestを保持するため`plugin_settings."tadomika_ari/w-engine".sync_colors = false`を既定にします。

壁紙の割り当て・再生設定はW Engineのpanelがstate（`data.json`）として持ち、Nixでは宣言しません。保存先は`<stateDir>/plugins/data/tadomika_ari/w-engine/data.json`です。`stateDir`は`$NOCTALIA_STATE_HOME/noctalia` → `$XDG_STATE_HOME/noctalia` → `~/.local/state/noctalia`の優先順です。`current`はoutput→Workshop ID、`defaults.engine`は`silent`・`no_audio_processing`・`scaling`の再生設定を持ちます。

serviceは起動時に`pkill linux-wallpaper`で既存processを停止し、`current`の各outputへ`setsid linux-wallpaperengine --screen-root <output> --bg <id>`を起動します。そのため旧`modules.linux-wallpaperengine.enable`との同時有効化をassertionで拒否します。旧moduleはopt-inで残します。Steam・Wallpaper Engine・Workshop assetsはconsumerが用意し、特殊なlibrary pathはpluginのstate/panelで管理します。

### 共有の見た目・挙動

上bar（opacity 0.92・radius 10。位置・thicknessはNoctaliaの既定（top・34））にはlauncher、clock、sysmon、active window、workspaces、media、tray、notifications、clipboard、network、bluetooth、volume、brightness、battery、control-center、sessionを配置。録画・Headroom・W Engineは各有効時だけwidgetを追加します。

dockは有効でlauncherを先頭に置き、dots表示（下・running app表示・全monitor対象はNoctaliaの既定）。Everforestのcustom palette（dark・時刻24時間・weather有効でmetric・calendarの15分更新はNoctaliaの既定のまま）、日付`%Y-%m-%d`、avatarは各HOMEの`.face`、アプリはsystemd serviceとして起動。calendarは有効、nightlightはforce有効で昼6500K/夜4500Kです。

panelはglass（launcherのfloating・control center/sessionのattachedはNoctaliaの既定）、polkit agent有効、lockscreenはblurred desktop、window switcherはMRU順です。hot cornerは有効でdelay 150ms・左上launcherです。network widgetは既定の表示です（VPN名はTailscaleのinterfaceがNetworkManagerのVPNではないため出ません。Tailscaleは`tailscale.enable`のplugin）。スクリーンショットは`${xdg.userDirs.pictures}/Screenshots`へ保存し、Noctaliaが保存時にdirectoryを作るためtmpfiles・`.keep`は不要です。

`wallpaper.enabled`の既定は、neowall・標準HM `services.linux-wallpaperengine.enable`・W Engineのいずれかが有効ならfalse、それ以外はtrueです。外部壁紙とNoctaliaの全画面background surfaceを二重描画させません。この既定値を主張する共有moduleはNoctaliaだけです。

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
    dock.pinned = [ "footclient" ];
    idle = { lockAfter = 600; screenOffAfter = 660; };
    headroom.enable = true;
    systemdUnits.enable = true;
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

[Hyprland](module-hyprland)の共有hookは実効 `programs.noctalia.systemd.enable` がtrueなら直接起動せず、systemdとの二重起動を避けます。録画時のXDG保存先を明示したい場合は[userDirs](module-userDirs)も選択します。

## 設定の注意

- このmoduleだけではNoctaliaを自動起動しません。consumerのcompositor起動設定、標準HM service、または共有Hyprland hookのいずれか一つで起動します。Solaarの依存で有効になっても起動は別途必要です。
- pinned IDのアプリ、`.face`、secretは導入・生成しません。public account/locationはすべてのHMユーザーへ適用するため、ユーザー限定なら標準HM設定を使います。runtime secretの存在・ユーザーが読める権限はconsumerが用意します（path型は存在を検証しません）。
- 独自`extraConfig` optionはありません。通常の選択はpublic APIを使い、追加設定・ユーザー別差分は標準`programs.noctalia.settings`やNixOS optionをescape hatchとして使います。共有のappearance・plugin設定も各leafが`mkDefault`なので通常代入で部分的に変更できます（listは置換）。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/noctalia/default.nix): public API、型付きaccount・idle・plugin選択、旧壁紙moduleとの排他、HM接続。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/noctalia/home.nix): 見た目、account/location・idle転送、pluginとbar、録画先のtmpfiles rule。
- [Everforest.json](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/noctalia/Everforest.json): 同梱palette。出典は[community-palettes](https://github.com/noctalia-dev/community-palettes)。
