# attos-nix-modules Wiki

NixOSの機能moduleを、カテゴリ別のsidebarから探せます。各ページにはpackageのバージョン、設定項目、設定例、設定の注意を記載しています。

## このWikiの対象

現在の共有moduleのAPI・供給契約・運用条件を記載します。実装リンクは本体の`main`を指すため、利用側の採用revisionでも実装を確認してください。本体とWikiは別リポジトリであり、公開だけでは利用ホストのlock更新・適用は行われません。作業履歴はGit履歴を参照してください。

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
- 評価・build・実機switchの区別とrollback。Wiki公開だけでは実機へ適用されません。

## バージョンの読み方

- moduleは通常の `pkgs.*`・HM・`attopkgs` を **利用ホストのnixpkgs** で構築し、overlay・package上書きに依存します。共有flakeが固定するnixpkgsは `packages` / `legacyPackages` 出力（`nix shell attos-nix-modules#claude-code` 等）専用です。Wikiでは未確認の数値を固定版のようには記載しません。
- custom packageの固定versionとOCIの既定image tagは各ページに記載します。バージョンtagだけではdigest固定にはならず、`latest` / `release` / major tagなどは可変です。
- Home Managerのsourceは `acd21c5a3420a9d5fd0ed06299b10828267ef9ba` 固定。stateVersionとは別です。
- 実際のホストのサービスpackageは、利用側flakeで確認します（`HOST` とpathを置換）。ビルド・switchは実行しません。

```sh
nix eval --no-write-lock-file --raw \
  '/path/to/dotfiles#nixosConfigurations.HOST.config.services.ollama.package.version'
nix eval --no-write-lock-file --raw \
  '/path/to/dotfiles#nixosConfigurations.HOST.config.virtualisation.oci-containers.containers.traefik.image'
```

単体 `pkgs` の確認例は、利用ホストと同じnixpkgs source・system・config・overlayを使ってください。HMでpackage optionがある場合は、`config.home-manager.users.USER.programs.<program>.package.version` を評価できます。取得済みsourceだけを使う評価でなければネットワークアクセスが発生し得ます。

## 共通の注意

- 一般機能の `modules.<name>.enable` は既定false。公開サービスのenableは `modules.public-services."<FQDN>".<service>.enable` に集約します。
- 公開サービスは有効時に`host`で所有OSの`networking.hostName`を指定します。物理ホスト・guestが同じ一覧を共有し、通常はenableとhostだけで配置を決めます。deployは全種既定true、falseは管理外endpoint専用です。
- 依存は自動で有効になります。依存先に通常代入で `false` を指定すると競合します。
- HMの共通設定は、標準 `home-manager.users` に直接宣言したユーザーも含む全HMユーザーへ適用されます。固定メールアカウントやデバイス設定を確認してください。
- 通常の機能選択・共通入力は各moduleの公開 `modules.*` optionを優先します。API外のホスト差・per-user差分は標準NixOS / HM optionをescape hatchとして使います。`mkDefault` は通常代入で上書きでき、通常優先度の共通値を変えるときだけ `lib.mkForce` が必要です。
- hardware、ユーザー・権限、ログインシェル、linger、secrets、保存先、stateVersion、unfree許可、機器固有値は利用側が所有します。
- 秘密はruntime fileを参照し、Nix式・storeへ内容を入れません。runtime pathは引用符付き文字列です。実際のsecret配置・権限・起動順は利用側で設定してください。
- 設定例のhostname、IP、UID/GID、pathは例です。既存データのバックアップ・ownership確認と、評価・ビルド・実機テストをしてから移行してください。

## 評価と適用

本体リポジトリにテストはありません。本体のルートで評価し、利用側では共有inputを上書きして全OS・HM・imageを評価します。

```sh
nix flake check --no-build 'path:.'
# 利用側のルートで（HOSTは置換）
nix eval --no-write-lock-file --override-input shared "path:$(realpath ../attos-nix-modules)" \
  --raw '.#nixosConfigurations.HOST.config.system.build.toplevel.drvPath'
```

評価成功はビルド・実機動作の保証ではなく、consumerでのlock更新・build・bootやuser service確認は別作業です。このWiki作成ではrebuild・switchを行っていません。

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
