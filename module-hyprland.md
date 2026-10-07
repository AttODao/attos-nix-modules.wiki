# hyprland

HyprlandのUWSM管理セッション、Lua設定、Noctalia操作、入力・ターミナル・ファイル管理をまとめて設定します。

**Scope:** NixOS + Home Manager（HM）。自動依存は[Noctalia](module-noctalia)、[Fcitx5](module-fcitx5)、[Foot](module-foot)、[PCManFM](module-pcmanfm)、[userDirs](module-userDirs)。Foot経由で[Fonts](module-fonts)も有効です。[Greeter](module-greeter)は別途選択します。flake・HMの前提は[共通設定](Home)を参照してください。

## Packageとバージョン

Hyprland、UWSM、XWayland、portal、dconf、GVFSと各依存moduleのpackageは利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）。HMへ`pkgs.hyprshot`、`neowall.enable`時のみ`pkgs.neowall`を追加します。neowallのshaderはそのpackage内の`neonwave_sunrise.glsl`です（shader名は固定、package versionはホスト依存）。

利用ホストのflakeで`HOST`を置換します。HM側でpackageを変更した場合はそちらも確認してください。

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.config.programs.hyprland.package.version'
```

## 設定項目

独自optionはすべてNixOS側です。

| Option | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `modules.hyprland.enable` | bool | `false` |
| `modules.hyprland.monitors` | list of submodule | `[ {} ]`（下記の要素既定値を適用）。追加必須項目なし |
| `modules.hyprland.neowall.enable` | bool | `false`。Hyprland有効時のみpackage・設定・起動hookを追加 |
| `modules.hyprland.lidSwitch.enable` | bool | `false`。Hyprland有効時のみlogind設定・蓋bindを追加 |

`monitors`の各要素:

| Field | 型 | 既定値 |
| --- | --- | --- |
| `output` | string | `""`（汎用出力） |
| `mode` | string | `"preferred"` |
| `position` | string | `"auto"` |
| `bitdepth` | null または enum（8 / 10） | `null` |
| `cm` | null または string | `null` |

nullのfieldはLuaへ出力しません。指定リストで既定レイアウトを置換し、生成する各monitorへ`scale = 1`を付けます。別scaleが必要なら標準HMの`wayland.windowManager.hyprland.settings.monitor`リストを置換します。

関連する標準option:

- NixOS: `programs.hyprland.enable = true`、`withUWSM = true`、`programs.dconf.enable = true`、`services.gvfs.enable = true`。
- NixOS: `services.logind.settings.Login.HandlePowerKey`・`HandlePowerKeyLongPress`は`"ignore"`。蓋対応時は`HandleLidSwitch`・`HandleLidSwitchExternalPower`・`HandleLidSwitchDocked`も`"ignore"`。
- HM: `home-manager.users.<user>.wayland.windowManager.hyprland`。`enable = true`、`configType = "lua"`、`systemd.enable = false`、`xwayland.enable = true`。`package`・`portalPackage`はNixOSの選択値を`mkDefault`で引き継ぎ、標準HMのpackage/null指定で置換できます。`settings`の調整値は葉・リスト全体が`mkDefault`（Luaの`_type` markerは一塊のまま）なので通常代入で変更できます。
- HM: `xdg.userDirs.pictures`がスクリーンショット先の基準です。

### 主な操作・起動設定

起動hookでFcitx5とGTK/Hyprland portalをuser systemdから開始します。Noctaliaの実効HM `programs.noctalia.systemd.enable` がfalseの場合だけ `uwsm app -t service -- noctalia`を実行し、trueならserviceに任せます。neowallもUWSMで起動します。

| キー | 操作 |
| --- | --- |
| `SUPER + Return` / `E` | footclient / PCManFM |
| `SUPER + Space` / `S` / `Comma` | launcher / control-center / Noctalia settings |
| `SUPER + V` / `Period` | clipboard / emoji launcher |
| `SUPER + K` / `M` | calendar / system panel |
| `SUPER + Escape` / `L` | session panel / lock |
| `SUPER + Shift + D` | 録画切替（Noctaliaの録画を別途有効化） |
| `SUPER + Q` / `F` / `Shift + F` | 閉じる / 最大化 / fullscreen |
| `SUPER + C` / `R` | 中央配置 / float切替 |
| `SUPER + 矢印` / `Shift + 矢印` | focus / window移動 |
| `SUPER + 1..9` / `Shift + 1..9` | workspace切替 / windowを移動 |
| `SUPER + Shift + S` | 領域スクリーンショット |
| 上記に`Alt` / `Ctrl`追加 | window / outputスクリーンショット |
| `SUPER + Shift + R` / `Shift + E` | 設定reload / Hyprland終了 |

`SUPER + mouse`の左右buttonはdrag/resize、wheelはworkspace切替。3本指の水平gestureもworkspace切替です。音量・輝度・media keyはNoctaliaへ送ります。電源buttonはlock、1秒待ち、monitors off。蓋bindは1秒待ってmonitors off/onを送るだけで、サスペンドではありません。

## 設定例

共有moduleを[共通設定](Home)に従いimportしたNixOS設定です。

```nix
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice.home.stateVersion = "25.11"; # 既存値を保持
  modules.hyprland = {
    enable = true;
    monitors = [
      { output = "eDP-1"; mode = "preferred"; position = "0x0"; }
      { output = "DP-1"; mode = "preferred"; position = "1920x0"; }
    ];
    lidSwitch.enable = true; # ノートPCなど、必要な場合のみ
    neowall.enable = true;
  };
  modules.noctalia.screenRecorder.enable = true; # 録画キーを使用する場合
}
```

モニター名・positionは`hyprctl monitors`と実際の配置から決めてください。greeterが必要なら[Greeter](module-greeter)のcursor入力も指定します。

確認した移行元（`.dotfiles` `68c1ab04de84`）のattodeskは、HDMI-A-2 `1920x1080@100` / `0x0`、DP-1 `2560x1440@143.999` / `1920x260`、HDMI-A-1 `1920x1080@60` / `4480x394`。前二つだけ`bitdepth = 10; cm = "hdr";`です。attolapは既定monitor・HDRなしで、`lidSwitch`と`neowall`を有効にします。hardware/GPU設定はconsumerに残します。

## Headless container API

`modules.hyprland.headless`:

| option | 型 | 既定値 |
| --- | --- | --- |
| `enable` | bool | false |
| `outputName` | non-empty string | `"moonlight"` |
| `seatGroup` | non-empty string | `"render"` |
| `inputGroup` | non-empty string | `"input"` |

`hyprland.enable && headless.enable`時だけ、共有moduleが以下を所有します。

- seatd（指定group、`SEATD_VTBOUND=0`）、portal既定hyprland/gtk。
- tmpfilesの`/dev/input`とevent0..63（major 13 / minor 64..127、root / inputGroup、0660）。
- `container-udevd.service`（notify-reload、tmpfiles後、multi-user.target、FD store 512、on-failure）。
- user `hyprland-bootstrap.service`（default.target、UWSM `start -F -e -D Hyprland`、seatd/seat0/headless/VTNR=1環境、always restart、2秒）。
- user `hyprland-headless-output.service`（graphical-session.targetのoneshot/RemainAfterExit）。指定名をsystemdの引数としてescapeし、作成・停止時に削除します。Hyprlandの選択packageを使います。

このAPIはcontainer向けです。ユーザー・linger・group membership/数値ID、GPU/input/uinput/audio device passthrough、monitor mode、firewallをconsumerが保持します。`/dev/snd`には触れません。複数のlingering HMユーザーで同時にbootstrapするとseat/outputを競合させ得るため、consumerが起動ユーザーを限定してください。

```nix
modules.hyprland.headless = { enable = true; outputName = "moonlight"; };
modules.noctalia.systemd = {
  enable = true;
  requires = [ "hyprland-headless-output.service" ];
  after = [ "hyprland-headless-output.service" ];
};
```

Noctaliaの待機は上の公開API、Sunshineの待機は`waitForHeadlessOutput`を使い、consumerにunit実装やcompositor hookを複製しません。無効時はheadless group/出力設定を渡してもunit・tmpfilesを作りません。

## 設定の注意

- 依存先へ通常代入で`false`を書くと競合します。機能選択はNixOS側に集約し、HMを別にimportしません。
- UWSMで管理するためHMのHyprland systemd起動は無効です。Noctaliaのsystemd launcherは共有hookと排他的に動作します。
- Lua対応のHyprland/HMを前提とします。共有flakeが固定するのはHM revisionで、古いホストnixpkgsとの互換性を保証しません。
- `XCURSOR_*`・`HYPRCURSOR_*`のtheme/sizeは設定済みの標準HM `home.pointerCursor.name`・`size`に追従し、未設定なら`Custom-Cursors` / 48です。themeの導入はconsumerの責任で、greeter用packageはユーザーへ自動導入されません。
- スクリーンショットは`${xdg.userDirs.pictures}/Screenshots`相当へ保存し、三つのbindで同じshell-escape済みpathを使います（空白を含むpathも可）。freeze preview付きですがcursorは写りません。共有 `home.activation.ensureHyprlandScreenshotsDir` が `writeBoundary` 後に全HMユーザーの設定済みPictures配下のScreenshotsを0755で作成します。旧laptopの空 `.keep` は不要です。userDirsだけではこの子directoryは作られず、activationは既存画像を上書きしません。
- HDR（`bitdepth = 10; cm = "hdr";`）、GPU、hardware cursor無効化、画面ロック、電源・蓋動作は実機で確認してください。logindが電源キーを無視するため、セッション外で期待どおり扱われるかも確認が必要です。
- 必須のenable・UWSM等は通常優先度のままです。調整用Lua設定の変更に独自passthroughは不要です。録画codec/source・GPU権限は[Noctalia](module-noctalia)とconsumer設定で確認してください。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/hyprland/default.nix): 公開option・依存・HM接続。
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/hyprland/nixos.nix): UWSM・logind・GVFS。
- [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/hyprland/home.nix): Lua、bind、装飾、起動hook、shader。
- [tests/hyprland.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/hyprland.nix): モニター・Lua設定の通常置換、package選択、cursor、空白付き保存先、蓋、neowall、greeterとderivationを評価。実機ログインや描画の検証ではありません。
