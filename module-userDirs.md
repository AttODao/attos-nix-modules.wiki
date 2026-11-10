# userDirs

XDG user directoriesを各ユーザーのHOMEまたは指定したruntime保存先から導出し、activationでdirectoryを作成します。

**Scope:** Home Manager（HM）。独自moduleの自動依存なし。[Hyprland](module-hyprland)から自動有効化されます。[Yazi](module-yazi)・[PCManFM](module-pcmanfm)とは独立した機能です。

## Packageとバージョン

専用custom package・OCI imageはありません。標準HMの`xdg.userDirs`が設定生成とactivationを担当し、通常はホストの`pkgs.xdg-user-dirs`等を利用します。関連toolは利用ホストのnixpkgsに依存。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.userDirs.dataDirectory` | null or string matching the pattern /.* | `each user's home.homeDirectory` | Quoted absolute runtime directory for Documents, Downloads, Music, Pictures and Videos; not a Nix source path. |
| `modules.userDirs.enable` | boolean | `false` | Whether to enable shared XDG user directories. |

<!-- attos-options:end -->

追加必須入力はありません。指定する場合は**引用符付き絶対path文字列**（`"/mnt/data"`）です。Nix path literal（`/mnt/data`）・相対pathは型エラーになります。

関連する標準HM option（`home-manager.users.<user>`以下）:

- `xdg.enable = true`、`xdg.userDirs.enable = true`、`createDirectories = true`。
- `xdg.userDirs.{documents,download,music,pictures,videos}`を以下のpathに設定。`desktop`・`publicShare`・`templates`はHMの既定（HOME直下の`Desktop`・`Public`・`Templates`）のままです。
- `home.homeDirectory`はNixOSのユーザー定義由来で、常にHOME側の基準です。共有moduleに別のHOME aliasはありません。
- 共有moduleは`projects`を指定しないため標準の`${HOME}/Projects`も既定で作成対象です。

| 標準field | 基準directory | 末尾 |
| --- | --- | --- |
| `documents` | dataDirectory | `Documents` |
| `download` | dataDirectory | `Downloads` |
| `music` | dataDirectory | `Music` |
| `pictures` | dataDirectory | `Pictures` |
| `videos` | dataDirectory | `Videos` |

## 設定例

### HOMEへ配置

未指定なら各ユーザーのHOMEに別々にdirectoryを作ります。

```nix
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice.home.stateVersion = "25.11"; # 既存値を保持
  modules.userDirs.enable = true;
}
```

### dataの保存先を分離

Desktop/Public/TemplatesはHOMEのままです。

```nix
{
  modules.userDirs = {
    enable = true;
    dataDirectory = "/mnt/data/alice";
  };
}
```

ユーザーごとに保存先を変える場合は全ユーザー共通の独自optionではなく標準HM optionを使います。各pathと`createDirectories`は`mkDefault`なので通常代入で置換できます。

```nix
{
  home-manager.users.alice.xdg.userDirs.pictures = "/srv/alice/Pictures";
  home-manager.users.bob.xdg.userDirs.pictures = "/srv/bob/Pictures";
}
```

## 設定の注意

- 共通`dataDirectory`などは全HMユーザーに適用されます。複数ユーザーで同一pathにすると共有データ・権限競合の危険があります。
- 実データをNix storeへ取り込ませないため、path literalを受け付けません。
- [Hyprland](module-hyprland)のスクリーンショットは`pictures/Screenshots`、[Noctalia](module-noctalia)の録画は`videos/Recordings`へ追従します。userDirsはXDG基底directoryだけを作成します。Screenshotsは保存時にNoctaliaが作成し、Recordingsは共有Noctaliaの録画有効時に標準HM `systemd.user.tmpfiles.rules`が作成します。consumerの空 `.keep` は不要です。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/userDirs/default.nix): 2項目のAPI、絶対文字列型、HM接続。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/userDirs/home.nix): HOME/dataの導出とXDG設定。
