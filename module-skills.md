# skills

[Pi](module-pi)と[Claude Code](module-claude-code)が共有するagent skillsを、全Home Manager（HM）ユーザーへ導入します。各skillは対応agentのmoduleが有効なときだけ配置します。

**Scope:** HM（optionはNixOS側）。自動依存はありません。`modules.pi`・`modules.claude-code`の有効時に自動で有効化されます。

## Packageとバージョン

| 取得物 | 使うskill |
| --- | --- |
| `mattpocock/skills` | grilling / improve-codebase-architecture |
| `vercel-labs/skills` | find-skills |
| `DietrichGebert/ponytail` | ponytail系（Piのponytail extensionも同じ固定を使用） |
| `attopkgs.context-mode` | ctx系（PiへはPi tool用の`pi/skills`、Claude CodeへはMCP tool用の`skills`の写し） |
| `attopkgs.pi-mermaid-studio` | pi-mermaid-studio |

repoのrevision・hashは`modules/skills/sources.nix`、packageの版は各`package.nix`にあり、週次の`update/packages`が`update-nix-fetchgit`で更新します。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.skills.ctx-doctor.enable` | boolean | `true` | Install the shared skill ctx-doctor for pi and claude-code when those agents are enabled. |
| `modules.skills.ctx-stats.enable` | boolean | `true` | Install the shared skill ctx-stats for pi and claude-code when those agents are enabled. |
| `modules.skills.ctx-upgrade.enable` | boolean | `true` | Install the shared skill ctx-upgrade for pi when those agents are enabled. |
| `modules.skills.enable` | boolean | `false` | Whether to enable shared agent skills for Pi and Claude Code. |
| `modules.skills.find-skills.enable` | boolean | `true` | Install the shared skill find-skills for pi when those agents are enabled. |
| `modules.skills.grilling.enable` | boolean | `true` | Install the shared skill grilling for pi and claude-code when those agents are enabled. |
| `modules.skills.improve-codebase-architecture.enable` | boolean | `true` | Install the shared skill improve-codebase-architecture for pi and claude-code when those agents are enabled. |
| `modules.skills.pi-mermaid-studio.enable` | boolean | `true` | Install the shared skill pi-mermaid-studio for pi when those agents are enabled. |
| `modules.skills.ponytail.enable` | boolean | `true` | Install the shared skill ponytail for pi and claude-code when those agents are enabled. |
| `modules.skills.ponytail-audit.enable` | boolean | `true` | Install the shared skill ponytail-audit for pi and claude-code when those agents are enabled. |
| `modules.skills.ponytail-debt.enable` | boolean | `true` | Install the shared skill ponytail-debt for pi and claude-code when those agents are enabled. |
| `modules.skills.ponytail-gain.enable` | boolean | `true` | Install the shared skill ponytail-gain for pi and claude-code when those agents are enabled. |
| `modules.skills.ponytail-help.enable` | boolean | `true` | Install the shared skill ponytail-help for pi and claude-code when those agents are enabled. |
| `modules.skills.ponytail-review.enable` | boolean | `true` | Install the shared skill ponytail-review for pi and claude-code when those agents are enabled. |

<!-- attos-options:end -->

| 対応agent | skill名 |
| --- | --- |
| Pi・Claude Code | `grilling`, `improve-codebase-architecture`, `ponytail`, `ponytail-audit`, `ponytail-debt`, `ponytail-gain`, `ponytail-help`, `ponytail-review`, `ctx-doctor`, `ctx-stats` |
| Piのみ | `pi-mermaid-studio`, `find-skills`, `ctx-upgrade` |

Piのみの理由:

- `pi-mermaid-studio`: Pi extensionの`mermaid_diagram` toolが前提です。
- `find-skills`: `npx skills add`でNix管理外へskillを追加します。
- `ctx-upgrade`: installを書き換えるため、read-onlyのNix管理installと両立しません。context-modeの更新は`packages/by-name/co/context-mode/package.nix`で行います。

配置先（共有値は`lib.mkDefault`）。catalogの`source`はpath、またはagentごとのpathのattrset（`{ pi = …; claude-code = …; }`）です:

- Pi: `home.file`で`~/.agents/skills/<name>`（Piの共通探索先）。
- Claude Code: 標準HMの`programs.claude-code.skills.<name>`（`<configDir>/skills/<name>`）。

## 設定例

```nix
{
  modules.home-manager.users = [ "alice" ];
  modules.pi.enable = true;
  modules.claude-code.enable = true;
  modules.skills = {
    ctx-stats.enable = false; # 両agentから外す
    find-skills.enable = false;
  };
}
```

## 設定の注意

- 選択はagent共通です。片方のagentだけからskillを外すoptionはありません。
- `modules.skills.enable = true`だけではskillを配置しません。Pi・Claude Codeのどちらかを有効にします。
- skillとextension・MCPのswitchは独立です。Piの`plugins.<name>.enable`や`claude-code.contextMode.enable`を無効にしてもskillは残り、toolを使うskillはそのtoolを使えません。
- 利用者が別途配置したskillは削除しません。

## 追加方法

`modules/skills/catalog.nix`へ`<name> = { source; agents = [ "pi" "claude-code" ]; };`を追加します。新しいrepoは`modules/skills/sources.nix`で固定します。公開optionと配置は自動生成されます。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/skills/default.nix): enableと各skillのoption、HM接続。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/skills/home.nix): 有効なagentへの配置。
- [catalog.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/skills/catalog.nix) / [sources.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/skills/sources.nix): skillの取得元・対応agentとrepo固定。
