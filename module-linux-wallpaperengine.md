# linux-wallpaperengine

Steam Wallpaper Engineのassetsを参照して、monitorごとに壁紙を起動するuser serviceを設定します。

**Scope:** Home Manager（HM）。独自moduleの自動依存なし。Steamの有効化、Wallpaper Engineの入手とassets配置はconsumerの責任です。

## Noctalia W Engineを使う場合

Noctaliaのpanelで操作する場合は[Noctalia](module-noctalia)の`modules.noctalia.wallpaperEngine`を選び、この旧moduleは無効のままにします。壁紙の割り当て・再生設定はW Engineのpanelがstate（`data.json`）として持ち、Nixでは宣言しません。旧moduleはW Engineを使わない構成向けのopt-inとして残します。

両moduleの同時有効化はassertionで禁止します。W Engineのserviceは起動時に`pkill linux-wallpaper`を実行し、旧HM serviceのprocessも停止するためです。Noctaliaの壁紙描画は外部壁紙使用時に既定で無効になります。

## Packageとバージョン

標準HM `services.linux-wallpaperengine.package`（既定`pkgs.linux-wallpaperengine`）を使用します。Steam本体・Wallpaper Engine・Workshopデータはこのmoduleでは取得もversion固定もしません。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.linux-wallpaperengine.enable` | boolean | `false` | Whether to enable linux-wallpaperengine. |
| `modules.linux-wallpaperengine.wallpapers.*.monitor` | string | — | Monitor on which to display the wallpaper. |
| `modules.linux-wallpaperengine.wallpapers.*.wallpaper` | string | — | Steam Workshop ID or path to the wallpaper directory. |

<!-- attos-options:end -->

共有リストから生成する標準HM wallpaperは`scaling = "fill"`です。別scalingなどの調整は標準HM optionを使います。
関連する標準HM option（`home-manager.users.<user>`以下）:

- `services.linux-wallpaperengine.{enable,package,assetsPath,audio,fps,extraOptions,wallpapers}`。
- `audio.silent = true`、`audio.processing = false`は`mkDefault`。
- `assetsPath`の既定は`${home.homeDirectory}/.local/share/Steam/steamapps/common/wallpaper_engine/assets`相当。通常のpath/null指定が標準serviceに反映されます。
- `wallpapers`も`mkDefault`で、ユーザー別の通常代入で置換できます。標準wallpaperの`scaling`・`clamp`・`extraOptions`・`wallpaper`・`playlist`を使用できます。
- `enable`は共有リストが空でない場合に`mkDefault`でtrue。起動commandは標準HMのまま（1プロセスに全monitorの`--screen-root`を渡し、`Restart=on-failure`）。共有側はunitに`Requisite=graphical-session.target`を足し、logout後の再起動で表示の無いまま起動しないようにします。
- 同serviceへcursor環境変数は設定しません。cursor theme/sizeはsystemd user sessionの環境（[desktop-theme](module-desktop-theme)の`systemd.user.sessionVariables`等）を継承します。

## 設定例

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

ユーザー別のnative置換例:

```nix
home-manager.users.alice.services.linux-wallpaperengine = {
  assetsPath = "/home/alice/My Assets";
  wallpapers = [
    { monitor = "DP-1"; wallpaper = "/home/alice/wallpapers/local"; scaling = "fit"; }
  ];
};
```

## 設定の注意

- Steam libraryが別directoryなら標準HMの`assetsPath`を変更します。
- 共有リストが空なら標準serviceを有効化しません。ユーザー別の標準HM `wallpapers`だけを使う場合は、そのユーザーで`services.linux-wallpaperengine.enable = true`も指定します。
- 設定は全HMユーザーへ配布されます。固定の絶対pathを指定すると他ユーザーにも同じpathを参照させます。未指定assets pathは各ユーザーのHOMEへ追従します。
- `Custom-Cursors`は環境変数のみでthemeを導入しません。[Hyprland](module-hyprland)のneowallなど別壁紙描画と同一outputで競合しないよう選択してください。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/linux-wallpaperengine/default.nix): wallpaperの型と公開option。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/linux-wallpaperengine/home.nix): 標準HM serviceへの既定値。
