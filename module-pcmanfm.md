# pcmanfm

PCManFMを全Home Manager（HM）ユーザーへ導入し、directoryを開く既定アプリ、desktop entry、アイコンを設定します。

**Scope:** HM。独自moduleの自動依存なし。共有moduleからは自動で有効化されません（[Hyprland](module-hyprland)・[Steam](module-steam)は[Yazi](module-yazi)を有効化します）。[userDirs](module-userDirs)とは独立で、単独ではXDG user directoryを作りません。

## Packageとバージョン

`pkgs.pcmanfm`を導入します。Papirusの`system-file-manager.svg`から`pkgs.librsvg`の`rsvg-convert`で256×256 PNGアイコンを生成するため、`pkgs.papirus-icon-theme`と`pkgs.librsvg`もbuildで使用します。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.pcmanfm.enable` | boolean | `false` | Whether to enable shared PCManFM configuration. |

<!-- attos-options:end -->

関連する標準HM option（`home-manager.users.<user>`以下）:

- `home.packages`へPCManFM追加、`xdg.enable = true`。
- `xdg.dataFile."applications/pcmanfm.desktop"`へ独自desktop entryを配置。`Exec`はpackage内PCManFMの絶対pathと`%U`、日本語名は「PCMan ファイルマネージャ」。
- `xdg.dataFile."icons/hicolor/256x256/apps/pcmanfm.png"`へ生成iconを配置。
- `xdg.mimeApps.enable = true`、`defaultApplications."inode/directory"`と`"x-directory/normal"`を`pcmanfm.desktop`に設定。

## 設定例

```nix
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice.home.stateVersion = "25.11"; # 既存値を保持
  modules.pcmanfm.enable = true;
  modules.userDirs.enable = true; # Desktop等も宣言する場合。必須ではない
  services.gvfs.enable = true; # network/trash等が必要な場合
}
```

XDG保存先を別diskへ置く場合は[userDirs](module-userDirs)の`modules.userDirs.dataDirectory`（例`"/mnt/hdd1"`）を指定します。未指定ならHMの`home.homeDirectory`に追従します。

## 設定の注意

- これはPCManFM（`pkgs.pcmanfm`）で、PCManFM-Qtではありません。
- 共有設定は全HMユーザーへ適用します。
- GVFS、udisks、mount権限等はこのmodule単独では設定しません。共有HyprlandはGVFSを有効化します。
- packageは標準`programs.pcmanfm.package`ではなく`home.packages`への直接追加です。別packageの導入だけではdesktop entryの実行先は変わりません。
- MIME既定はリスト全体が`mkDefault`です。例えば`home-manager.users.alice.xdg.mimeApps.defaultApplications."inode/directory" = [ "thunar.desktop" ];`という通常代入で置換でき、共有のPCManFM entryは連結されません。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pcmanfm/default.nix): enableとHM接続。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pcmanfm/home.nix): icon生成、desktop entry置換、MIME設定。
- [pcmanfm.desktop](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pcmanfm/pcmanfm.desktop): entryテンプレート。
