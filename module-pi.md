# pi

Pi coding agentにcontext-mode、session連携、review・usage・継続支援のextensionを組み込み、全Home Manager（HM）ユーザーへ適用します。scopeはHMです。自動依存は[skills](module-skills)（skillの選択・固定はそちらを参照）で、[paseo](module-paseo)からは自動有効化されます。

## Packageとバージョン

| Package・取得物 | 固定場所 |
| --- | --- |
| `attopkgs.pi` / `attopkgs.context-mode` / `attopkgs.pi-mermaid-studio` | 各`packages/by-name/*/<name>/package.nix`（source・npm dependenciesをhash固定） |
| pi-sessions / pi-review / pi-usage / pi-keep-going | `modules/pi/resources.nix`のrevision・hash |
| ponytail | `modules/skills/sources.nix`の固定を共有 |
| `pi-mcp-adapter` | `modules/pi/resources.nix`のnpm version指定を`settings.packages`へ登録（取得はPiのruntime、Nix hash固定なし） |
| `pkgs.bun` / `pkgs.git` / `pkgs.tmux`、base derivationのbuild環境 | 利用ホストのnixpkgsに依存 |

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.pi.enable` | boolean | `false` | Whether to enable shared Pi configuration. |
| `modules.pi.plugins.context-mode.enable` | boolean | `true` | Install the bundled Pi plugin context-mode (catalog in `modules/pi/resources.nix`). |
| `modules.pi.plugins.pi-keep-going.enable` | boolean | `true` | Install the bundled Pi plugin pi-keep-going (catalog in `modules/pi/resources.nix`). |
| `modules.pi.plugins.pi-mcp-adapter.enable` | boolean | `true` | Install the bundled Pi plugin pi-mcp-adapter (catalog in `modules/pi/resources.nix`). |
| `modules.pi.plugins.pi-mermaid-studio.enable` | boolean | `true` | Install the bundled Pi plugin pi-mermaid-studio (catalog in `modules/pi/resources.nix`). |
| `modules.pi.plugins.pi-review.enable` | boolean | `true` | Install the bundled Pi plugin pi-review (catalog in `modules/pi/resources.nix`). |
| `modules.pi.plugins.pi-sessions.enable` | boolean | `true` | Install the bundled Pi plugin pi-sessions (catalog in `modules/pi/resources.nix`). |
| `modules.pi.plugins.pi-usage.enable` | boolean | `true` | Install the bundled Pi plugin pi-usage (catalog in `modules/pi/resources.nix`). |
| `modules.pi.plugins.ponytail.enable` | boolean | `true` | Install the bundled Pi plugin ponytail (catalog in `modules/pi/resources.nix`). |

<!-- attos-options:end -->

関連するHM標準optionと共有設定:

- `programs.pi-coding-agent.enable=true`、`package=attopkgs.pi`。
- `extraPackages`: Bun、Git、tmux、context-mode。tmux/context-modeは`home.packages`にも追加します。
- `configDir`: 標準HM optionで変更できます。settings・AGENTS（`context`）の配置先に追従します。skillsは[skills](module-skills)が共通探索先`~/.agents/skills/`へ配置します。
- `settings`のlist（`packages`・`defaultTools`）はユーザー側の定義と結合し、`sessions.autoTitle.refreshTurns`は`mkDefault`です。`settings.packages`: 共有既定は`pi-mcp-adapter`有効時その1件、無効時`[]`。それ以外の管理extensionはsettingsに依存しない自動探索で読み、利用者の追加packageはこの標準optionへ登録できます。`settings.defaultTools`: `read`, `grep`, `find`, `ls`, `bash`, `edit`, `write`, `codemode`、Mermaid Studio有効時は`mermaid_diagram`も追加。
- `settings.sessions.autoTitle.refreshTurns=4`。
- `context`（`mkDefault`）: 共通AGENTS.md（Mermaid Studio有効時はSSH閲覧の案内を追記）。
- `home.file`: `<configDir>/extensions/<name>`の小さな生成manifest directory。manifestは元sourceの絶対entryを参照します。実行codeとruntime依存は元sourceに残します。

## 設定例

```nix
{ lib, ... }:
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  nixpkgs.config.allowUnfreePredicate =
    pkg: lib.getName pkg == "context-mode";
  modules.pi = {
    enable = true;
    plugins.pi-usage.enable = false;
  };
  modules.skills.ponytail-review.enable = false; # skillは共通選択

  home-manager.users.alice = {
    home.stateVersion = "25.11"; # 既存の値を保持
    programs.pi-coding-agent.configDir = "/home/alice/custom-pi";
    programs.pi-coding-agent.settings.sessions.autoTitle.refreshTurns = 6;
    # 書き換え可能なsettings.jsonにする場合（宣言値がactivationごとに優先される）
    programs.pi-coding-agent.mutableSettings = true;
  };
}
```

## 設定の注意

- **context-modeのunfree許可は利用側で必要**です。共有flakeは勝手に許可しません。ホストのnixpkgsに`pi-coding-agent`・`context-mode`と、固定HM revisionの`programs.pi-coding-agent`に対応するpackage構造が必要です。
- Pi・context-modeのoverrideはホスト側base derivationに依存します。
- extensionのsourceはHM管理です。settings.jsonは既定でHMのsymlinkです。Piの実行中の変更を残したい場合は標準HMの`programs.pi-coding-agent.mutableSettings = true`を使います（HMのmergeで、宣言した値がactivationごとに優先されます）。`auth.json`、session履歴、その他可変データは管理しません。
- 管理extensionはHM生成manifestの`pi.extensions`をPiが自動探索します。生成manifestの`pi.skills = []`と別配置のskillsで個別switchを独立させます。`pi-review`は`pi-review/`（entry `extensions/index.ts`）、`pi-usage`はrepo root（entry `index.ts`）、`pi-keep-going`もrepo root（entry `src/index.ts`）です。runtimeの`npm install`は不要です。追加の利用者extensionは標準HMの`settings.packages` / `settings.extensions`で登録してください。
- `/review`はGitを利用します。`@bacnh85/pi-subagent`は任意で、未導入時は同じsessionのread-only reviewへfallbackします。このmoduleはsubagentを追加しません。
- `/usage`はproviderのruntime認証を利用してstartup・定期チェックとfooter表示を行います。widgetはupstream既定でopt-inです。providerによってfallbackの最小model probeが課金・quotaを消費し得ます。自動network checkを止める場合は標準HMの`home.sessionVariables.PI_USAGE_PROACTIVE = "false";`を利用できます（手動`/usage`はチェックします）。credentialや`pi-usage.json`はこのmoduleで管理しません。
- `/kg`は一度だけのfollow-up予約とusage-limit後の自動継続を提供します。**auto-resumeはupstream既定で有効**（reset + 90秒、session上限5回、最大待ち24時間）です。設定は`<agentDir>/keep-going.json`とtrusted projectの`.pi/keep-going.json`で、無効化は`{"autoResume":{"enabled":false}}`。scheduled jobsはsession custom entries、leaseは`<agentDir>/keep-going/locks`へruntimeで保存され、このmoduleは管理しません。provider認証はPiから取得し、Gemini project IDのみPiのstored credential APIを参照します。
- 3つのextensionに外部runtime npm dependenciesはなく、Node標準libraryとPi供給APIを使います。review/usageのupstream peer範囲は固定したPiより古い版を指していることがあるので、Piやextensionを更新するときは、manifest経由のimportとcommand/event登録が通ることを確認してください。
- Ponytail・context-mode・Mermaid Studioもmanifestのskill探索を抑制し、各skillは[skills](module-skills)が`~/.agents/skills/`へ登録します。pluginとskillのswitchは独立です。plugin無効でもskillを有効にできますが、extensionのtoolを使うskillはそのtoolが利用できません。context-mode CLIはplugin有効時だけ`home.packages`へ追加します。

## 個別switchと追加方法

plugin名: `context-mode`, `pi-mcp-adapter`, `pi-sessions`, `pi-review`, `pi-usage`,
`pi-keep-going`, `ponytail`, `pi-mermaid-studio`。

skill名と追加方法は[skills](module-skills)を参照してください。

共有plugin追加は`modules/pi/resources.nix`のplugin catalogへ`{ source; entry; }`（npm packageは`{ package; }`）を追加します。
公開boolean optionとHM選択は自動生成されるため、各pluginのoption定義を
`default.nix` / `home.nix`へ増やす必要はありません。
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
`/t/TOKEN/`と`?id=...`はそのまま保持します。
tokenは図の閲覧・編集権限を持つruntime capabilityなので公開・永続記録しないでください。
PiとSSHを起動したままにし、新session/projectのURLではport/tokenを再確認します。
headless環境では`open` / `/mermaid`によるserver側browser起動を避けます。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pi/default.nix) / [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pi/home.nix): enable、HM設定、固定extension取得（[resources.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pi/resources.nix)のplugin catalog）。
- [Pi package](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/pi/pi/package.nix) / [context-mode package](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/co/context-mode/package.nix): version/hashとadapter依存のoverride。
