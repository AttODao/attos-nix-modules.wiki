# deploy

CIがbuildしてcacheへ置いたclosureへ、自ホストを切り替える `deploy` commandを導入します。scope: NixOS。自動依存なし。

## 設定項目

| `modules.deploy` のoption | 型・既定値 | 内容 |
| --- | --- | --- |
| `enable` | bool、false | `deploy` commandを `environment.systemPackages` へ追加 |
| `source` | null / `https://` URL文字列（末尾`/`なし）、null | 有効時必須。CIが `deploy` branchへ記録するForgejo repoのweb URL |

## 動作

各ホストで `deploy` を実行します（引数なし。別ホストは `ssh -t <host> deploy`）。

1. `<source>/raw/branch/deploy/<hostname>` を取得する（1行目store path、2行目source commit）。未公開・不正なrecordなら終了する。
2. `<source>/commit/<commit>` を表示する。現在のsystemと同じなら終了する。
3. `nix-store --realise` で、設定済みsubstituterから署名検証付きでclosureを取得する。
4. `nvd diff` を表示し、`sudo nixos-rebuild switch --no-reexec --store-path` で適用する。

ローカルでの評価・build・`git pull` はしません。未commit・未mergeの変更は利用側で手動buildして適用します。

記録はCIが `attos-ci build` の後に `attos-ci publish` で作ります（[packages/README.md](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/README.md)）。

## 設定例

```nix
{
  modules.deploy = {
    enable = true;
    source = "https://git.attodao.cc/AttODao/server-dotfiles";
  };
}
```

## 設定の注意

- ホストはCIが記録したclosureへ切り替わります。それを作れるのは、`deploy` branchへ書けるCI（信頼済みrunner・bot token）と、cacheへpushできるAttic tokenだけです。これらの権限を限定してください。
- closureの取得可否はホストの `nix.settings.substituters` と `trusted-public-keys` で決まります。cacheとその署名鍵は利用側で設定します。
- `source` のrepoは公開読み取りできる必要があります（認証なしで `raw` を取得）。
- `deploy` branchはCIがorphan commitでforce pushします。手動で編集しないでください。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/deploy/default.nix)
