# linux-wallpaperengine

Steam Wallpaper Engineのassetsを参照して、monitorごとに壁紙を起動するuser serviceを設定します。現在の作業ツリーを記述しています（moduleはgit HEADにも存在）。

**Scope:** Home Manager（HM）。独自moduleの自動依存なし。Steamの有効化、Wallpaper Engineの入手とassets配置はconsumerの責任です。共有flake・HMの準備は[共通設定](Home)を参照してください。

## Packageとバージョン

標準HM `services.linux-wallpaperengine.package`を使用し、`pkgs.linux-wallpaperengine`を`mkDefault`で指定します。利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）。Steam本体・Wallpaper Engine・Workshopデータはこのmoduleでは取得もversion固定もしません。生成する`linux-wallpaperengine-commands`は共有の起動scriptで、独立した固定upstream versionはありません。

利用ホストのflakeで`HOST`・`USER`を置換します。

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.config.home-manager.users.USER.services.linux-wallpaperengine.package.version'
```

## 設定項目

| 独自option | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `modules.linux-wallpaperengine.enable` | bool | `false` |
| `modules.linux-wallpaperengine.wallpapers` | list of submodule | `[]`。実際に表示するには要素を指定 |
| `wallpapers.*.monitor` | string | 既定値なし。リスト要素を作る場合に必須 |
| `wallpapers.*.wallpaper` | string | 既定値なし。リスト要素を作る場合に必須。Workshop IDまたは壁紙directory path |

共有リストから生成する標準HM wallpaperは`scaling = "fill"`です。別scalingなどの調整は標準HM optionを使います。
関連する標準HM option（`home-manager.users.<user>`以下）:

- `services.linux-wallpaperengine.{enable,package,assetsPath,audio,fps,extraOptions,wallpapers}`。
- `audio.silent = true`、`audio.processing = false`は`mkDefault`。
- `assetsPath`の既定は`${home.homeDirectory}/.local/share/Steam/steamapps/common/wallpaper_engine/assets`相当。通常のpath/null指定がlauncherに反映されます。
- `package`・`wallpapers`も`mkDefault`で、ユーザー別の通常代入で置換できます。標準wallpaperの`scaling`・`clamp`・`extraOptions`・`wallpaper`・`playlist`を使用できます。
- `systemd.user.services.linux-wallpaperengine.Service.ExecStart`は`mkForce`で共有scriptに置換しますが、scriptは有効な標準HM設定から生成します。
- 同serviceのcursor環境変数は設定済みHM `home.pointerCursor.name`・`size`に追従（未設定時`Custom-Cursors` / 48）。環境変数リストも`mkDefault`です。

## 設定例

[共通設定](Home)の共有moduleをimportしたNixOS設定です。Steamや壁紙データはユーザーの環境で事前準備してください。

```nix
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice.home.stateVersion = "25.11"; # 既存値を保持
  modules.linux-wallpaperengine = {
    enable = true;
    wallpapers = [
      { monitor = "HDMI-A-2"; wallpaper = "2270407932"; }
      { monitor = "DP-1"; wallpaper = "2540151267"; }
      { monitor = "HDMI-A-1"; wallpaper = "1810612745"; }
    ];
  };
}
```

これは移行元（`.dotfiles` `68c1ab04de84`）のattodeskの配置です。attolapでは本機能を有効化していません。ID・monitorは実環境に合わせます。ユーザー別のnative置換例:

```nix
home-manager.users.alice.services.linux-wallpaperengine = {
  assetsPath = "/home/alice/My Assets";
  wallpapers = [
    { monitor = "DP-1"; wallpaper = "/home/alice/wallpapers/local"; scaling = "fit"; }
  ];
};
```

`systemctl --user status linux-wallpaperengine.service`で起動を確認できます。

## 設定の注意

- Steam libraryが別directoryなら標準HMの`assetsPath`を変更します。launcherは選択package、assets、audio（silent/volume/automute/processing）、fps、共通extraOptionsと各wallpaperの設定を参照し、shell引数をescapeします。
- 各壁紙をbackground起動し、最後に`wait`します。通常のHM起動commandではなく共有launcherを使う構成です。
- 空リストは壁紙を起動しません。monitor名、Wayland/X11 backend、GPU、壁紙形式の対応を実機で確認してください。
- 設定は全HMユーザーへ配布されます。固定の絶対pathを指定すると他ユーザーにも同じpathを参照させます。未指定assets pathは各ユーザーのHOMEへ追従します。
- `Custom-Cursors`は環境変数のみでthemeを導入しません。[Hyprland](module-hyprland)のneowallなど別壁紙描画と同一outputで競合しないよう選択してください。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/linux-wallpaperengine/default.nix): wallpaperの型と公開option。
- [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/linux-wallpaperengine/home.nix): assets導出、shell引数のescape、複数起動script、service置換。
- [tests/linux-wallpaperengine.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/linux-wallpaperengine.nix): native package/assets/audio/fps/extras/wallpapers/playlistの置換によるExecStart derivation変更、cursor、unitとactivationを評価。実際の壁紙描画は未検証です。
