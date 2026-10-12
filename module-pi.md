# pi

Pi coding agentにcontext-mode、session連携、review・usage・継続支援のextension、skillsを組み込み、全Home Manager（HM）ユーザーへ適用します。scopeはHM、任意のCLI共通導入はNixOSです。別moduleの自動依存はなく、[paseo](module-paseo)からは自動有効化されます。

[共通設定](Home)の共有flake import・HM設定が前提です。

## Packageとバージョン

| Package・取得物 | 固定version / revision |
| --- | --- |
| `attopkgs.pi-mermaid-studio` | **0.2.1**、`42ce06fac0572e7e8672d5ef6c86c1d7a2a23fe1`。source・production npm dependenciesをhash固定。Mermaid **11.16.1** / linkedom **0.18.12**を同梱 |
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
| `modules.pi.plugins.<name>.enable` | boolean | `true` | Pi有効時の各extensionを選択 |
| `modules.pi.skills.<name>.enable` | boolean | `true` | Pi有効時の各skillを選択（pluginとは独立） |
| `modules.pi.settingsMode` | `"declarative"` / `"merge"` | `"declarative"` | mergeは全HMユーザーのsettingsをwritableに維持 |
| `modules.pi.piSessionsSource` | null または package | `null` | nullは共有revision。指定時はconsumerがhash固定したsource（`extensions/pi-sessions.ts`のlayoutを維持） |
| `modules.pi.systemWide` | boolean | `false` | Pi有効時だけPi/context-mode CLIをsystemPackagesにも導入 |

関連するHM標準optionと共有設定:

- `programs.pi-coding-agent.enable=true`、`package=attopkgs.pi`。
- `extraPackages`: Bun、Git、tmux、context-mode。tmux/context-modeは`home.packages`にも追加します。
- `configDir`: 標準HM optionで変更できます。settings・AGENTS配置先に追従します。skillsは共通探索先`~/.agents/skills/`を使います。
- `settings.packages`: 共有既定は`[]`。管理extensionはsettingsに依存しない自動探索で読み、利用者の追加packageはこの標準optionへ登録できます。`settings.defaultTools`: `read`, `grep`, `find`, `ls`, `bash`, `edit`, `write`, `codemode`、Mermaid Studio有効時は`mermaid_diagram`も追加。
- `settings.sessions.autoTitle.refreshTurns=4`。
- `home.file`: AGENTS、`<configDir>/extensions/<name>`の小さな生成manifest directory、共通探索先`~/.agents/skills/`の個別skill。従来のextension directory symlinkを同じHM管理pathで置換し、manifestは元sourceの絶対entryを参照します。実行codeとruntime依存は元sourceに残します。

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
    plugins.pi-usage.enable = false;
    skills.ponytail-review.enable = false;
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
- 管理extensionはHM生成manifestの`pi.extensions`をPiが自動探索します。生成manifestの`pi.skills = []`と別配置のskillsで個別switchを独立させます。既存`settings.packages`が共有既定を上書きするmergeモードでも管理extensionは失われません。`pi-review`は`pi-review/`（entry `extensions/index.ts`）、`pi-usage`はrepo root（entry `index.ts`）、`pi-keep-going`もrepo root（entry `src/index.ts`）です。runtimeの`npm install`は不要です。追加の利用者extensionは標準HMの`settings.packages` / `settings.extensions`で登録してください。
- `/review`はGitを利用します。`@bacnh85/pi-subagent`は任意で、未導入時は同じsessionのread-only reviewへfallbackします。このmoduleはsubagentを追加しません。
- `/usage`はproviderのruntime認証を利用してstartup・定期チェックとfooter表示を行います。widgetはupstream既定でopt-inです。providerによってfallbackの最小model probeが課金・quotaを消費し得ます。自動network checkを止める場合は標準HMの`home.sessionVariables.PI_USAGE_PROACTIVE = "false";`を利用できます（手動`/usage`はチェックします）。credentialや`pi-usage.json`はこのmoduleで管理しません。
- `/kg`は一度だけのfollow-up予約とusage-limit後の自動継続を提供します。**auto-resumeはupstream既定で有効**（reset + 90秒、session上限5回、最大待ち24時間）です。設定は`<agentDir>/keep-going.json`とtrusted projectの`.pi/keep-going.json`で、無効化は`{"autoResume":{"enabled":false}}`。scheduled jobsはsession custom entries、leaseは`<agentDir>/keep-going/locks`へruntimeで保存され、このmoduleは管理しません。provider認証はPiから取得し、Gemini project IDのみPiのstored credential APIを参照します。実認証・quota reset・予約発火は未検証です。
- 3つのextensionに外部runtime npm dependenciesはなく、Node標準libraryとPi供給APIを使います。ただしreview/usageのupstream peer範囲はそれぞれ`>=0.84.3 <1.0.0` / `>=0.85.0 <1`で、Pi 1.0.2は範囲外です。3つとも1.0.2の実loaderでHM評価sourceのsymlink探索・import・command/event登録は確認していますが、認証付きprovider通信・対話reviewの実動作は未検証です。keep-goingのpeer範囲`>=0.80.8`は1.0.2を含みます。
- Ponytail・context-mode・Mermaid Studioもmanifestのskill探索を抑制し、各skillだけを`~/.agents/skills/`へ登録します。pluginとskillのswitchは独立です。plugin無効でもskillを有効にできますが、extensionのtoolを使うskillはそのtoolが利用できません。context-mode CLIはplugin有効時だけHM/system-wideへ追加します。
- 有効な設定は直接`home-manager.users`へ追加したユーザーにも適用されます。provider/model・秘密・実行権限・ネットワークアクセスの運用は各利用側で管理します。

## 個別switchと追加方法

plugin名: `context-mode`, `pi-sessions`, `pi-review`, `pi-usage`,
`pi-keep-going`, `ponytail`, `pi-mermaid-studio`。

skill名: `find-skills`, `grilling`, `improve-codebase-architecture`,
`pi-mermaid-studio`, `ponytail`, `ponytail-audit`, `ponytail-debt`,
`ponytail-gain`, `ponytail-help`, `ponytail-review`, `context-mode`,
`ctx-doctor`, `ctx-index`, `ctx-insight`, `ctx-purge`, `ctx-search`,
`ctx-stats`, `ctx-upgrade`。

共有resource追加は`modules/pi/resources.nix`のplugin catalogへ`{ source; entry; }`、skill catalogへsourceを追加します。
公開boolean optionとHM選択は自動生成されるため、各resourceのoption定義を
`default.nix` / `home.nix`へ増やす必要はありません。
`settingsMode = "merge"`では既存の手編集`packages` / `defaultTools`も優先します。
旧共有moduleが自動登録した`/nix/store/<hash>-context-mode-1.0.169/lib/context-mode`形式の
**string entryだけ**はmerge時に除去し、生成manifestと個別skillsへ移行します。
それ以外のpackageや、明示filter付きobject entryは保持します。後者や独自extensionを
別途登録している場合は共有switchとは独立に読み込まれるため、backup後に利用者側で調整します。
switchは共有設定のみを制御し、利用者が別途登録したextension/skillは削除しません。

## Mermaid StudioのSSH閲覧

Mermaid Studioは図のcreate/update時にworkbench URLを返し、`127.0.0.1`の
OS割当portで待ち受けます。**37421等の固定default portはありません**。
`modules/pi/mermaid-ssh.md`の案内は`plugins.pi-mermaid-studio.enable = true`のときだけ生成AGENTSへ追記し、URLとともに転送コマンドを表示するよう促します。plugin無効時は、skillが有効でもAGENTSにMermaid案内を含めません。

local端末で、実URLのREMOTE_PORTと未使用のLOCAL_PORTへ置き換えて実行します:

```sh
ssh -N -T -o ExitOnForwardFailure=yes -L 127.0.0.1:LOCAL_PORT:127.0.0.1:REMOTE_PORT user@server
```

URLのportだけをLOCAL_PORTへ変更してlocalブラウザで開き、
`/t/TOKEN/`と`?id=...`はそのまま保持します。SSH aliasやport/jump設定は既存のものを使います。
tokenは図の閲覧・編集権限を持つruntime capabilityなので公開・永続記録しないでください。
PiとSSHを起動したままにし、新session/projectのURLではport/tokenを再確認します。
headless環境では`open` / `/mermaid`によるserver側browser起動を避けます。
firewall開放・公開bind・`ssh -g`は不要です。development VMのPi 1.0.2で図のvalidate/create・token付きHTTP・未認証拒否と、実際の動的portへのSSH local転送を確認しています。tokenは検証logへ出していません。実ブラウザの描画・編集・export UIは別途確認してください。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pi/default.nix) / [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pi/home.nix): enable、HM設定、固定extension・skills取得。
- [Pi package](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/pi.nix) / [context-mode package](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/context-mode.nix): version/hashとadapter依存のoverride。
- [評価テスト](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/pi.nix) / [consumer入力テスト](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/common-consumer-options.nix): settings、version、skills、追加extensionのmanifest/entry/source配置・無効時の分離、configDir移動、source選択、system-wide導入を検証。取得物の実体化には`--read-write-mode`が必要になる場合があります。
- `modules/pi/test-resources.mjs`: Pi package rootとbuild済みHM manifest directoryを渡し、実loaderで自動探索・元entryのimport・Mermaid validate/create・token付きHTTPと未認証拒否をtemp projectだけで確認します。実provider認証・対話UIは使いません。
- [merge sandboxテスト](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pi/test-merge-settings.py): `python3 modules/pi/test-merge-settings.py /path/to/nixpkgs /path/to/home-manager`。評価した実activationを一時directoryだけで実行し、再帰merge・0600/owner・不正入力・旧symlink・dry-runを検証します。
