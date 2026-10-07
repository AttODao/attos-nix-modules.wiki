# pcmanfm

PCManFMを全Home Manager（HM）ユーザーへ導入し、directoryを開く既定アプリ、desktop entry、アイコンを設定します。現在の作業ツリーを記述しています（moduleはgit HEADにも存在）。

**Scope:** HM。独自moduleの自動依存なし。[Hyprland](module-hyprland)から有効化されます。[userDirs](module-userDirs)とは独立で、単独ではXDG user directoryを作りません。HMの準備は[共通設定](Home)を参照してください。

## Packageとバージョン

`pkgs.pcmanfm`を導入します。Papirusの`system-file-manager.svg`から`pkgs.librsvg`の`rsvg-convert`で256×256 PNGアイコンを生成するため、`pkgs.papirus-icon-theme`と`pkgs.librsvg`もbuildで使用します。

いずれも利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）。アイコン生成derivationに独立したupstream versionはありません。

利用ホストのflakeで`HOST`を置換し、実際に導入されるPCManFMのversionを確認できます。

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.pkgs.pcmanfm.version'
```

## 設定項目

| 独自option | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `modules.pcmanfm.enable` | bool | `false`。有効時の追加必須値なし |

関連する標準HM option（`home-manager.users.<user>`以下）:

- `home.packages`へPCManFM追加、`xdg.enable = true`。
- `xdg.dataFile."applications/pcmanfm.desktop"`へ独自desktop entryを配置。`Exec`はpackage内PCManFMの絶対pathと`%U`、日本語名は「PCMan ファイルマネージャ」。
- `xdg.dataFile."icons/hicolor/256x256/apps/pcmanfm.png"`へ生成iconを配置。
- `xdg.mimeApps.enable = true`、`defaultApplications."inode/directory"`と`"x-directory/normal"`を`pcmanfm.desktop`に設定。

## 設定例

[共通設定](Home)の共有moduleをimport済みのNixOS設定です。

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

`xdg-open /home/alice`や`xdg-mime query default inode/directory`でassociationを確認できます。

移行元（`.dotfiles` `68c1ab04de84`）の保存先差は[userDirs](module-userDirs)で扱います。attodeskは`modules.userDirs.dataDirectory = "/mnt/hdd1";`、attolapは未指定でHMの`home.homeDirectory`に追従します。個別pathや`createDirectories`は標準HM `xdg.userDirs`で通常変更でき、storage mountはconsumerが管理します。

## 設定の注意

- これはPCManFM（`pkgs.pcmanfm`）で、PCManFM-Qtではありません。
- 既存の同名desktop entry、icon、mime設定との衝突を移行前に確認してください。共有設定は全HMユーザーへ適用します。
- GVFS、udisks、mount権限等はこのmodule単独では設定しません。共有HyprlandはGVFSを有効化しますが、外部deviceやnetwork利用の条件はconsumerで確認してください。
- packageは標準`programs.pcmanfm.package`ではなく`home.packages`への直接追加です。別packageの導入だけではdesktop entryの実行先は変わりません。
- MIME既定はリスト全体が`mkDefault`です。例えば`home-manager.users.alice.xdg.mimeApps.defaultApplications."inode/directory" = [ "thunar.desktop" ];`という通常代入で置換でき、共有のPCManFM entryは連結されません。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pcmanfm/default.nix): enableとHM接続。
- [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pcmanfm/home.nix): icon生成、desktop entry置換、MIME設定。
- [pcmanfm.desktop](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pcmanfm/pcmanfm.desktop): entryテンプレート。
- [tests/pcmanfm-user-dirs.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/pcmanfm-user-dirs.nix): MIMEリストの通常置換、Exec、icon derivation、userDirsからの独立・ユーザー別path、activationを評価。mount等の実機動作は別途確認します。
