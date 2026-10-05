# opencloud-client

OpenCloudデスクトップ同期クライアントを全Home Manager（HM）ユーザーへ導入し、systemd user serviceで起動します。scopeはNixOS + HM。別moduleの自動依存はありません。サーバーを構築する[opencloud](module-opencloud)とは別機能です。

[共通設定](Home)の共有flake import・HMユーザー設定が前提です。現在の作業ツリーを記載しています。

## Packageとバージョン

`pkgs.opencloud-desktop`を使用します。**利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）**。OCI imageは使いません。

利用側flakeのディレクトリで、`HOST`を実際の構成名へ置換して確認できます。

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.pkgs.opencloud-desktop.version'
```

## 設定項目

| 独自option | 型 | 既定値 | 必須条件 |
| --- | --- | --- | --- |
| `modules.opencloud-client.enable` | boolean | `false` | 使用時に`true` |

関連する標準option:

- NixOS `environment.etc."OpenCloud/OpenCloud.conf".text`: 初回wizard用`ServerUrl=https://cloud.attodao.cc`。
- HM `home.packages`、`systemd.user.services.opencloud`: `graphical-session.target`の後に起動し、`Restart=on-failure`。
- HM `xdg.configFile."autostart/OpenCloud.desktop"`・`"autostart/OpenCloud.desktop.backup"`: `Hidden=true`でupstream自動起動を抑止。backup側は`force=true`。
- HM `xdg.dataFile."applications/opencloudcmd.desktop"`: メニュー項目を非表示にするentry。

共有設定は通常優先度です。同じscalarの変更には`lib.mkForce`を使用します。

## 設定例

共有flakeをimport済みのホストで、初回接続先を変更する例:

```nix
{ lib, ... }:
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice.home.stateVersion = "25.11";
  modules.opencloud-client.enable = true;
  environment.etc."OpenCloud/OpenCloud.conf".text = lib.mkForce ''
    [Wizard]
    ServerUrl=https://cloud.example.org
  '';
}
```

認証・同期ディレクトリは各ユーザーがクライアントで設定します。グラフィカルセッション内で`systemctl --user status opencloud.service`を確認します。

## 設定の注意

- 固定された既定サーバーは`cloud.attodao.cc`です。wizardの既定値であり、既存ユーザー設定・認証情報を宣言的には管理しません。
- セッションが`graphical-session.target`を起動する必要があります。GUIのないサーバー向けdaemonではありません。
- upstream autostartとの二重起動を避ける構成です。backup entryは強制置換されるので、既存ファイルの必要な内容を移行前に確認してください。
- サーバー側enable、保存先、secretの供給はこのmoduleでは行いません。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/opencloud-client/default.nix): optionとHM接続。
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/opencloud-client/nixos.nix): システムwizard設定。
- [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/opencloud-client/home.nix): package、非表示entry、user service。
- [評価テスト](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/opencloud-client.nix): autostart抑止・service・wizard設定を検証。
