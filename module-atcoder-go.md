# atcoder-go

AtCoder向けGo・direnv・CLIとproject scaffoldを全Home Manager（HM）ユーザーへ設定します。**Scope:** HM。自動依存は[Zsh](module-zsh)（NixOS + HM）。

## Packageとバージョン

| package / source | バージョン・固定方法 |
| --- | --- |
| Go、gopls、devenv、direnv、nix-direnv | ホストのnixpkgs依存。global Goは標準HMの`programs.go.package`、scaffold使用時の`atcoder-go`は`projectGoPackage` |
| `attopkgs.atcoder-cli` / Tatamo/atcoder-cli | 2.2.0、GitHub `v2.2.0`。source hashとnpmDepsHash固定 |
| `attopkgs.atcoder-oj` | ホストのonline-judge-tools/API clientへAtCoderのMiB表記対応patch |
| `attopkgs.atcoder-aclogin` / key-moon/aclogin | 0.2.1、revision `e461311c0326578b16d1488be84261f4b24f6134` とhash固定 |
| `attopkgs.atcoder-go` / bundled CLI | repo内Go source（標準libraryのみ）。ホストは共有builder、projectのdevenvは同じsourceを`buildGoModule`で構築 |
| project assets | 共有`modules/atcoder-go/assets/`に同梱 |

toolchain pinはconsumerの固定nixpkgs/overlayから渡します。scaffoldの`devenv.yaml`にあるrolling/unstable inputsとruntimeの`go get`があるため、moduleのpinだけではproject依存を固定しません。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.atcoder-go.devenv.enable` | boolean | `true` | Install devenv for every HM user. The project scaffold needs it; disable on hosts that supply their own. |
| `modules.atcoder-go.enable` | boolean | `false` | Whether to enable shared AtCoder Go tools and commands. |
| `modules.atcoder-go.projectAssets` | null or absolute path | `./assets` | Complete project scaffold (CLI source, templates and devenv definitions) that `atcoder-go init`/`sync` write into a project; defaults to the bundled one. Null disables scaffolding, and init/sync use go.mod as recorded. |
| `modules.atcoder-go.projectGoPackage` | package | `pkgs.go` | Go toolchain the `atcoder-go` command uses while a project scaffold is set; without one it uses each user's `programs.go.package`. |

<!-- attos-options:end -->

標準HMの`programs.go.enable`・`programs.direnv.enable`・`programs.direnv.nix-direnv.enable`を既定true（`mkDefault`）にします。Goのpackageやnix-direnvの有無は標準HMで上書きします。`GOTOOLCHAIN=local`で暗黙のtoolchain downloadを使いません。

```nix
{ pkgs, ... }:
{
  users.users.alice.isNormalUser = true;
  users.users.alice.shell = pkgs.zsh;
  modules.home-manager.users = [ "alice" ];
  modules.atcoder-go = {
    enable = true;
    projectGoPackage = pkgs.go_1_25;
  };
  home-manager.users.alice.home.stateVersion = "25.11";
}
```

## Bundled project scaffold

`atcoder-go init`は`.atcoder/`（CLI source・template・Nix derivation）、`devenv.nix`、`devenv.yaml`、`.envrc`、`.gitignore`と`library/`を用意します。既存template/devenv定義を上書きせず、通常の既存`.envrc`も保持します。`source_env .atcoder-go.env`を含む`.envrc`だけはbundledの`.envrc`へ置換し、`.atcoder-go.env`を削除します。

```sh
mkdir -p ~/projects/contest && cd ~/projects/contest
atcoder-go init
direnv allow
atcoder-go version
```

- init/syncはGo targetを`1.25.1`へ設定し、gods・gonum・gostl・immutable・x/exp・ac-library-goを`go get`します。network accessとproject書き込みがあり、既存依存も更新し得ます。
- subcommandは`init`・`sync`・`version`・`new <contest>`（acc newで全taskとGo template）・`test`（library結合・build・oj test）・`submit`（結合した単一sourceを確認付きでsubmit）・`snippet`（結合のみ）・`login`（aclogin）。devenv内の`acn`・`act`・`acs`・`ats`・`aclogin-atcoder`は、accの設定をproject内に置いてそれぞれ`new`・`test`・`submit`・`snippet`・`login`を呼ぶaliasです。提出languageは既定`go 1.25.1`、`ATCODER_GO_LANGUAGE`で調整できます。
- HMの`atcoder-go`は`ATCODER_PROJECT_ASSETS`と`ATCODER_GO_BIN_DIR`を埋め込んだbinary wrapperです。独自assetsは`atcoder/`・`devenv.nix`・`devenv.yaml`・`envrc`・`gitignore`を含む必要があります。
- `.atcoder/`のないproject（`projectAssets = null`のinitを含む）では、initはgo.mod・direnv ignore・`.envrc`だけを用意し、syncは記録済み依存のdownloadだけを行います。`login`はojとaccの既定cookie pathを0700の親directoryで用意してacloginへ渡し、devenv内ではproject側のacc sessionをそのcookieへsymlinkします。旧`atcoder-init`・`atcoder-sync`・`go-run`・`acc-login`は廃止しました（`go run .`は`GOTOOLCHAIN=local`のsession変数で直接使えます）。既存projectの`.atcoder/scripts`は削除しません。

認証・cookie・履歴は同梱しません。実行時の`~/.local/share/online-judge-tools/cookie.jar`と`~/.config/atcoder-cli-nodejs/session.json`の保護、project内の生成設定・go.mod/go.sum・devenv.lockの確認はconsumer責任です。Zsh有効化はログインshell変更ではありません。

## 実装

- [module](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/atcoder-go/default.nix) / [HM](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/atcoder-go/home.nix) / [assets](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/atcoder-go/assets) / [CLI source](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/atcoder-go/assets/atcoder/cli) / [host package](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/at/atcoder-go/package.nix)。
