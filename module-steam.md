# steam

SteamのNixOS有効化とHMのsteam/steamlink MIMEを接続します。Scope: NixOS + HM。依存: PCManFM。

## Packageと設定項目
package/versionはホストのpkgsに従います。独自optionは `modules.steam.enable`（bool、既定false）のみ。
通常の調整は標準 `programs.steam.*` と `home-manager.users.<user>.xdg.mimeApps` を使います。

## 設定例
```nix
{
  modules.steam.enable = true;
  # このホストで必要な場合のみ
  programs.steam.remotePlay.openFirewall = true;
}
```

## 注意
unfree許可はconsumerに残します。remotePlay・dedicatedServer・localNetworkGameTransfersのfirewallは自動で開きません。
attodeskの許可をremote desktopやattolapへ無条件にコピーしません。ユーザーのSteamデータ・認証・Workshop assetsは管理しません。

## 実装
[modules/steam](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/steam)。
このページは未公開の追加作業ツリーを記述します。評価成功と実機適用は別です。
