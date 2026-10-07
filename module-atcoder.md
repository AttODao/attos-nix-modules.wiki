# atcoder

AtCoder向けGo・direnv・CLIと小さな補助commandを全Home Manager（HM）ユーザーへ設定します。**Scope:** HM。自動依存は[Zsh](module-zsh)（NixOS + HM）。

導入は[共通設定](Home)。ユーザー・shell・stateVersion・プロジェクト資産・認証状態はconsumerが所有します。

## Packageとバージョン

| package / source | バージョン・固定方法 |
| --- | --- |
| Go、gopls、devenv、direnv、nix-direnv | ホストのnixpkgs依存。global Goは `modules.atcoder.goPackage`（既定 `pkgs.go`）、project wrapperは `projectGoPackage` |
| `attopkgs.atcoder-cli` / Tatamo/atcoder-cli | 2.2.0、GitHub `v2.2.0`。source hashとnpmDepsHashを共有packageで固定 |
| `attopkgs.atcoder-oj` | ホストのonline-judge-tools/API clientをoverride。AtCoderのMiB表記対応patchを適用、上流versionはホスト依存 |
| `attopkgs.atcoder-aclogin` / key-moon/aclogin | 0.2.1、revision `e461311c0326578b16d1488be84261f4b24f6134` とhash固定 |
| `attopkgs.atcoder-commands` | 共通script。独立したupstream versionなし |

共有flakeはnixpkgsを固定しません。toolchain pinはconsumerの固定nixpkgs/overlayから公開package optionに渡します。

## 設定項目

| 独自option | 型 | 既定値・条件 |
| --- | --- | --- |
| `modules.atcoder.enable` | bool | `false`。追加必須optionなし |
| `modules.atcoder.goPackage` | package | `pkgs.go`。全HMユーザーのglobal Go |
| `modules.atcoder.nixDirenv.enable` | bool | `true`。direnv自体は有効のままnix-direnvを選択 |
| `modules.atcoder.projectAssets` | null or path | `null`。complete consumer scaffoldを指定時だけproject wrapperを追加 |
| `modules.atcoder.projectGoPackage` | package | `goPackage`。project wrapperだけのtoolchain |

標準HMの `programs.go.enable`、`programs.direnv.enable`、`enableZshIntegration`、`nix-direnv.enable` は既定true。`home.sessionVariables.GOTOOLCHAIN` は既定 `"local"`。package選択は各HMユーザーで変更できます。

## 設定例

[Home](Home)の共有入口をimport済みのNixOS設定です。

```nix
{ pkgs, ... }:
{
  users.users.alice.isNormalUser = true;
  users.users.alice.shell = pkgs.zsh;
  modules.home-manager.users = [ "alice" ];
  modules.atcoder = {
    enable = true;
    goPackage = pkgs.go;
    nixDirenv.enable = false;
    projectAssets = ./assets/atcoder-go; # consumer-owned complete project
    projectGoPackage = pkgs.go_1_25; # existing consumer pin
  };
  home-manager.users.alice.home.stateVersion = "25.11"; # 既存値を保持
}
```

| command | 動作 |
| --- | --- |
| `atcoder-go init` / `atcoder-init` | 未作成ならgo.modを初期化（module名は `ATCODER_GO_MODULE`、既定 `atcoder.jp/golang`）。.gitignoreへ.direnv/・.devenv/を追加 |
| `atcoder-go sync` / `atcoder-sync` | 親を辿ってgo.modを探し、記録済み依存だけ `go mod download`。`ATCODER_GO_ROOT` でroot指定可能 |
| `atcoder-go version` | 選択Goのversion |
| `go-run` | 選択Goで `go run .`、引数を転送 |
| `acc-login` | acloginへ `--tools oj acc` と各ユーザーのcookie保存先を渡す |

## Consumer project scaffold

`projectAssets` がnullでなければ、directoryの `atcoder/` 全体（nix derivation・scripts・snippet・template）を `.atcoder/` に、`devenv.nix` / `devenv.yaml` / `envrc` / `gitignore` をそれぞれproject用の名前へコピーしてpackage化します。全体をconsumerが管理し、共有側は内容・pinを変更しません。秘密・cookie・履歴はdirectoryに含めないでください。

`atcoder/scripts/project` をBashの `errexit` / `nounset` / `pipefail` で実行する `atcoder-go` を高優先度で追加します。`ATCODER_GO_BIN_DIR` は `projectGoPackage/bin`、`ATCODER_PROJECT_ASSETS` はpackage化したscaffoldです。scriptは評価時には読み取らないのでassets derivationも指定可能です。上のcommand表はnull時の共有minimal helperです。scaffold指定時のinit/syncはconsumer scriptの動作（元projectではGo 1.25.1指定・`go get` による依存取得）をそのまま維持します。

## 設定の注意

- commandは `GOTOOLCHAIN=local` を設定します。要求versionを満たすGoをconsumerで選択し、暗黙のtoolchain downloadへ依存しないでください。
- `projectAssets = null` のminimal initは既存go.mod/.envrcを保持し、既存devenv.nixがある場合だけ未作成の.envrcへ `use devenv` を書きます。テンプレート・library・devenv定義の配布や `go get` による未固定依存更新はしません。
- syncはネットワークを使い得ます。プロジェクトのgo.mod/go.sumと実際の提出環境はconsumerで確認してください。
- cookieは実行時に `~/.local/share/online-judge-tools/cookie.jar` と `~/.config/atcoder-cli-nodejs/session.json` へ保存します。親directoryは0700で作成しますが、既存directoryの権限・cookieの保護/更新・認証操作はconsumer責任です。cookieをNix/storeへ入れません。
- Zsh有効化はログインshell変更ではありません。共有設定は全HMユーザーへ適用されます。

## 実装・検証

- [module](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/atcoder/default.nix)、[HM設定](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/atcoder/home.nix)。
- [CLI](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/atcoder-cli.nix)、[oj override](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/atcoder-oj.nix)、[aclogin](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/atcoder-aclogin.nix)、[commands](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/atcoder-commands.nix)。
- [Nix評価](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/atcoder.nix)、[mock command test](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/atcoder/test-commands.py)。mock Go/acloginを用いた小さなNix derivationの検証であり、実AtCoder package build・ログイン・提出の検証ではありません。
