# atcoder

Go・direnvとAtCoder用CLI/共通commandを全HMユーザーへ設定します。Scope: HM。依存: Zsh。

## Packageと設定項目
独自optionは `modules.atcoder.enable`（bool、既定false）のみ。
Go/devenv/goplsはホストのpkgs。Goは標準programs.go.packageで固定できます。GOTOOLCHAIN=local。
atcoder-cli=2.2.0、aclogin=0.2.1は旧consumerのrevision/hash固定を維持。online-judge-toolsはホスト版にMiB表記対応patchを適用します。

## 設定例
```nix
{ pkgs, ... }:
{
  modules.atcoder.enable = true;
  # ホストのnixpkgsで供給される必要な版へ変更する場合
  home-manager.users.dev.programs.go.package = pkgs.go;
}
```

## 共通command
- atcoder-go / atcoder-init: 新規go.modを初期化。既存go.mod/.envrcを上書きしません。
- atcoder-sync: project rootの記録済み依存をgo mod download。libraryやtoolchainをlatestへ更新しません。
- go-run: 選択したGoでgo run .。
- acc-login: 各HMユーザーのHOMEのoj/acc cookie pathを使ってacloginを実行します。

## 注意
project固有assets・Go library集合・テンプレート・devenv定義・cookie/token/履歴は配布しません。
旧acn/act/acs/atsやproject結合処理はconsumer側へ残します。user dataをactivationで書き換えません。
runtime test: `NIXPKGS=/path/to/pinned/nixpkgs python3 modules/atcoder/test-commands.py`（mock toolsのみ）。

## 実装
[modules/atcoder](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/atcoder)。
このページは未公開の追加作業ツリーを記述します。評価成功と実機適用は別です。
