# vscode

VS Codeを全Home Manager（HM）ユーザーへ有効化し、共通keybindingを設定します。scopeはHMのみ。自動有効化する依存moduleはありません。

[共通設定](Home)の共有flake import・HM設定が前提です。現在の作業ツリーを記載しています。

## Packageとバージョン

moduleは`programs.vscode.package`を指定せず、固定HM revisionの標準既定値を使います。VS Codeのversionは**利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）**。共有moduleでextensionやOCI imageを固定していません。

利用側flakeで実際に選ばれたpackageのversionを確認します（`HOST`・`alice`を置換）。

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.config.home-manager.users.alice.programs.vscode.package.version'
```

## 設定項目

| 独自option | 型 | 既定値 | 必須条件 |
| --- | --- | --- | --- |
| `modules.vscode.enable` | boolean | `false` | 使用時に`true` |

HM標準`programs.vscode.enable=true`と`programs.vscode.profiles.default.keybindings`を設定します。主な変更:

| key | 共有設定の意図 |
| --- | --- |
| `Ctrl+J` | 既定のpanel toggleを解除 |
| `Ctrl+Alt+J` | panel toggle |
| `Ctrl+Q` | 既定のquitを解除 |
| `Ctrl+Space` | editor suggest、focusSuggestion、details、およびterminal suggest / details / sendSequenceの既定割当を解除 |
| `Ctrl+Alt+Space` | editorは編集可能・completion providerあり・suggest非表示時にsuggest起動。terminalはfocusあり・terminal suggest有効・suggest非表示時に起動 |

追加調整はHM標準`programs.vscode.package`、`profiles.default.userSettings`・`extensions`・`keybindings`を使います。listの追加は通常mergeされ、完全置換なら`lib.mkForce`です。

## 設定例

共有flakeをimportしたホスト:

```nix
{ lib, ... }:
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  # 標準のMicrosoft VS Codeを使う場合のlicense許可。
  nixpkgs.config.allowUnfreePredicate = pkg: lib.getName pkg == "vscode";
  modules.vscode.enable = true;
  home-manager.users.alice = {
    home.stateVersion = "25.11";
    programs.vscode.profiles.default.userSettings = {
      "editor.fontSize" = 14;
    };
    programs.vscode.profiles.default.keybindings = lib.mkAfter [
      { key = "ctrl+alt+t"; command = "workbench.action.terminal.toggleTerminal"; }
    ];
  };
}
```

Microsoft版の代わりにVSCodiumを使うなら`home-manager.users.alice.programs.vscode.package = pkgs.vscodium;`を`{ pkgs, ... }:`のホストmoduleで指定できます。extensionのlicense許可・対応は利用側で確認してください。

## 設定の注意

- Microsoft VS Codeを選ぶ場合のunfree許可は利用側です。共有moduleは許可しません。
- Ctrl+Spaceの既定割当を複数解除しているため、入力メソッドや独自extensionのkeybindingとの衝突を確認してください。
- suggestが既に表示中の場合に使うfocus/details bindingをこのmoduleが新たに追加するわけではありません。実際の条件は`home.nix`の`when`を確認します。
- userSettings・keybindingsはHMの生成対象です。手編集から移行するときは内容を宣言的設定へ移し、既存ファイル衝突を確認します。
- 拡張・言語環境・認証・workspace・remote接続先は共有側では管理しません。[公開サービス](module-public-services)の`code-server`登録とも別機能です。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/vscode/default.nix): enableとHM接続。
- [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/vscode/home.nix): 11件のkeybinding。
- [評価テスト](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/vscode.nix): package導入・bindingの順序/command/when・activationを検証。
