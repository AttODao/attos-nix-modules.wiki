# 導入・適用方法（共通）

個別moduleの説明ではなく、共有設定を利用ホストへ導入・移行する手順です。
共有側は機能設定・依存・Home Manager（HM）の組み込み・package引数を担当し、利用側はhardware・ユーザー・秘密・永続データを所有します。
[README](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/README.md)にも要点を記載しています。
既存構成を移行するエージェントは、本体の[利用側dotfilesの移行手順](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/docs/migration.md)を先に読み、現地checkout・全構成・秘密/永続データ・既存guest・remote復旧経路を確認してください。未完了項目は[残作業台帳](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/docs/inventory.md)へ集約し、完了した履歴はGit履歴/PR等へ残します。

## 1. inputと入口

利用側のflakeにcanonical URLを追加します。既存ホストではnixpkgsのURL・pin・overlay・systemを維持してください。
以下のnixpkgs inputは新規構成用の例で、既存ホストをこのbranchへ更新する指示ではありません。

```nix
# flake.nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    shared.url = "git+https://forgejo.attodao.cc/AttODao/attos-nix-modules.git?ref=main";
  };

  outputs = { nixpkgs, shared, ... }: {
    nixosConfigurations.node-a = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [ shared.nixosModules.default ./common.nix ./node-a.nix ];
    };
    nixosConfigurations.node-b = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [ shared.nixosModules.default ./common.nix ./node-b.nix ];
    };
  };
}
```

これは構成の分け方の例です。`common.nix` に共通選択、rootの `node-a.nix` / `node-b.nix` にホスト固有の選択・設定を置き、各ホストから既存のhardware configurationをimportします。disk・boot・GPU・network設定は省略せず保持してください。

入口は各NixOS構成で一度だけimportします。`nixos.default` は `nixosModules.default` の別名です。
個別module import、feature resolver、手動のHM module import、standalone HM出力は必要ありません。

### 固定と更新

利用側リポジトリのルートで、導入時だけ意図的にlockを作成・更新します。

```sh
nix flake lock             # 初回導入。既存lockも差分を確認
nix flake metadata --no-write-lock-file
# 後日のshared更新（全inputの一括更新にしない）
nix flake update shared
git diff -- flake.nix flake.lock
```

`flake.lock` のshared revision・narHashと依存を確認して版管理します。
remoteのHEADに依存しないよう、URLの `?ref=main` は省略しません。
末尾に `&rev=<40桁のcommit>` を追加する固定方法も使えます。その場合、更新時はURLのrevも変更します。
評価は `--no-write-lock-file` で行い、共有設定導入とnixpkgs更新を混ぜません。
Git-backed flakeは未追跡のNixファイルを含まないため、利用側で新規ファイルを評価するときは必要なファイルだけ明示的にstageします。既存のstage状態は勝手に変えません。

### nixpkgs / Home Manager / package供給

- 共有flakeはnixpkgs inputを持ちません。通常package・HMはホストの `pkgs` を使い、HMは `useGlobalPkgs = true` / `useUserPackages = true` です。
- unfreeは利用側の `nixpkgs.config.allowUnfreePredicate` 等で必要なlicenseだけ許可します。全許可は導入の必須条件ではありません。
- HMは共有flakeの `flake = false` のraw sourceでrevision固定（現在 `acd21c5a3420a9d5fd0ed06299b10828267ef9ba`）。別のHM input/importや `home-manager.inputs.nixpkgs.follows` は追加しません。HM revisionとホストnixpkgsの更新は別の判断です。
- custom package引数 `attopkgs` は共有側がホストの `pkgs` から構築し、NixOS/HMへ供給します。利用側で同じ供給処理を重ねません。

## 2. 利用側に必要な設定

```nix
# common.nix（ユーザー名・両stateVersionは既存値へ置換）
{ pkgs, ... }:
{
  users.users.attodao.isNormalUser = true;
  users.users.attodao.shell = pkgs.zsh;
  modules.home-manager.users = [ "attodao" ];
  modules.zsh.enable = true;
  modules.foot.enable = true;

  system.stateVersion = "25.11";
  home-manager.users.attodao = {
    home.stateVersion = "25.11";
    programs.foot.settings.main.font = "monospace:size=13";
  };
}
```

- ユーザー作成・home・group/sudo・ログインshell・lingerは利用側に残します。`modules.home-manager.users` の既定は `[]` で、ユーザーを作成せず、重複や未宣言ユーザーを拒否します。
- HM設定は `home-manager.sharedModules` 経由で、標準 `home-manager.users` に直接宣言したユーザーも含む全HMユーザーへ適用されます。複数ユーザーでは固定account/device・port競合を確認します。
- `system.stateVersion` とユーザーごとの `home.stateVersion` は別々に従来値を保持します。ホスト差があればhostファイルへ置きます。HMの共有既定 `mkDefault "26.05"` は既存値を更新する理由ではありません。
- 機能選択はNixOS側の `modules.<name>.enable`、公開サービスは `modules.public-services.<FQDN>.<service>` に集約します。公開配置の共通契約は[公開サービスAPI](module-public-services)を参照してください。

### 上書き・assets・秘密

通常の機能選択・consumer共通入力は各moduleの公開 `modules.*` optionを優先します。
公開APIで表さないユーザー差分は標準 `home-manager.users.<name>`、ホスト差分は標準NixOS optionへ書きます（上書き用escape hatch）。個別APIの型・既定値・制約は各moduleページを参照してください。
`mkDefault` の値は通常代入で変更できます。通常優先度の共通値との競合に限り `lib.mkForce` を検討し、自動依存を無条件に強制無効化しません。

取得可能なカーソル等のassetsは利用側でURL/hashを固定します。壁紙・ゲーム資産・プロジェクト資産、保存先・mount・ownershipも維持してください。ローカルの可変データをstoreへコピーしません。公開可能なbuild用画像・archiveと、runtimeの秘密・可変データは区別します。
package導入だけのアプリは標準 `home.packages` / `environment.systemPackages`、標準program設定や外部moduleも利用側に保持し、不要な共有enableを作りません。

secretsは復号後の `"/run/secrets/..."` のようなruntime絶対パス文字列を参照します。
内容をNix式へ埋め込まず、パスリテラル・`builtins.readFile`・宣言的ファイル生成でstoreへ取り込みません。
秘密の取得・復号、owner/group/modeと実行ユーザーの読取権限、serviceの起動順・rotation時の再起動は利用側の責務です。
復号unitへの依存はそのunitが実際に存在する場合だけ指定します。SOPSの既定はactivation scriptで、`sops-install-secrets.service` は `sops.useSystemdActivation = true` のときだけ作られます。
認証情報・履歴・可変データを共有設定で上書きしないことも確認します。

## 3. 移行の順序

1. ホストごとに既存アプリ、package供給元、stateVersion、生成設定、起動経路を記録し、永続データ・認証状態をバックアップします。
2. sharedを固定し、共通選択とホスト差分を分離します。旧featureの暗黙依存が共有側と同じとは限りません。必要なソフトはenableまたは標準 `home.packages` / `environment.systemPackages` で保持します。
3. 全HMユーザーの設定・package・activationとNixOS全体を比較・評価し、同等性を確認します。評価式が変わることと、利用可能なソフトを失うことは区別します。
4. 全参照の置換と同等性確認の後に、旧resolver・featureMatrix・wrapper・重複HM import・不要なstandalone HM経路を削除します。未移行のホスト固有設定を先に消しません。
5. build・実機の段階適用は以下の別工程で確認します。共有repoやWikiの公開だけでは利用ホストは移行・適用されません。

## 4. 評価・build・実機適用を分ける

利用側ルートで実行します。`HOST` / `USER` は対象へ置換し、移行対象の各ホスト・全HMユーザーを確認します。

```sh
# 評価だけ（drvPathが得られてもbuild成功ではない）
nix eval --no-write-lock-file --raw '.#nixosConfigurations.HOST.config.system.build.toplevel.drvPath'
nix eval --no-write-lock-file --raw '.#nixosConfigurations.HOST.config.home-manager.users.USER.home.activationPackage.drvPath'
# buildだけ（switch/activationは行わない）
nix build --no-write-lock-file --no-link '.#nixosConfigurations.HOST.config.system.build.toplevel'
nix build --no-write-lock-file --no-link '.#nixosConfigurations.HOST.config.home-manager.users.USER.home.activationPackage'
```

共有repoのルートでも対象テストと統合テストを評価します。利用側で固定したnixpkgs sourceと、sharedが固定したHM sourceの実パスを渡します。

```sh
nix-instantiate --eval --strict tests/integrated.nix \
  --arg nixpkgs /path/to/nixpkgs --arg homeManager /path/to/home-manager
# 対象tests/<name>.nixも同じ引数で評価（tests/lib.nixはhelper）
```

source取得・実体化が必要な評価だけ `--read-write-mode` を追加します。成功結果は `true`。
このflakeは `checks` を公開しないため、`nix flake check` だけでは `tests/*.nix` を実行したことになりません。
評価成功はbuild成功を、build成功はboot・PAM・desktop・user service・外部機器の正常動作を保証しません。

生成設定を比較し、バックアップ・前のgeneration・復旧経路を確保した後、利用者が実機適用を判断します。
以下は実機を変更するコマンドです。明示的な許可と復旧経路を確保してから実行します。

```sh
sudo nixos-rebuild switch --flake .#HOST
# 失敗した場合、前のgenerationへ戻す
sudo nixos-rebuild switch --rollback
```

一台ずつ適用して実機動作を確認します。起動できなければboot menuから前のgenerationを選びます。
再評価用にshared input指定・lock・設定も元へ戻します。generationのrollbackでは永続データの変更は戻らないため、必要ならバックアップから別途復旧します。
