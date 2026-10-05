# noctalia

Wayland shell・bar・dock・calendarをNoctaliaで設定し、Everforest paletteと任意の画面録画機能を配布します。現在の作業ツリーを記述しています（moduleはgit HEADにも存在）。

**Scope:** Home Manager（HM）。独自moduleの自動依存なし。[Hyprland](module-hyprland)・[Solaar](module-solaar)から有効化されます。共有flake・HMの準備は[共通設定](Home)を参照してください。

## Packageとバージョン

- HM nativeの`programs.noctalia`を使用し、packageは標準の`pkgs.noctalia`。常に`pkgs.wl-clipboard`、録画有効時のみ`pkgs.gpu-screen-recorder`を追加。保存先作成には`pkgs.coreutils`。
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
| `modules.noctalia.screenRecorder.enable` | bool | `false`。Noctalia有効時のみ録画設定を追加 |
| `modules.noctalia.calendar.account` | attrsOf（`pkgs.formats.toml { }.type`） | `{}`。account IDをキーとするTOML値。利用するaccountの必須fieldはupstream仕様に従う |
| `modules.noctalia.location` | attrsOf（`pkgs.formats.toml { }.type`） | `{}`。upstreamのlocation設定 |

`calendar.account`と`location`は独自のfield validationを行わず標準設定へ渡します。平文passwordではなく、`password_file`でruntimeの復号済みsecret pathを指定してください。

関連する標準HM option（`home-manager.users.<user>`以下）:

- `programs.noctalia.{enable,package,settings,customPalettes,systemd.enable,checkConfig}`。共有ではenableをtrue、Everforestをcustom paletteとして登録。systemd serviceは自動有効化しません。標準HMは設定のbuild時validationを既定で行います。
- `xdg.userDirs.videos`: 録画先の基準。`${videos}/Recordings`相当をactivationで0755のdirectoryとして作成します。
- 録画時はplugin `noctalia/screen_recorder`、widget、bar項目、`gpu-screen-recorder`をまとめて追加。sourceは`portal`、codecは`h264`。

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
    programs.noctalia.systemd.enable = true; # Hyprlandの共有起動hookを使わない場合
  };
  modules.noctalia = {
    enable = true;
    dock.pinned = [ "footclient" ];
    screenRecorder.enable = true;
    calendar.account.work = {
      type = "caldav";
      name = "Work Calendar";
      provider = "custom";
      server_url = "https://calendar.example.org/";
      username = "alice@example.org";
      calendars = [ ];
      credential_source = "file";
      password_file = "/run/secrets/calendar-password";
    };
    location.address = "Tokyo, Japan";
  };
  modules.foot.enable = true; # pinned appの導入は自動ではない
}
```

この例のservice起動には別途Waylandセッションが必要です。[Hyprland](module-hyprland)を有効化する場合は`programs.noctalia.systemd.enable = true;`を削除してください（共有Hyprlandのhookが起動します）。録画時のXDG保存先を明示したい場合は[userDirs](module-userDirs)も選択します。

## 設定の注意

- このmoduleだけではNoctaliaを自動起動しません。consumerのcompositor起動設定、標準HM service、または共有Hyprland hookのいずれか一つで起動します。Solaarの依存で有効になっても起動は別途必要です。
- pinned IDのアプリ、`.face`、secretは導入・生成しません。account/locationは全HMユーザーへ配布されます。個人情報・固定accountの共有範囲とsecretの権限を確認してください。
- accountの平文passwordはNix storeへ入る危険があります。共有moduleはruntime secretを読み込まずpathを渡すだけです。
- 録画のHDR変換wrapper、codec/sourceの機器差、NixOS側のGPU権限はconsumerの責任です。portalが利用できるセッションで確認してください。
- 共通の通常優先度設定変更には`lib.mkForce`等を使います。独自`extraConfig` optionはなく、標準`programs.noctalia.settings`を調整します。GUIで変更できても宣言設定の再適用で保持されるとは限りません。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/noctalia/default.nix): 5項目のAPIとHM接続。
- [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/noctalia/home.nix): 見た目、account/location転送、録画分岐。
- [Everforest.json](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/noctalia/Everforest.json): 同梱palette。[upstream出典](https://github.com/noctalia-dev/community-palettes/blob/0132bda247fb305e6d4829917563f4505a64a9a0/Everforest/Everforest.json)。
- [docs/noctalia.md](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/docs/noctalia.md)、[tests/noctalia.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/noctalia.nix): 型、置換、転送、録画と保存先、palette、activationを評価。実機描画・録画は別途確認します。
