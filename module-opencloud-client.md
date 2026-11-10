# opencloud-client

OpenCloudデスクトップ同期クライアントを全Home Manager（HM）ユーザーへ導入し、systemd user serviceで起動します。scopeはNixOS + HM。別moduleの自動依存はありません。サーバーを構築する[opencloud](module-opencloud)とは別機能です。

## Packageとバージョン

`pkgs.opencloud-desktop`を使用します。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.opencloud-client.enable` | boolean | `false` | Whether to enable shared OpenCloud desktop client. |
| `modules.opencloud-client.serverUrl` | null or non-empty string | `null` | Server URL preset in the client's account wizard; required when enabled. |

<!-- attos-options:end -->

関連する標準option:

- NixOS `environment.etc."OpenCloud/OpenCloud.conf".text`: 初回wizard用`ServerUrl=<serverUrl>`（OpenCloudはユーザー設定ができる前にこのsystem fileを読む）。
- HM `home.packages`、`systemd.user.services.opencloud`: `graphical-session.target`の後に起動し、`Restart=on-failure`。
- HM `xdg.configFile."autostart/OpenCloud.desktop"`・`"autostart/OpenCloud.desktop.backup"`: `Hidden=true`でupstream自動起動を抑止。backup側は`force=true`。
- HM `xdg.dataFile."applications/opencloudcmd.desktop"`: メニュー項目を非表示にするentry。

## 設定例


```nix
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice.home.stateVersion = "25.11";
  modules.opencloud-client = {
    enable = true;
    serverUrl = "https://cloud.example.org";
  };
}
```

認証・同期ディレクトリは各ユーザーがクライアントで設定します。

## 設定の注意

- `serverUrl`はwizardの既定値であり、既存ユーザー設定・認証情報を宣言的には管理しません。
- セッションが`graphical-session.target`を起動する必要があります。GUIのないサーバー向けdaemonではありません。
- upstream autostartとの二重起動を避ける構成です。backup entryは強制置換されます。
- サーバー側enable、保存先、secretの供給はこのmoduleでは行いません。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/opencloud-client/default.nix): optionとHM接続。
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/opencloud-client/nixos.nix): システムwizard設定。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/opencloud-client/home.nix): package、非表示entry、user service。
