# skills

[Pi](module-pi)と[Claude Code](module-claude-code)が共有するagent skillsを、全Home Manager（HM）ユーザーへ導入します。各skillは対応agentのmoduleが有効なときだけ配置します。

**Scope:** HM（optionはNixOS側）。自動依存はありません。`modules.pi`・`modules.claude-code`の有効時に自動で有効化されます。

## Packageとバージョン

| 取得物 | 固定version / revision |
| --- | --- |
| `mattpocock/skills` | `49dd158d1076134a641b33efb035946536778336`（grilling / improve-codebase-architecture） |
| `vercel-labs/skills` | `13e4063a1cf913f5606d57d42ab83a86f5001e04`（find-skills） |
| `DietrichGebert/ponytail` | **v5.3.2**（ponytail系。Piのponytail extensionも同じ固定を使用） |
| `attopkgs.context-mode` | **2.1.5**（ctx系。PiへはPi tool用の`pi/skills`、Claude CodeへはMCP tool用の`skills`の写し） |
| `attopkgs.pi-mermaid-studio` | **0.2.1**（pi-mermaid-studio） |

repoの固定は`modules/skills/sources.nix`にあり、週次の`update/packages`が`update-nix-fetchgit`で更新します。

## 設定項目

| 独自option | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `modules.skills.enable` | bool | `false`。Pi・Claude Code有効時は自動で`true` |
| `modules.skills.<name>.enable` | bool | `true`。各skillを選択 |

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
