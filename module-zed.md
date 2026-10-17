# zed

Zed editorを全Home Managerユーザーへ設定します。**Scope:** HM。自動依存なし。packageはホストの `pkgs.zed-editor` を維持し、取得元・version・認証状態を変更しません。

## 設定項目

| option | 型 | 既定値 |
| --- | --- | --- |
| `modules.zed.enable` | bool | false |
| `modules.zed.userSettings` | JSON value | `{}`。全HMユーザーへ上書き可能な既定値 |
| `modules.zed.codexAcp.npmPolicy` | enum | `"default"`（npm設定を管理しない）、または `"bounded-offline"` |

`bounded-offline` は `~/.local/share/zed/external_agents/registry/npx/codex-acp/.npmrc` に次のpolicyを生成します:

```ini
audit=false
fetch-retries=1
fetch-retry-maxtimeout=5000
fetch-retry-mintimeout=1000
fetch-timeout=10000
prefer-offline=true
```

cache優先でありネットワーク禁止ではありません。codex-acpのversionを新たに固定・更新したり、npm installをactivationで実行したりしません。

## 設定例

```nix
modules.zed = {
  enable = true;
  userSettings = {
    autosave = "on_focus_change";
    agent_servers."codex-acp".default_config_options.reasoning_effort = "xhigh";
  };
  codexAcp.npmPolicy = "bounded-offline";
};
```

標準HM `programs.zed-editor` のpackage・mutableUserSettings等は標準HMの方法で上書きできます。userSettingsはHM標準のmutable mergeに渡し、独自activationは作りません。無効時はeditor設定・npmrcを作りません。`"default"` は既存npmrcの手動削除やruntime変更を行う意味ではありません。

## 実装

`modules/zed/default.nix` が公開optionとHM接続、`home.nix` がeditor設定とnpm policyを実装します。
