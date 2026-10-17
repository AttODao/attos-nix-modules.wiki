# claude-code

Claude Codeを標準HMの`programs.claude-code`で導入し、[pi](module-pi)と同じcatalogのうちClaude Codeで動くskillsとcontext-mode MCP serverを全Home Manager（HM）ユーザーへ適用します。scopeはHMです。別moduleの自動依存はありません。

[共通設定](Home)の共有flake import・HM設定が前提です。

## Packageとバージョン

| Package・取得物 | 固定version / revision |
| --- | --- |
| `attopkgs.claude-code` | **2.1.302**。共有flakeのinput `claude-code-nix`（[sadjow/claude-code-nix](https://github.com/sadjow/claude-code-nix)、`flake = false`）の`package.nix`を利用ホストのpkgsでbuild。revisionは共有`flake.lock`で`69ea6acabd545898cd2764a12c293ead05fd7e84`（`sha256-h0ocvti7xZNzf6bhS1bvwr7L0fLTicWfvO11Xn1zR3s=`）に固定。native binaryもupstream側でhash固定。管理MCP・personal pluginに2.1.157以上が必要 |
| `attopkgs.context-mode` | **1.0.169**（[pi](module-pi)と同じoverride） |
| skills | `modules/pi/resources.nix`のrevision/hashをPiと共有 |

## 設定項目

| 独自option | 型 | 既定値 | 必須条件 |
| --- | --- | --- | --- |
| `modules.claude-code.enable` | boolean | `false` | 使用時に`true` |
| `modules.claude-code.skills.<name>.enable` | boolean | `true` | 有効時の各skillを選択 |
| `modules.claude-code.contextMode.enable` | boolean | `true` | context-mode MCP serverとCLIを登録 |
| `modules.claude-code.lsp.<name>.enable` | boolean | `false` | `nixd` / `rust-analyzer` / `gopls`をClaude CodeのLSPへ登録 |

skill名: `grilling`, `improve-codebase-architecture`,
`ponytail`, `ponytail-audit`, `ponytail-debt`, `ponytail-gain`,
`ponytail-help`, `ponytail-review`, `context-mode`, `ctx-doctor`,
`ctx-index`, `ctx-insight`, `ctx-purge`, `ctx-search`, `ctx-stats`。

Pi catalogから次は除外します:

- `pi-mermaid-studio`: Pi extensionの`mermaid_diagram` toolが前提です。
- `ctx-upgrade`: GitHubから取得してinstallを書き換えるため、read-onlyのNix管理installと両立しません。更新は共有側の`packages/by-name/co/context-mode/package.nix`で行います。
- `find-skills`: `npx skills add`でNix管理外へskillを追加するため除外します。

関連するHM標準optionと共有設定:

- `programs.claude-code.enable=true`、`package=attopkgs.claude-code`（auto updater無効のwrapper）。更新は共有repoで`nix flake update claude-code-nix`を実行します。Cachixは使わず各ホストでbuildします。
- `programs.claude-code.skills.<name>`: `<configDir>/skills/<name>`へ配置します。共有値は`lib.mkDefault`です。
- `programs.claude-code.mcpServers.context-mode.command`: `attopkgs.context-mode`のCLI（引数なしでMCP serverを起動）。HMの生成personal plugin `~/.claude/skills/claude-code-home-manager`（manifest名`hm`）から読み込まれ、toolは`mcp__plugin_hm_context-mode__ctx_*`になります。
- context-mode有効時は`home.packages`にもCLIを追加します（skillのCLI fallback用）。

## 設定例

```nix
{ lib, ... }:
{
  modules.home-manager.users = [ "alice" ];
  nixpkgs.config.allowUnfreePredicate =
    pkg: builtins.elem (lib.getName pkg) [ "claude-code" "context-mode" ];
  modules.claude-code = {
    enable = true;
    skills.ctx-insight.enable = false;
  };

  home-manager.users.alice.programs.claude-code.settings.model = "opus";
}
```

## 設定の注意

- **claude-code・context-modeのunfree許可は利用側で必要**です。
- 共有moduleは`settings.json`を生成しません。`/model`・`/config`等のruntime変更を保持するためです。利用者が標準HMの`programs.claude-code.settings`を設定すると、HMはread-only symlinkで管理します。
- 認証（`~/.claude/.credentials.json`）・`~/.claude.json`・session履歴は管理しません。各ユーザーがruntimeで`claude`の`/login`を実行します。Claudeのサブスクリプション認証は、Anthropicの規約上Claude Code本体で使います。
- context-modeのClaude Code hooks（PreToolUse routing、curl/WebFetchのblock等）は導入しません。upstream hookはplugin rootの自己修復・書換えを前提にしており、Nix storeと両立しないためです。MCP toolとskillだけを使います。
- context-modeのdataは`~/.claude/context-mode/`へruntimeで保存され、このmoduleは管理しません。
- [paseo](module-paseo)も有効なホストでは、Paseoの`claude` providerを自動で有効にします。
- Ponytailはskillのみを導入し、upstream Claude plugin（mode自動有効化hooks）は含めません。
- skillとMCPのswitchは独立です。`contextMode.enable = false`でもctx系skillを有効にできますが、MCP toolは使えなくなります。
- 有効な設定は、`home-manager.users`へ直接追加したユーザーにも適用されます。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/claude-code/default.nix) / [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/claude-code/home.nix): enable、skill選択、MCP登録。
- 実体化したHM home filesをsandbox HOMEへ置き、Claude Code 2.1.285（nixpkgs版）の`claude plugin list`で生成plugin `hm@skills-dir`が`loaded`になることを確認しました。context-mode 1.0.169のMCP initialize / tools/listも確認済みです。実認証での対話・skill起動は未検証です。
