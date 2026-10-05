# pipeasio

Wine / ProtonのASIO音声をPipeWireへ接続するPipeASIOと管理GUIを導入し、既存Steam Proton prefixへの登録をHome Manager（HM）activationで行います。scopeはNixOS + HM。[pipewire](module-pipewire)を自動有効化します。

[共通設定](Home)の共有flake import・HM設定が前提です。現在の作業ツリーを記載しています。

## Packageとバージョン

| Package | バージョン・供給元 |
| --- | --- |
| `attopkgs.pipeasio` | **1.10.0**、`M0n7y5/pipeasio`の`v1.10.0`。hash `sha256-eshgze/3awp0iJBSonUlZ/URXvbJ2cYMC72Ewiuf70I=` |
| 登録helper | repoの`register-steam-prefixes.py`を包装。独立versionなし |
| `pkgs.umu-launcher` / `pkgs.python3` / `pkgs.steam` / Wine stable、Qt6、PipeWire等 | 利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない） |

PipeASIOのplatformは`x86_64-linux`のみです。settings panelをbuildし、upstream tests・ARM64 buildは無効です。Protonは対象ゲームの既存runnerを使い、umu runtimeは手動登録時に取得される場合があります。OCI imageはありません。

利用側flakeでの確認例（`HOST`は構成名）:

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.pkgs.umu-launcher.version'
```

## 設定項目

| 独自option | 型 | 既定値 | 必須条件 |
| --- | --- | --- | --- |
| `modules.pipeasio.enable` | boolean | `false` | 使用時に`true` |

関連する標準option:

- NixOS `environment.systemPackages`: PipeASIOを導入。
- NixOS `programs.steam.enable`: **自動では有効化しません**。有効な場合だけ`programs.steam.package`をoverrideし、`extraEnv.WINEDLLPATH`へPipeASIOの`lib/wine`を設定。
- HM `home.packages`: PipeASIOと`pipeasio-register-steam-prefixes`。
- HM `home.activation.registerPipeasioSteamPrefixes`: `writeBoundary`後に`--skip-registered --no-runtime-download`付きで実行。
- NixOS `services.pipewire`・`security.rtkit`: 依存moduleで設定。GPU/音声機器・32-bit ALSA等の追加設定は利用側。

`STEAM_ROOTS`環境変数（colon区切り）はhelperの探索root追加用で、独自Nix optionではありません。

## 設定例

共有flakeをimportしたゲーム用ホスト:

```nix
{ lib, ... }:
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice.home.stateVersion = "25.11";
  modules.pipeasio.enable = true;

  # Steam・GPU・license許可は利用側。対象packageはホストに合わせる。
  programs.steam.enable = true;
  hardware.graphics.enable = true;
  nixpkgs.config.allowUnfreePredicate = pkg:
    builtins.elem (lib.getName pkg) [ "steam" "steam-original" "steam-unwrapped" "steam-run" ];
}
```

ゲームを一度起動してProton prefixを作成し、全Wine/Protonアプリを終了してから登録します。

```sh
pipeasio-register-steam-prefixes --skip-registered
# 追加rootが必要な場合
STEAM_ROOTS=/mnt/games/Steam pipeasio-register-steam-prefixes --skip-registered
```

`pipeasio-settings` / `pipeasio-manage`も利用できます。Steamを使わずpackageとGUIだけ導入する場合は`programs.steam.enable`を省略できます。

## 設定の注意

- activationではumu runtimeをダウンロードしません。runtime未取得・runner不明・使用中prefixは延期し、通常は成功終了します。**activation成功だけでは全prefixの登録完了を意味しません**。
- 通常rootは`~/.local/share/Steam`、`~/.steam/steam`、Flatpak Steamのdata/Steamと`libraryfolders.vdf`です。既存の数値AppIDディレクトリの`pfx`のみ探索し、prefixを新規作成しません。
- managerのrunner判定を使い、prefix所有者・DLL symlinkを検査します。現在のregistry CLSIDとDLL内容を読んでskipを判断するため、その確認だけではWineを起動しません。
- `/proc`の同ユーザープロセスから使用中prefixを判定します。未知の読めないプロセスは安全側で延期します。登録中の完全な排他を保証する仕組みではないためゲームを停止してください。
- 登録はruntimeのregistry/DLLを変更します。失敗時は既存DLLを復元しますが、**prefix全体やregistryのrollbackではありません**。バックアップは利用側の責務です。
- Steam packageや既存`WINEDLLPATH`のoverrideは利用側設定との競合に注意。PipeWire依存へ通常の`false`を指定すると競合します。音声latency・ルーティング・実機確認は利用側で行います。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pipeasio/default.nix) / [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pipeasio/nixos.nix) / [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pipeasio/home.nix)。
- [登録script](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pipeasio/register-steam-prefixes.py) / [実行可能テスト](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pipeasio/test-register-steam-prefixes.py)。
- [package](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/pipeasio.nix) / [評価テスト](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/pipeasio.nix)。

scriptの検証コマンドはrepo rootで`python3 modules/pipeasio/test-register-steam-prefixes.py`です。一時prefixとmock実行で検証し、実機のASIO動作は別途確認します。
