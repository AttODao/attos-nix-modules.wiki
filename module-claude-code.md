# claude-code

Claude Codeを標準HMの`programs.claude-code`で導入し、context-mode MCP serverを全Home Manager（HM）ユーザーへ適用します。scopeはHMです。自動依存は[skills](module-skills)で、Piと共通のskillのうちClaude Codeで動くものを導入します（skillの選択・固定・除外理由はそちらを参照）。

## Packageとバージョン

| Package・取得物 | 固定場所 |
| --- | --- |
| `attopkgs.claude-code` | 共有flakeのinput `claude-code-nix`（[sadjow/claude-code-nix](https://github.com/sadjow/claude-code-nix)、`flake = false`）の`package.nix`を利用ホストのpkgsでbuild。revisionは共有`flake.lock`を参照。native binaryもupstream側でhash固定。管理MCP・personal pluginに2.1.157以上が必要 |
| `attopkgs.context-mode` | `packages/by-name/co/context-mode/package.nix`（[pi](module-pi)と同じoverride） |
| skills | [skills](module-skills)（`modules/skills/sources.nix`でPiと共有） |

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.claude-code.contextMode.enable` | boolean | `true` | Register the context-mode MCP server whose tools the context-mode skills use. |
| `modules.claude-code.enable` | boolean | `false` | Whether to enable shared Claude Code configuration. |
| `modules.claude-code.lsp.gopls.enable` | boolean | `false` | Whether to enable the gopls language server for Claude Code. |
| `modules.claude-code.lsp.nixd.enable` | boolean | `false` | Whether to enable the nixd language server for Claude Code. |
| `modules.claude-code.lsp.rust-analyzer.enable` | boolean | `false` | Whether to enable the rust-analyzer language server for Claude Code. |

<!-- attos-options:end -->

関連するHM標準optionと共有設定:

- `programs.claude-code.enable=true`、`package=attopkgs.claude-code`（auto updater無効のwrapper）。更新は共有repoで`nix flake update claude-code-nix`を実行します。Cachixは使わず各ホストでbuildします。
- `programs.claude-code.skills.<name>`: [skills](module-skills)が設定し、`<configDir>/skills/<name>`へ配置されます。共有値は`lib.mkDefault`です。
- `programs.claude-code.mcpServers.context-mode`: `attopkgs.context-mode`のCLIを`server --agent claude-code`で起動（2.xは引数なしではusageを表示するだけ）。HMの生成personal plugin `~/.claude/skills/claude-code-home-manager`（manifest名`hm`）から読み込まれ、toolは`mcp__plugin_hm_context-mode__ctx_*`になります。
- context-mode有効時は`home.packages`にもCLIを追加します（skillのCLI fallback用）。

## 設定例

```nix
{ lib, ... }:
{
  modules.home-manager.users = [ "alice" ];
  nixpkgs.config.allowUnfreePredicate =
    pkg: builtins.elem (lib.getName pkg) [ "claude-code" "context-mode" ];
  modules.claude-code.enable = true;
  modules.skills.ctx-stats.enable = false; # Piからも外れる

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

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/claude-code/default.nix) / [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/claude-code/home.nix): enable、skills依存、MCP登録。
