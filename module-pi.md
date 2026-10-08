# pi

Pi coding agentにcontext-mode、session連携、review・usage・継続支援のextension、skillsを組み込み、全Home Manager（HM）ユーザーへ適用します。scopeはHM、任意のCLI共通導入はNixOSです。別moduleの自動依存はなく、[paseo](module-paseo)からは自動有効化されます。

[共通設定](Home)の共有flake import・HM設定が前提です。

## Packageとバージョン

| Package・取得物 | 固定version / revision |
| --- | --- |
| `attopkgs.pi` | **1.0.2**、upstream `earendil-works/pi`の`v1.0.2`。source・npm dependencies・model dataをhash固定 |
| `attopkgs.context-mode` | **1.0.169**、npm tarballをhash固定。Pi adapterを含むoverride |
| context-modeのHTML依存 | `turndown` **7.2.4**、`turndown-plugin-gfm` **1.0.2**、`@mixmark-io/domino` **2.2.0**（hash固定） |
| `thurstonsand/pi-sessions` | `3f7cd305414e95f9350541a5f95cd286a06e3705` |
| `DietrichGebert/ponytail` | **v4.10.3** |
| `@bacnh85/pi-review`（`bacnh85/pi-extensions`の`pi-review/`） | **0.2.17**、`5388a5f1987873fe1355064f72021452c4347c72`、`sha256-8igRRDOEDIO0Nae7vzTSfnYg06i8KNiDM3XgkWT/CJY=` |
| `@mtrojnar/pi-usage`（`mtrojnar/pi-usage`） | **0.2.0**、`bab49aed024f76b60877bc08f6854a8ffcb6d4b1`、`sha256-e+AOcwQSPxYAaMg2y+crbEh/6QKw9oDkHLF4NRQzwv8=` |
| `pi-keep-going`（npm公式metadataの`ohlulu/pi-keep-going`） | **1.1.0**、`0c646fb606ddbf7e7bebaa379a43e29e9920a47a`、`sha256-8odkgve5sx3x52Vl+ICoeTcLJUD4Yrv802l60idu/mo=` |
| `vercel-labs/skills` | `18f96ea131dab3b0fcc9b27cf7c6f6cbb6174680`（find-skills） |
| `mattpocock/skills` | `006a52be23e0178375e083e30535fa8224471f3e`（grilling / improve-codebase-architecture） |
| `pkgs.bun` / `pkgs.git` / `pkgs.tmux`、base derivationのbuild環境 | 利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない） |

GitHub取得物にもhashを指定します。OCI imageはありません。ホスト側tool versionの例（利用側flake、`HOST`は構成名）:

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.pkgs.bun.version'
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.pkgs.tmux.version'
```

## 設定項目

| 独自option | 型 | 既定値 | 必須条件 |
| --- | --- | --- | --- |
| `modules.pi.enable` | boolean | `false` | 使用時に`true` |
| `modules.pi.settingsMode` | `"declarative"` / `"merge"` | `"declarative"` | mergeは全HMユーザーのsettingsをwritableに維持 |
| `modules.pi.piSessionsSource` | null または package | `null` | nullは共有revision。指定時はconsumerがhash固定したextension source |
| `modules.pi.systemWide` | boolean | `false` | Pi有効時だけPi/context-mode CLIをsystemPackagesにも導入 |

関連するHM標準optionと共有設定:

- `programs.pi-coding-agent.enable=true`、`package=attopkgs.pi`。
- `extraPackages`: Bun、Git、tmux、context-mode。tmux/context-modeは`home.packages`にも追加します。
- `configDir`: 標準HM optionで変更できます。settings・extension配置先に追従します。
- `settings.packages`: context-modeの`lib/context-mode`。`settings.defaultTools`: `read`, `grep`, `find`, `ls`, `bash`, `edit`, `write`, `codemode`。
- `settings.sessions.autoTitle.refreshTurns=4`。
- `home.file`: configDir配下の`extensions/{pi-sessions,ponytail,pi-review,pi-usage,pi-keep-going}`、共通探索先`~/.agents/skills/{find-skills,grilling,improve-codebase-architecture}`。

共有のpackage・設定値は通常優先度です。重複するscalarの変更は`lib.mkForce`、listは必要に応じて`mkAfter` / `mkForce`で調整します。API認証はこのmoduleの独自optionではありません。

## 設定例

共有flakeをimportしたホスト:

```nix
{ lib, ... }:
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  nixpkgs.config.allowUnfreePredicate =
    pkg: lib.getName pkg == "context-mode";
  modules.pi = {
    enable = true;
    settingsMode = "merge"; # 既存の手編集settingsを保持する場合
    systemWide = true; # 全ユーザー向けCLIが必要な場合だけ
    # piSessionsSource = pkgs.fetchFromGitHub { owner = ...; repo = "pi-sessions"; rev = ...; hash = ...; };
  };

  home-manager.users.alice = {
    home.stateVersion = "25.11"; # 既存の値を保持
    programs.pi-coding-agent.configDir = "/home/alice/custom-pi";
    programs.pi-coding-agent.settings.sessions.autoTitle.refreshTurns =
      lib.mkForce 6;
  };
}
```

Piの認証は各ユーザーがruntimeで行います。API keyをNix式や`home.file`へ書き込まないでください。

## 設定の注意

- **context-modeのunfree許可は利用側で必要**です。共有flakeは勝手に許可しません。ホストのnixpkgsに`pi-coding-agent`・`context-mode`と、固定HM revisionの`programs.pi-coding-agent`に対応するpackage構造が必要です。
- Pi 1.0.2 / context-mode 1.0.169のoverrideはホスト側base derivationに依存します。nixpkgs更新時はoverride互換性も検証します。
- extensionのsourceはHM管理です。settingsは既定のdeclarativeではHM symlink、`settingsMode = "merge"`ではactivationが既定設定に既存設定を再帰mergeし、**既存値を優先**します。provider/model・独自のnested設定を保持し、未指定の共有設定を追加します。
- merge結果は各ユーザー所有の実ファイル（0600）へ同じdirectory内でatomicに置換します。旧symlinkもsourceを変更せず実ファイルへ移行します。旧generationのlink cleanupより前、HMのwriteBoundaryより後にmergeします。空ファイル・不正JSON・非object・複数JSON documentはactivationを失敗させ、元ファイルを変更しません。dry-runでは書きません。
- mergeの手編集値は後の共有既定値更新より優先します。共有設定を再採用する場合は該当keyを手編集設定から削除します。activation前にbackupを取り、実機で確認してください。`auth.json`、session履歴、その他可変データは管理しません。
- 追加extensionはimmutable sourceを`home.file`で配置し、Pi標準の`package.json`の`pi.extensions`探索で読みます。`pi-review`はmonorepo全体ではなく`pi-review/`だけを配置（entry `extensions/index.ts`）、`pi-usage`はrepo root（entry `index.ts`）、`pi-keep-going`もrepo root（entry `src/index.ts`）です。`settings.packages`への二重登録やruntimeの`npm install`は不要です。追加sourceは`mkDefault`なので標準HMの`home.file`で調整できます。
- `/review`はGitを利用します。`@bacnh85/pi-subagent`は任意で、未導入時は同じsessionのread-only reviewへfallbackします。このmoduleはsubagentを追加しません。
- `/usage`はproviderのruntime認証を利用してstartup・定期チェックとfooter表示を行います。widgetはupstream既定でopt-inです。providerによってfallbackの最小model probeが課金・quotaを消費し得ます。自動network checkを止める場合は標準HMの`home.sessionVariables.PI_USAGE_PROACTIVE = "false";`を利用できます（手動`/usage`はチェックします）。credentialや`pi-usage.json`はこのmoduleで管理しません。
- `/kg`は一度だけのfollow-up予約とusage-limit後の自動継続を提供します。**auto-resumeはupstream既定で有効**（reset + 90秒、session上限5回、最大待ち24時間）です。設定は`<agentDir>/keep-going.json`とtrusted projectの`.pi/keep-going.json`で、無効化は`{"autoResume":{"enabled":false}}`。scheduled jobsはsession custom entries、leaseは`<agentDir>/keep-going/locks`へruntimeで保存され、このmoduleは管理しません。provider認証はPiから取得し、Gemini project IDのみPiのstored credential APIを参照します。実認証・quota reset・予約発火は未検証です。
- 3つのextensionに外部runtime npm dependenciesはなく、Node標準libraryとPi供給APIを使います。ただしreview/usageのupstream peer範囲はそれぞれ`>=0.84.3 <1.0.0` / `>=0.85.0 <1`で、Pi 1.0.2は範囲外です。3つとも1.0.2の実loaderでHM評価sourceのsymlink探索・import・command/event登録は確認していますが、認証付きprovider通信・対話reviewの実動作は未検証です。keep-goingのpeer範囲`>=0.80.8`は1.0.2を含みます。
- Ponytailのskillsはextensionのmanifestから読み、別のskillsコピーを登録しません。context-modeもgeneric agent skills導入を抑制して重複を避けます。
- 有効な設定は直接`home-manager.users`へ追加したユーザーにも適用されます。provider/model・秘密・実行権限・ネットワークアクセスの運用は各利用側で管理します。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pi/default.nix) / [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pi/home.nix): enable、HM設定、固定extension・skills取得。
- [Pi package](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/pi.nix) / [context-mode package](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/context-mode.nix): version/hashとadapter依存のoverride。
- [評価テスト](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/pi.nix) / [consumer入力テスト](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/common-consumer-options.nix): settings、version、skills、追加extensionのmanifest/entry/source配置・無効時の分離、configDir移動、source選択、system-wide導入を検証。取得物の実体化には`--read-write-mode`が必要になる場合があります。
- [merge sandboxテスト](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pi/test-merge-settings.py): `python3 modules/pi/test-merge-settings.py /path/to/nixpkgs /path/to/home-manager`。評価した実activationを一時directoryだけで実行し、再帰merge・0600/owner・不正入力・旧symlink・dry-runを検証します。
