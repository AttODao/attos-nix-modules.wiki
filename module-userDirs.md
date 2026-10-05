# userDirs

XDG user directoriesを各ユーザーのHOMEまたは指定したruntime保存先から導出し、activationでdirectoryを作成します。現在の作業ツリーを記述しています（moduleはgit HEADにも存在）。

**Scope:** Home Manager（HM）。独自moduleの自動依存なし。[Hyprland](module-hyprland)から自動有効化されます。[PCManFM](module-pcmanfm)とは独立した機能です。共有flake・HMの準備は[共通設定](Home)を参照してください。

## Packageとバージョン

専用custom package・OCI imageはありません。標準HMの`xdg.userDirs`が設定生成とactivationを担当し、通常はホストの`pkgs.xdg-user-dirs`等を利用します。関連toolは利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）。

利用ホストのflakeで`HOST`・`USER`を置換して関連toolのversionを確認できます（標準optionでpackageをnullにした場合は導入されません）。

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.config.home-manager.users.USER.xdg.userDirs.package.version'
```

## 設定項目

| 独自option | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `modules.userDirs.enable` | bool | `false` |
| `modules.userDirs.homeDirectory` | null または `strMatching "/.*"` | `null`。有効時は各ユーザーの`home.homeDirectory`を使用 |
| `modules.userDirs.dataDirectory` | null または `strMatching "/.*"` | `null`。有効時は解決後の`homeDirectory`に追従 |

追加必須入力はありません。指定する場合は**引用符付き絶対path文字列**（`"/mnt/data"`）です。Nix path literal（`/mnt/data`）・相対pathは型エラーになります。

関連する標準HM option（`home-manager.users.<user>`以下）:

- `xdg.enable = true`、`xdg.userDirs.enable = true`、`createDirectories = true`。
- `xdg.userDirs.{desktop,documents,download,music,pictures,publicShare,templates,videos}`を以下のpathに設定。
- `home.homeDirectory`はNixOSのユーザー定義由来。独自`homeDirectory`はこの値自体を変更しません。
- `xdg.userDirs.package`は標準で`pkgs.xdg-user-dirs`。`projects`・`extraConfig`も標準HMで追加調整できます。共有moduleは`projects`を指定しないため標準の`${HOME}/Projects`も既定で作成対象です。
- `xdg.userDirs.setSessionVariables`はHM stateVersionが26.05未満なら既定true、26.05以降はfalse。path取得は`xdg-user-dir PICTURES`など、または`user-dirs.dirs`を参照してください。

| 標準field | 基準directory | 末尾 |
| --- | --- | --- |
| `desktop` | homeDirectory | `Desktop` |
| `publicShare` | homeDirectory | `Public` |
| `templates` | homeDirectory | `Templates` |
| `documents` | dataDirectory | `Documents` |
| `download` | dataDirectory | `Downloads` |
| `music` | dataDirectory | `Music` |
| `pictures` | dataDirectory | `Pictures` |
| `videos` | dataDirectory | `Videos` |

## 設定例

### HOMEへ配置

[共通設定](Home)の共有moduleをimport済みのNixOS設定です。未指定なら各ユーザーのHOMEに別々にdirectoryを作ります。

```nix
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice.home.stateVersion = "25.11"; # 既存値を保持
  modules.userDirs.enable = true;
}
```

### dataの保存先を分離

外部mount・owner・権限をconsumerで準備した上で指定します。Desktop/Public/TemplatesはHOMEのままです。

```nix
{
  modules.userDirs = {
    enable = true;
    dataDirectory = "/mnt/data/alice";
  };
}
```

ユーザーごとに保存先を変える場合は全ユーザー共通の独自optionではなく標準HM optionを使います。共有の通常優先度設定との衝突を避けるため`mkForce`で置換します。

```nix
{ lib, ... }:
{
  home-manager.users.alice.xdg.userDirs.pictures = lib.mkForce "/srv/alice/Pictures";
  home-manager.users.bob.xdg.userDirs.pictures = lib.mkForce "/srv/bob/Pictures";
}
```

この最後の例を使う場合は両ユーザーをNixOS/HMへ登録し、保存先の所有権も準備してください。

## 設定の注意

- storageのmount、権限、既存ファイル移動は行いません。pathを変えても旧directoryのデータは自動移行・削除されません。
- 標準HMは`$XDG_CONFIG_HOME/user-dirs.dirs`をread-onlyで生成し、`user-dirs.conf`の自動更新を無効化します。GUIからのpath変更ではなくNixへ設定してください。
- `homeDirectory`だけを指定するとdata側も同じ値に追従します。これは実際のログインHOMEの変更ではありません。
- 共通`dataDirectory`などは全HMユーザーに適用されます。複数ユーザーで同一pathにすると共有データ・権限競合の危険があります。必要なら標準HMでユーザーごとに調整してください。
- 実データをNix storeへ取り込ませないため、path literalを受け付けません。秘密や可変データを`home.file`で初期化する処理もありません。
- [Hyprland](module-hyprland)のスクリーンショットは`pictures/Screenshots`、[Noctalia](module-noctalia)の録画は`videos/Recordings`へ追従します。ここではXDG基底directoryだけを作成し、Screenshotsの`.keep`等は配置しません。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/userDirs/default.nix): 3項目のAPI、絶対文字列型、HM接続。
- [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/userDirs/home.nix): HOME/dataの導出とXDG設定。
- [tests/pcmanfm-user-dirs.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/pcmanfm-user-dirs.nix): 既定、移設、path literal拒否、PCManFMからの独立、複数ユーザー、activationを評価。実際のmount・データ移行は未検証です。
