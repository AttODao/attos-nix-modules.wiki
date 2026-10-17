# attos-nix-modules Wiki

## このWikiの対象

実装リンクは本体の`main`を指すため、利用側の採用revisionでも実装を確認してください。

- [本体リポジトリ](https://forgejo.attodao.cc/AttODao/attos-nix-modules)
- [README](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/README.md)
- [Home Managerの組み込み](module-home-manager)
- [公開サーバーの共通API](module-public-services)

## 導入・適用方法（共通）

[導入・適用方法](getting-started)に、個別moduleによらない共通手順をまとめています。
既存構成を移行するエージェントは、本体の[利用側dotfilesの移行手順](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/docs/migration.md)を最初に読んでください。
次の作業は[残作業台帳](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/docs/inventory.md)で管理し、完了した項目は削除します。

- canonical shared inputの固定・更新・lock管理、入口の一度だけのimport。
- `common.nix` とホスト別ファイルの構成例、ホストnixpkgs・unfree・固定raw-source HMの扱い。
- ユーザー・両stateVersion・shell・権限、runtime secretとassets、標準NixOS/HM optionによる上書き。
- 既存ソフト・生成設定の同等性確認後の旧resolver/standalone HM整理。

## バージョンの読み方

- moduleは通常の `pkgs.*`・HM・`attopkgs` を **利用ホストのnixpkgs** で構築し、overlay・package上書きに依存します。共有flakeが固定するnixpkgsは `packages` / `legacyPackages` 出力（`nix shell attos-nix-modules#claude-code` 等）専用です。
- custom packageの固定versionとOCIの既定image tagは各ページに記載します。
- Home Managerのsourceは `acd21c5a3420a9d5fd0ed06299b10828267ef9ba` 固定。stateVersionとは別です。

## 共通の注意

- 一般機能の `modules.<name>.enable` は既定false。公開サービスのenableは `modules.public-services."<FQDN>".<service>.enable`、localhost単独利用は `modules.<service>.enable`（対応serviceのみ）です。
- 公開サービスは有効時に`host`で所有OSの`networking.hostName`を指定します。物理ホスト・guestが同じ一覧を共有し、通常はenableとhostだけで配置を決めます。deployは全種既定true、falseは管理外endpoint専用です。
- 依存は自動で有効になります。依存先に通常代入で `false` を指定すると競合します。
- 通常の機能選択・共通入力は各moduleの公開 `modules.*` optionを優先します。API外のホスト差・per-user差分は標準NixOS / HM optionをescape hatchとして使います。
- hardware、ユーザー・権限、ログインシェル、linger、secrets、保存先、stateVersion、unfree許可、機器固有値は利用側が所有します。
- 秘密はruntime fileを参照し、runtime pathは引用符付き文字列です。

## 評価と適用

本体リポジトリにテストはありません。本体のルートで評価し、利用側では共有inputを上書きして全OS・HM・imageを評価します。

```sh
nix flake check --no-build 'path:.'
# 利用側のルートで（HOSTは置換）
nix eval --no-write-lock-file --override-input shared "path:$(realpath ../attos-nix-modules)" \
  --raw '.#nixosConfigurations.HOST.config.system.build.toplevel.drvPath'
```

## Wikiの更新

ForgejoのWikiは本体とは別のGitリポジトリです。`_Sidebar.md` がカテゴリ別ナビゲーション、`module-<name>.md` が各moduleのページです。

```sh
git clone --branch master https://forgejo.attodao.cc/AttODao/attos-nix-modules.wiki.git
cd attos-nix-modules.wiki
# ページと_Sidebar.mdを編集
git add -- '*.md'
git diff --cached --check
git commit -m "docs: update module wiki"
git push
```

Wikiの更新先は `master` です。本体リポジトリの `main` と取り違えず、Wikiのclone・pushには `master` を使います。
実装変更時は、対応ページのoption・package/tag・例・注意を更新してください。過去の作業完了記録・成功ログをAPIリファレンスへ追加しません。
