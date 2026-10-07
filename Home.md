# attos-nix-modules Wiki

NixOSの機能moduleを、カテゴリ別のsidebarから探せます。各ページにはpackageのバージョン、設定項目、設定例、設定の注意を記載しています。

## このWikiの対象

2026-10-07時点の共有実装を記載しています。2026-10-05の基準commitは[f7a38da](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/commit/f7a38da)です。実装リンクは本体の`main`を指します。本体とWikiは別リポジトリであり、公開だけでは利用ホストのlock更新・rebuildは行われません。

baselineの50 moduleに7 moduleを追加し、静的importは57件です。公開APIの固定値・重複aliasを整理し、ユーザーごとの調整は標準NixOS/HMへ指定できるようにしています。

- 追加ページ: [AtCoder](module-atcoder)、[code-server](module-code-server)、[Desktop theme](module-desktop-theme)、[Limine](module-limine)、[Steam](module-steam)、[Sunshine](module-sunshine)、[WireGuard client](module-wireguard-client)。

- [本体リポジトリ](https://forgejo.attodao.cc/AttODao/attos-nix-modules)
- [README](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/README.md)
- [Home Managerの組み込み](module-home-manager)
- [公開サーバーの共通API](module-public-services)

## 共通の設定例

利用側のflakeへinputを追加し、NixOSのmoduleリストへ入口を一度だけimportします。Home Managerの別importやstandalone HM exportは不要です。

```nix
# flake.nixのinputsに追加
inputs.shared.url =
  "git+https://forgejo.attodao.cc/AttODao/attos-nix-modules.git";
```

```nix
# nixosSystemのmodulesに追加（sharedはflake input）
modules = [
  shared.nixosModules.default
  ./configuration.nix
];
```

```nix
# configuration.nix
{ pkgs, ... }:
{
  users.users.attodao.isNormalUser = true;
  modules.home-manager.users = [ "attodao" ];
  modules.foot.enable = true;
  modules.zsh.enable = true;
  users.users.attodao.shell = pkgs.zsh;

  home-manager.users.attodao = {
    home.stateVersion = "25.11"; # 既存ホストでは元の値を保持
    programs.foot.settings.main.font = "monospace:size=13";
  };
}
```

## バージョンの読み方

- この共有flakeは **nixpkgsを固定しません**。通常の `pkgs.*` は利用ホストのnixpkgs・overlay・package上書きに依存します。Wikiでは未確認の数値を固定版のようには記載しません。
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
- 調整は標準NixOS / HM optionを使います。`mkDefault` は通常代入で上書きでき、通常優先度の共通値を変えるときだけ `lib.mkForce` が必要です。
- hardware、ユーザー・権限、ログインシェル、linger、secrets、保存先、stateVersion、unfree許可、機器固有値は利用側が所有します。
- 秘密はruntime fileを参照し、Nix式・storeへ内容を入れません。runtime pathは引用符付き文字列です。実際のsecret配置・権限・起動順は利用側で設定してください。
- 設定例のhostname、IP、UID/GID、pathは例です。既存データのバックアップ・ownership確認と、評価・ビルド・実機テストをしてから移行してください。

## 評価と適用

本体リポジトリのルートで、利用ホストの固定nixpkgs sourceと、このflakeの固定Home Manager sourceを指定します。該当機能のテストと統合テストを実行してください。

```sh
nix-instantiate --eval --strict tests/integrated.nix \
  --arg nixpkgs /path/to/nixpkgs --arg homeManager /path/to/home-manager
# 同じ引数で対象のtests/<name>.nixも評価（tests/lib.nixはhelper）
```

source取得・実体化が必要な評価だけ `--read-write-mode` を追加します。成功結果は `true`。`nix flake check` だけではこのrepoの `tests/*.nix` は実行されません。評価成功はビルド・実機動作の保証ではなく、consumerでのlock更新・build・bootやuser service確認は別作業です。このWiki作成ではrebuild・switchを行っていません。

## Wikiの更新

ForgejoのWikiは本体とは別のGitリポジトリです。`_Sidebar.md` がカテゴリ別ナビゲーション、`module-<name>.md` が各moduleのページです。

```sh
git clone ssh://git@git.attodao.cc/AttODao/attos-nix-modules.wiki.git
cd attos-nix-modules.wiki
# ページと_Sidebar.mdを編集
git add -- '*.md'
git diff --cached --check
git commit -m "docs: update module wiki"
git push
```

実装変更時は、対応ページのoption・package/tag・例・注意と、このページの基準commitも更新してください。
