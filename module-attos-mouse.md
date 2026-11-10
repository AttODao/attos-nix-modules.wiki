# attos-mouse

Pure Rust の Logitech MX Master 4 driver と8方向リングメニュー。Solaar/Kando の置き換えとして、機器設定・button diversion・haptic・layer-shell overlay を1つのdaemonで扱います。

**Scope:** NixOS + Home Manager。NixOS側で `hardware.logitech.wireless.enable` による hidraw uaccess を設定し、全HMユーザーへpackage・検証済み設定・graphical-session user serviceを配布します。input group・uinputは不要です。Hyprland自体やNoctaliaは自動有効化しません。

## Package

Forgejo releaseのx86_64 Linux向けstatic musl tarballを `attopkgs.attos-mouse` として利用します。version・取得URL・hashは共有repoの `packages/by-name/at/attos-mouse/package.nix` を参照してください。`update-packages` がreleaseを更新し、packageのinstall checkでbinaryの起動を確認します。sourceのbuild・testsはattos-mouse repo自身のCIで実行します。

## 公開option

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.attos-mouse.enable` | boolean | `false` | Whether to enable shared attos-mouse driver and ring menu. |
| `modules.attos-mouse.settings` | TOML value | `{ }` | attos-mouse config.toml contents (device and menu definitions belong to the consumer), recursively merged over the shared defaults; lists replace. |

<!-- attos-options:end -->

settingsは共有defaultsへ `lib.recursiveUpdate` で再帰mergeし、listは置換します。共有defaultsはuwsm app wrapper、static Noto Sans CJK Medium TTC、GTK icon theme（non-null時のみ）、Everforestのbackground/slot/accent/foregroundです。非uwsm sessionでは `exec.wrapper = [ ];` 等で変更してください。

`pkgs.formats.toml` で生成した設定をbuild時に `attos-mouse check-config` で検証し、失敗時はbuildを止めます。`xdg.configFile."attos-mouse/config.toml".source` は `mkDefault`。daemon自身がinotifyでsymlink置換・編集を検知するため、config変更のrestart triggerはありません。不正なreloadは旧設定を保持します。

## 設定例

```nix
{
  modules.hyprland.enable = true;
  modules.attos-mouse = {
    enable = true;
    settings = {
      device = [{
        name = "MX Master 4";
        dpi = 1000;
        haptic_level = 45;
        force_sensing = 4274;
        thumb_wheel.invert = true;
        smart_shift = { mode = "ratchet"; threshold = 41; torque = 80; };
        button = [{ cid = 416; action.menu = "main"; }];
      }];
      menu.main = {
        anchor = "cursor";
        haptic = { select = "SUBTLE_COLLISION"; confirm = "SHARP_COLLISION"; };
        # 上がslot 0、時計回り。空slotも含めて必ず8個。
        item = [
          { desktop = "thunderbird"; }
          { desktop = "floorp"; }
          { desktop = "open-deck-desktop"; label = "OpenDeck"; }
          { desktop = "com.nousresearch.hermes"; label = "Hermes"; }
          { desktop = "dev.zed.Zed"; }
          { desktop = "footclient"; label = "foot"; }
          { }
          { }
        ];
      };
    };
  };
}
```

itemは `desktop` / `label` / `icon` / `exec` / `wrap` を指定できます。desktop IDは `.desktop` 省略可。buttonとitemの `wrap = false` はuwsm wrapperを迂回するのでNoctalia IPC等に使います。desktop entryやiconの探索はdaemonのXDG環境で行います。build sandboxで未解決でも警告だけですが、実行環境でentryが無いslotは空になります。static fontを使い、輪郭が無いという `check-config` 警告は確認してください。

## 通知の振動（0.2.0以降）

`settings.notification` を書くと、アプリがデスクトップ通知を出すたびに振動します（書かなければ無効）。daemonがsession D-Busを受信専用で監視して `org.freedesktop.Notifications.Notify` の呼び出しを拾うので、Noctaliaなど通知サーバーの種類に依存しません。

```nix
modules.attos-mouse.settings.notification = {
  wave = "SHARP_COLLISION"; # 必須
  count = 2;                # 1..5回（既定2）
  interval_ms = 1200;       # 再生間隔（0.3.0以降の既定1200。0.2.0は250）
  cooldown_ms = 1000;       # この間の後続通知は鳴らさない（既定1000）
  ignore_replacements = true; # 既存通知の更新（進捗等）は鳴らさない
  ignore_apps = [ ];        # 鳴らさないapp_name
};
```

MX Master 4は前の波形の再生中（約1秒）の再生要求を無視します（0.6秒間隔は1回、1.2秒間隔は2回）。重ねるなら `interval_ms` を1200程度にするか、`HAPPY_ALERT` のような長い波形を `count = 1` で鳴らしてください。通知サーバーのDND状態はbusから見えないため、DND中も振動します。`attos-mouse ctl notify` で同じ振動を試せ、`ctl status` の `notification.connected` で監視の接続を確認できます。

## Hyprland overlay

共有moduleはHyprland 0.56 Lua向けに次の `mkDefault` layer ruleを追加します。

```nix
wayland.windowManager.hyprland.settings.layer_rule = [{
  match.namespace = "^attos-mouse$";
  blur = true;
  ignore_alpha = 0.3;
  no_anim = true;
}];
```

ruleは `^attos-mouse$` に完全一致させます。メニュー表示中は同じoutput全体に透明な入力用surface（namespace `attos-mouse-input`）を重ねるため、これにblurを掛けないでください。

円盤の背景blurはcompositor側、開閉・選択animationはattos-mouse側です。serviceは `graphical-session.target` に従い、failure時に1秒後にrestartします。`WAYLAND_DISPLAY`・`XDG_RUNTIME_DIR`・`HYPRLAND_INSTANCE_SIGNATURE` をuser managerへ渡すsessionが必要です。

## 操作・診断

`menu` を割り当てたbuttonを1回押すと、カーソル位置（`anchor = "center"` ならmonitor中央）にリングを開きます。開いている間もカーソルは動き、リング中心から見たカーソルの方向で項目を選びます（中央の円の内側は未選択）。左クリックで選択中の項目を実行して閉じ、中央の左クリック・右クリック・同じbuttonの再押下では何もせず閉じます。表示中はそのoutputのクリックをメニューが受け取り、下のwindowへは届きません。`timeout_s` 秒カーソル操作がなければ閉じます。

```sh
systemctl --user status attos-mouse.service
attos-mouse check-config ~/.config/attos-mouse/config.toml
attos-mouse ctl status
attos-mouse ctl features
attos-mouse ctl reload
attos-mouse ctl demo main
attos-mouse ctl haptic SHARP_COLLISION
attos-mouse ctl notify
attos-mouse probe
attos-mouse probe --hidraw /dev/hidraw3
```

`ctl demo` は機器なしでもoverlayを2秒間表示し、コマンド実行・hapticは行いません。`ctl status` で解決後のdesktop/icon/execとwarningsを確認できます。`probe` は通常read-onlyで、`--haptic SHARP_COLLISION` を付けた場合だけ振動を再生します。probe前はdaemon・Solaar/logiopsを停止してください。

## 制約

- standalone Home Managerでは使えません。HM設定がNixOSの`programs.uwsm.package`を読むためです（[導入手順の7](getting-started#7-standalone-home-manager)）。
- 対象は **MX Master 4のみ、Wayland/Hyprlandのみ**。他機器・compositorの動作保証はありません。
- [Solaar](module-solaar)とは同じbuttonをdivertするため排他で、同時enableはassertionで失敗します。logiops等も同時起動しないでください。
- 有効な全HMユーザーにdevice設定が配布されます。同一機器を複数sessionから操作しないでください。
- Bolt/Bluetoothのbutton・SmartShift・hapticは実機で確認が必要です。設定buildの成功は実機動作の確認ではありません。
