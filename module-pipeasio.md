# pipeasio

Wine / ProtonのASIO音声をPipeWireへ接続するPipeASIOと管理GUIを導入し、既存Steam Proton prefixへの登録をHome Manager（HM）activationで行います。scopeはNixOS + HM。[pipewire](module-pipewire)を自動有効化します。

## Packageとバージョン

| Package | バージョン・供給元 |
| --- | --- |
| `attopkgs.pipeasio` | **1.10.0**、`M0n7y5/pipeasio`の`v1.10.0`。hash `sha256-eshgze/3awp0iJBSonUlZ/URXvbJ2cYMC72Ewiuf70I=` |
| 登録helper | `attopkgs.pipeasio-steam-prefixes`（repo内Go、標準libraryのみ）。独立versionなし |
| `pkgs.umu-launcher` / `pkgs.steam` / Wine stable、Qt6、PipeWire等 | 利用ホストのnixpkgsに依存 |

PipeASIOのplatformは`x86_64-linux`のみです。settings panelをbuildし、upstream tests・ARM64 buildは無効です。Protonは対象ゲームの既存runnerを使い、umu runtimeは手動登録時に取得される場合があります。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.pipeasio.enable` | boolean | `false` | Whether to enable shared PipeASIO Steam prefix registration. |

<!-- attos-options:end -->

関連する標準option:

- NixOS `environment.systemPackages`: PipeASIOを導入。
- NixOS `programs.steam.enable`: **自動では有効化しません**。有効な場合だけ`programs.steam.package`をoverrideし、`extraEnv.WINEDLLPATH`へPipeASIOの`lib/wine`を設定。
- HM `home.packages`: `pipeasio-register-steam-prefixes`（PipeASIO本体はsystem packageのみ）。
- HM `home.activation.registerPipeasioSteamPrefixes`: `writeBoundary`後に`--skip-registered --no-runtime-download`付きで実行。
- NixOS `services.pipewire`・`security.rtkit`: 依存moduleで設定。GPU/音声機器・32-bit ALSA等の追加設定は利用側。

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
```

`pipeasio-settings` / `pipeasio-manage`も利用できます。Steamを使わずpackageとGUIだけ導入する場合は`programs.steam.enable`を省略できます。

## 設定の注意

- activationではumu runtimeをダウンロードしません。runtime未取得・runner不明・使用中prefixは延期し、通常は成功終了します。**activation成功だけでは全prefixの登録完了を意味しません**。
- 対象は`pipeasio-manage list`がSteam targetとして返す、起動済み（`pfx`が存在する）prefixだけです。Steam root・libraryの探索はupstream managerに従い、prefixを新規作成しません。インストール済みゲームのないprefixは対象外で、診断表示もしません。
- managerのrunner判定を使い、prefix所有者・DLL symlinkを検査します。現在のregistry CLSIDとDLL内容を読んでskipを判断するため、その確認だけではWineを起動しません。
- `/proc`の同ユーザープロセスから使用中prefixを判定します。未知の読めないプロセスは安全側で延期します。登録中の完全な排他を保証する仕組みではないためゲームを停止してください。
- 登録はruntimeのregistry/DLLを変更します。失敗時は既存DLLを復元しますが、**prefix全体やregistryのrollbackではありません**。
- Steam packageや既存`WINEDLLPATH`のoverrideは利用側設定との競合に注意。PipeWire依存へ通常の`false`を指定すると競合します。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pipeasio/default.nix) / [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pipeasio/nixos.nix) / [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pipeasio/home.nix)。
- [登録helper](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/pi/pipeasio-steam-prefixes)。
- [package](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/pi/pipeasio/package.nix)。
