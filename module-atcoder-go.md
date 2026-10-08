# atcoder-go

AtCoder向けGo・direnv・CLIとproject scaffoldを全Home Manager（HM）ユーザーへ設定します。**Scope:** HM。自動依存は[Zsh](module-zsh)（NixOS + HM）。旧module名`atcoder`は`atcoder-go`へ変更しました。

導入は[共通設定](Home)。ユーザー・shell・stateVersion・既存project・認証状態はconsumerが所有します。

## Packageとバージョン

| package / source | バージョン・固定方法 |
| --- | --- |
| Go、gopls、devenv、direnv、nix-direnv | ホストのnixpkgs依存。global Goは`goPackage`、project wrapperは`projectGoPackage` |
| `attopkgs.atcoder-cli` / Tatamo/atcoder-cli | 2.2.0、GitHub `v2.2.0`。source hashとnpmDepsHash固定 |
| `attopkgs.atcoder-oj` | ホストのonline-judge-tools/API clientへAtCoderのMiB表記対応patch |
| `attopkgs.atcoder-aclogin` / key-moon/aclogin | 0.2.1、revision `e461311c0326578b16d1488be84261f4b24f6134` とhash固定 |
| bundled `atcoder-snippet` | 0.1.1、Go標準libraryだけでlibraryと提出sourceを結合 |
| project assets | 共有`modules/atcoder-go/assets/`に同梱。consumerの元scaffoldを内容・pin変更なしで移動 |

共有flakeはnixpkgsを固定しません。toolchain pinはconsumerの固定nixpkgs/overlayから渡します。scaffoldの`devenv.yaml`にあるrolling/unstable inputsと、runtimeの`go get`は従来どおりで、moduleのpinだけではproject依存を固定しません。

## 設定項目

| `modules.atcoder-go`のoption | 型 | 既定値・条件 |
| --- | --- | --- |
| `enable` | bool | `false`。追加必須optionなし |
| `goPackage` | package | `pkgs.go`。全HMユーザーのglobal Go |
| `nixDirenv.enable` | bool | `true`。direnv自体は有効のままnix-direnvを選択 |
| `projectAssets` | null or path | moduleの`./assets`。独自のcomplete scaffoldへ上書き可能。nullなら最小helperのみ |
| `projectGoPackage` | package | `goPackage`。project wrapperのtoolchain |

標準HMの`programs.go.enable`・`programs.direnv.enable`・Zsh integrationは既定true。`GOTOOLCHAIN=local`で暗黙のtoolchain downloadを使いません。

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

`atcoder-go init`は`.atcoder/`（scripts・template・snippet・Nix derivation）、`devenv.nix`、`devenv.yaml`、`.envrc`、`.gitignore`と`library/`を用意します。既存template/devenv定義を上書きせず、通常の既存`.envrc`も保持します。旧`source_env .atcoder-go.env`形式だけは元scriptの移行処理で置換します。

```sh
mkdir -p ~/projects/contest && cd ~/projects/contest
atcoder-go init
direnv allow
atcoder-go version
```

- init/syncはGo targetを従来の`1.25.1`へ設定し、gods・gonum・gostl・immutable・x/exp・ac-library-goを`go get`します。network accessとproject書き込みがあり、既存依存も更新し得ます。
- devenv内の`acn`は全taskとGo templateを作り、`act`はsnippet結合・build・oj test、`acs`は結合した単一sourceを確認付きでsubmitします。提出languageは既定`go 1.25.1`、`ATCODER_GO_LANGUAGE`で調整できます。
- wrapperは高優先度の`atcoder-go`として導入します。`ATCODER_PROJECT_ASSETS`と`ATCODER_GO_BIN_DIR`を渡して元scriptをBashのerrexit/nounset/pipefailで実行します。独自assetsは`atcoder/`・`devenv.nix`・`devenv.yaml`・`envrc`・`gitignore`を含む必要があります。
- `projectAssets = null`では最小`atcoder-go`を使います。initはgo.modとdirenv ignoreを用意し、syncは記録済み依存のdownloadのみ。共通の`atcoder-init`・`atcoder-sync`もこの最小helperのaliasです。`go-run`は選択Goで`go run .`、`acc-login`は各ユーザーのcookie pathをacloginへ渡します。

認証・cookie・履歴は同梱しません。実行時の`~/.local/share/online-judge-tools/cookie.jar`と`~/.config/atcoder-cli-nodejs/session.json`の保護、project内の生成設定・go.mod/go.sum・devenv.lockの確認はconsumer責任です。Zsh有効化はログインshell変更ではありません。

## 実装・検証

- [module](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/atcoder-go/default.nix) / [HM](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/atcoder-go/home.nix) / [assets](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/atcoder-go/assets)。
- [Nix評価](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/atcoder-go.nix): enable、全HMユーザー、typed入力、既定assetsとnull時の分離。
- [minimal commands](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/atcoder-go/test-commands.py) / [scaffold sandbox](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/atcoder-go/test-project.py): mock Goだけで既存file保持・init/sync/errorを検証。snippetのGo testは結合した実sourceを実行します。実AtCoderログイン・提出・devenv起動の検証とは別です。
