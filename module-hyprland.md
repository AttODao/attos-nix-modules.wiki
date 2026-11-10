# hyprland

HyprlandのUWSM管理セッション、Lua設定、Noctalia操作、入力・ターミナル・ファイル管理をまとめて設定します。

**Scope:** NixOS + Home Manager（HM）。自動依存は[Noctalia](module-noctalia)、[Fcitx5](module-fcitx5)、[Foot](module-foot)、[Yazi](module-yazi)、[userDirs](module-userDirs)。Foot経由で[Fonts](module-fonts)も有効です。[Greeter](module-greeter)は別途選択します。

## Packageとバージョン

スクリーンショットはNoctaliaが提供し、`neowall.enable`時のみHMへ`pkgs.neowall`を追加します。neowallのshaderはそのpackage内の`neonwave_sunrise.glsl`です（shader名は固定、package versionはホスト依存）。

## Greeterのsession

既定の`programs.hyprland.package`は利用ホストの`pkgs.hyprland`をsymlinkで包装し、`share/wayland-sessions/hyprland.desktop`に`NoDisplay=true`を付け、`providedSessions`から`hyprland`を除外します。greeterには通常の`Hyprland`を出さず、**`Hyprland (uwsm-managed)`だけ**を提供します。UWSM sessionは`uwsm start ... hyprland.desktop`でこのentryをIDで参照するため、entry自体は消せません（uwsmは`Hidden`のentryを拒否し、`NoDisplay`は受け付けます。noctalia-greeterは`NoDisplay`のentryを一覧に出しません）。

compositorそのものは再buildせず、binary・portal・documentation等は保持します。HMの`enableXWayland` override後もsession除外を維持します。標準`programs.hyprland.package`は`mkDefault`なので置換できますが、その場合のsession entry管理はconsumerの責任です。

[Strata](module-strata)を別途有効にすると`Strata (API only)`もsession選択へ加わります。これはHyprlandなしのVT/API sessionです。

## 設定項目

独自optionはすべてNixOS側です。

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.hyprland.enable` | boolean | `false` | Whether to enable shared Hyprland configuration. |
| `modules.hyprland.lidSwitch.enable` | boolean | `false` | Whether to enable turning the monitors off and on through Noctalia when the lid closes and opens, instead of logind's lid handling. |
| `modules.hyprland.neowall.enable` | boolean | `false` | Whether to enable neowall as the wallpaper (fixed neonwave_sunrise shader, started with the session); Noctalia's own wallpaper is then disabled. |
| `modules.hyprland.settings` | attribute set of (Hyprland configuration value) | `{ }` | Hyprland Lua settings (the shape of Home Manager's wayland.windowManager.hyprland.settings) for all HM users, recursively merged over the shared defaults. Lists replace the shared list, except window_rule, which is appended to the shared rules. config.general.layout = "scrolling" also adds the scrolling-layout binds and gestures. Every resulting leaf is a default that home-manager.users.&lt;name&gt; can override. List every monitor in settings.monitor, including its scale. |

<!-- attos-options:end -->

`settings.window_rule`には共有既定rule（全windowのfullscreen時のidle inhibit、pavucontrol・blueman-manager・nm-connection-editor・xdg-desktop-portal-gtkのfloat、Picture-in-Picture/ピクチャーインピクチャーのfloat + pin）を追加し、consumerのruleとSolaarのKando ruleを結合します。ユーザー別の標準HM `settings.window_rule`による通常代入ならlist全体を置換できます。

`settings`は標準HMのLua形式です。`config.decoration.rounding`等は既定の他のfieldを保持して上書きし、`monitor`・`bind`等のlistは全体を置換します。`lib.generators.mkLuaInline`も使えます。ユーザー別の標準`home-manager.users.<user>.wayland.windowManager.hyprland.settings`による通常代入が優先します。Hyprland無効時には適用しません。

monitorは`modules.hyprland.settings.monitor`で指定します。未指定時の共有monitorは`[ { output = ""; mode = "preferred"; position = "auto"; scale = 1; } ]`で、指定するとlist全体を置換するため、`scale = 1`を使う場合も各要素へ明示してください。`bitdepth`・`cm`や他のmonitor fieldもLuaの形式で直接指定できます。HDR出力は例えば`{ output = "DP-1"; mode = "2560x1440@143.999"; position = "1920x260"; scale = 1; bitdepth = 10; cm = "hdr"; }`のようにmonitorごとに指定します。

関連する標準option:

- NixOS: `programs.hyprland.enable = true`、`withUWSM = true`、`services.gvfs.enable = true`（dconfは`programs.hyprland`が既定で有効にする）。
- NixOS: `services.logind.settings.Login.HandlePowerKey`・`HandlePowerKeyLongPress`は`"ignore"`（電源キーはHyprlandのbindでlockと画面offにする）。蓋対応時は`HandleLidSwitch`・`HandleLidSwitchExternalPower`・`HandleLidSwitchDocked`も`"ignore"`。いずれも`mkDefault`で、logind.confが変わるとlogindをreloadします。
- HM: `home-manager.users.<user>.wayland.windowManager.hyprland`。`enable = true`、`configType = "lua"`、`systemd.enable = false`（起動はUWSM）。XWaylandはHMの既定（有効）のままです。`package`・`portalPackage`はNixOSの選択値を`mkDefault`で引き継ぎ、標準HMのpackage/null指定で置換できます。`settings`の調整値は葉・リスト全体が`mkDefault`（Luaの`_type` markerは一塊のまま）なので通常代入で変更できます。
- HM: `xdg.userDirs.pictures`がスクリーンショット先の基準です。

### 主な操作・起動設定

起動hookでFcitx5とGTK/Hyprland portalをuser systemdから開始します。Noctaliaの実効HM `programs.noctalia.systemd.enable` がfalseの場合だけ `uwsm app -t service -- noctalia`を実行し、trueならserviceに任せます。neowallもUWSMで起動します。

| キー | 操作 |
| --- | --- |
| `SUPER + Return` / `E` | footclient / Footで開くYazi |
| `SUPER + Space` / `S` / `Comma` | launcher / control-center / Noctalia settings |
| `SUPER + V` / `Period` | clipboard / emoji launcher |
| `SUPER + K` / `M` | calendar / system panel |
| `SUPER + Escape` / `L` | session panel / lock |
| `SUPER + Shift + D` | 録画切替（Noctaliaの録画を別途有効化） |
| `SUPER + Q` / `F` / `Shift + F` | 閉じる / 最大化 / fullscreen |
| `SUPER + C` / `R` | 中央配置（scrollingでは列を中央へ） / float切替 |
| `SUPER + 矢印` / `Shift + 矢印` | focus（scrollingのLeft/Rightはテープ内focus、端で巡回） / window移動 |
| `SUPER + grave` / `Shift + grave` | scratchpad（special:scratch）表示切替 / windowを送る |
| `SUPER + minus` / `equal` | scrollingのみ: 列幅を既定幅一覧で縮小 / 拡大 |
| `SUPER + Ctrl + Left/Right` | scrollingのみ: 列の入替 |
| `SUPER + bracketleft` / `bracketright` | scrollingのみ: 前 / 次の列へ入れる・列から出す |
| `SUPER + 1..9` / `Shift + 1..9` | workspace切替 / windowを移動 |
| `SUPER + Shift + S` | 領域スクリーンショット |
| `SUPER + Alt + Shift + S` | 画面を固定して注釈（window単位captureの代わり） |
| `SUPER + Ctrl + Shift + S` | フォーカス中のmonitor全体をcapture |
| `Alt + Tab` | `noctalia msg window-switcher hold`（MRU順） |
| `SUPER + Shift + R` / `Shift + E` | 設定reload / Hyprland終了 |

`SUPER + mouse`の左右buttonはdrag/resize、wheelはworkspace切替。scrollingなら3本指の水平gestureでテープ移動、4本指でworkspace切替、それ以外は3本指でworkspace切替です。音量・輝度・media keyはNoctaliaへ送ります。電源buttonはlock、1秒待ち、monitors off。蓋bindは1秒待ってmonitors off/onを送るだけで、サスペンドではありません。

カーソルはキー入力時と3秒の無操作後に非表示になります。`binds.workspace_back_and_forth = true`で同じworkspaceキーを押すと直前へ戻ります。非アクティブwindowも不透明で、枠線は全windowで`general.border_size = 4`にし、フォーカス中のwindowは色（グラデーション）で区別します。フォーカスで太さを変えるとwindowの中身が縮み、要素が動くためです。layersはfade、special workspaceはslidevertでアニメーションします。Noctaliaはext-background-effectで自身のblurを処理するため、`layer_rule`のblurは設定しません。

## 設定例

```nix
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice.home.stateVersion = "25.11"; # 既存値を保持
  modules.hyprland = {
    enable = true;
    settings.monitor = [
      { output = "eDP-1"; mode = "preferred"; position = "0x0"; scale = 1; }
      { output = "DP-1"; mode = "preferred"; position = "1920x0"; scale = 1; }
    ];
    lidSwitch.enable = true; # ノートPCなど、必要な場合のみ
    neowall.enable = true;
  };
  modules.noctalia.screenRecorder.enable = true; # 録画キーを使用する場合
}
```

### Moonlightの全画面SDRでHDR出力を維持する

```nix
modules.hyprland.settings.window_rule = [ {
  match.class = "^com[.]moonlight_stream[.]Moonlight$";
  no_auto_hdr = true;
} ];
```

Moonlight v6.1.0がQt/SDLの両方で指定するclassだけを対象に、全画面時もmonitor設定のHDR状態を維持します。Moonlight自体のHDR・codec設定は変えません。他アプリの自動HDR切替は維持します。これは全画面SDRのHDR metadata切替への対策で、モニター側のcontent type/画質モード切替や配信元のtone mappingはこのruleでは扱いません。

greeterが必要なら[Greeter](module-greeter)のcursor入力も指定します。

## 設定の注意

- standalone Home Managerでは使えません。HM設定がNixOSの`programs.hyprland.{package,portalPackage}`を読むためです（[導入手順の7](getting-started#7-standalone-home-manager)）。
- 依存先へ通常代入で`false`を書くと競合します。機能選択はNixOS側に集約し、HMを別にimportしません。
- UWSMで管理するためHMのHyprland systemd起動は無効です。Noctaliaのsystemd launcherは共有hookと排他的に動作します。
- Lua対応のHyprland/HMを前提とします。共有flakeが固定するのはHM revisionで、古いホストnixpkgsとの互換性を保証しません。
- Hyprland設定では`XCURSOR_*`・`HYPRCURSOR_*`を設定せず、systemd user sessionの環境を継承します。[desktop-theme](module-desktop-theme)を有効にすると、その`systemd.user.sessionVariables`からcursor theme/sizeが渡ります（desktop-themeは自動有効化しません）。greeter用packageはユーザーへ自動導入されません。
- スクリーンショットは`${xdg.userDirs.pictures}/Screenshots`相当へ保存し、Noctaliaの`msg screenshot-region` / `screenshot-annotate` / `screenshot-fullscreen`へ送ります。window単位captureは提供せず、注釈操作に置き換えます。Screenshots directoryは保存時にNoctaliaが作成し、共有側では事前作成しません。
- logindが電源キーを無視するため、セッション外で期待どおり扱われるかも確認が必要です。
- 必須のenable・UWSM等は通常優先度のままです。共通のLua設定は公開`settings`、ユーザー固有差分は標準HM設定を使います。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/hyprland/default.nix): 公開option・依存・HM接続。
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/hyprland/nixos.nix): UWSM・logind・GVFS。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/hyprland/home.nix): Lua、bind、装飾、起動hook、shader。
