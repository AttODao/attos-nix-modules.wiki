# zed

Zed editorを全Home Managerユーザーへ設定します。**Scope:** HM。自動依存なし。packageはホストの `pkgs.zed-editor`（HMの既定）を使い、取得元・version・認証状態を変更しません。

## 設定項目

| option | 型 | 既定値 |
| --- | --- | --- |
| `modules.zed.enable` | bool | false |
| `modules.zed.installEditor` | bool | true。falseでZed本体を入れず、`settings.json`だけを管理する |

`installEditor = false` はZedのSSH接続先としてだけ使うホスト向けです。接続先でZedが起動するremote serverも管理する`settings.json`を読むため、agent等の設定は接続先にも必要です。

[claude-code](module-claude-code)が有効なホストでは、Claude Agent（`agent_servers.claude-acp`）にNixの `claude` を使わせます（`env.CLAUDE_CODE_EXECUTABLE`）。claude-agent-acpに同梱されるgeneric Linux向けbinaryはNixOSで起動できないためです。各leafは `mkDefault` で、ユーザー側の `programs.zed-editor.userSettings` と結合されます。

## 設定例

```nix
{
  modules.zed.enable = true;
  home-manager.users.alice.programs.zed-editor.userSettings = {
    autosave = "on_focus_change";
  };
}
```

SSH接続先専用のホスト:

```nix
modules.zed = {
  enable = true;
  installEditor = false;
};
```

package・`userSettings`・`mutableUserSettings`・extension等は標準HM `programs.zed-editor` で設定・上書きします。

## 実装

`modules/zed/default.nix` が公開optionとHM接続、`home.nix` がeditor設定を実装します。
