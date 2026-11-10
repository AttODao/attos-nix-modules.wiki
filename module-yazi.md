# yazi

ターミナルファイルマネージャYaziを全Home Manager（HM）ユーザーへ導入し、Footで開くdesktop entry、directoryを開く既定アプリ、アイコンを設定します。

**Scope:** HM。自動依存は[Foot](module-foot)（Foot経由で[Fonts](module-fonts)）。[Hyprland](module-hyprland)と[Steam](module-steam)から有効化されます。[userDirs](module-userDirs)とは独立で、単独ではXDG user directoryを作りません。

## Packageとバージョン

HMの`programs.yazi.package`（標準では`pkgs.yazi`）を使用します。Papirusの`system-file-manager.svg`から`pkgs.librsvg`の`rsvg-convert`で256×256 PNGアイコンを生成するため、`pkgs.papirus-icon-theme`と`pkgs.librsvg`もbuildで使用します。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.yazi.enable` | boolean | `false` | Whether to enable shared Yazi configuration. |

<!-- attos-options:end -->

関連する標準HM option（`home-manager.users.<user>`以下）:

- `programs.yazi.enable = true`。shell wrapper・keymap・themeなどは標準`programs.yazi.*`で調整します。
- `xdg.enable = true`。
- `xdg.dataFile."applications/yazi.desktop"`へ独自desktop entryを配置し、package同梱のentry（`Terminal=true`）を置き換えます。`Exec`は`programs.foot.package`の`footclient --app-id=yazi`と`programs.yazi.package`のYaziの絶対path、引数は`%f`です。app-idが`yazi`なので、Noctalia dockなどで起動中のwindowとentryが対応します。
- `xdg.dataFile."icons/hicolor/256x256/apps/yazi.png"`へ生成iconを配置。
- `xdg.mimeApps.enable = true`、`defaultApplications."inode/directory"`と`"x-directory/normal"`を`yazi.desktop`に設定。

## 設定例

```nix
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice.home.stateVersion = "25.11"; # 既存値を保持
  modules.yazi.enable = true;
  modules.noctalia.dock.pinned = [ "footclient" "yazi" ]; # dockへ固定する場合
}
```

## 設定の注意

- desktop entryと`SUPER + E`（[Hyprland](module-hyprland)）は`footclient`を使うため、Foot serverが起動している必要があります。Foot serverは[Foot](module-foot)が有効化します。
- 共有設定は全HMユーザーへ適用します。
- GVFS、udisks、mount権限等はこのmodule単独では設定しません。
- MIME既定はリスト全体が`mkDefault`です。例えば`home-manager.users.alice.xdg.mimeApps.defaultApplications."inode/directory" = [ "pcmanfm.desktop" ];`という通常代入で置換できます。
- [PCManFM](module-pcmanfm)のmoduleは残っており、`modules.pcmanfm.enable = true;`で併用できます。両方を有効にするとMIME既定が連結されるため、優先するentryを明示してください。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/yazi/default.nix): enable、Foot依存、HM接続。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/yazi/home.nix): Yazi有効化、icon生成、desktop entry置換、MIME設定。
- [yazi.desktop](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/yazi/yazi.desktop): entryテンプレート。
