# amazon-music

Amazon MusicのWindows版デスクトップアプリを、Wineで動かすlauncherとしてHome Manager（HM）の全ユーザーへ導入します。scopeはHMだけで、独自の依存moduleはありません。アプリ本体はNix storeに置かず、初回起動時にユーザーごとのWine prefixへインストールします。

## Packageとバージョン

| Package | バージョン・供給元 |
| --- | --- |
| `attopkgs.amazon-music` | versionは[package.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/am/amazon-music/package.nix)を参照。配布を終えたWindows版standalone installerの最終版を固定URL・SHA-256で取得 |

Wineはnixpkgsの`wineWow64Packages.stagingFull`を使います。対応platformは`x86_64-linux`のみです。licenseはunfreeです。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.amazon-music.enable` | boolean | `false` | Whether to enable shared Amazon Music (Windows app in Wine) configuration. |

<!-- attos-options:end -->

関連する標準optionはHMの`home.packages`です。専用の更新・自動起動optionはありません。

## 設定例

```nix
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice.home.stateVersion = "25.11";
  modules.amazon-music.enable = true;
}
```

アプリケーションメニュー（desktop entry ID `amazon-music`）または`amazon-music`で起動します。Noctaliaのdockへ固定するときは`modules.noctalia.dock.pinned`に`"amazon-music"`を足します。

## 設定の注意

- 初回起動で`$XDG_DATA_HOME/amazon-music/prefix`（既定`~/.local/share/amazon-music/prefix`）を作り、installerを無人実行します。ネットワークが必要で、windowが出るまで1〜2分かかります。
- prefix（アプリ本体・ログイン状態・ダウンロードした曲）はユーザーのstateで、Nixは管理しません。消すと次の起動で再インストールし、ログインし直しになります。
- 起動直後に「楽曲をロード中」のまま数分止まることがあります。Amazon側の旧APIが500を返し、アプリの初回同期が再試行を終えるまで待つためです。初回同期が終われば次からは短くなります。
- CEFのGPU processがWineで初期化に失敗してwindowが出ないため、`--disable-gpu --disable-gpu-compositing`で起動します。
- WineのWayland driverはWine自身がtitle barを描くので、X11 driver（Xwayland）で起動します。
- fcitx5（SKK等）で入力できるよう、registryの`HKCU\Software\Wine\X11 Driver`の`InputStyle`を`root`にします。`XMODIFIERS`はsessionの値を引き継ぎます。
- Wayland compositorでは小さなwindowとして出るWineの代替trayを、`HKCU\Software\Wine\Explorer`の`ShowSystray = 0`で消します。trayが無いので、閉じるとtrayへ隠れる設定にすると見えなくなります。
- registryはpackageが変わったときだけ適用し、そのときprefixのWine processを止めます。
- winemenubuilderを無効にし、Windows側のメニュー項目やファイル関連付けのdesktop fileを作りません。
- Windows版の配布が終わっているため、アプリの自動更新は来ません。`update/packages`の対象にも入れていません。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/amazon-music/default.nix): enable、HM接続。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/amazon-music/home.nix): package導入。
- [package](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/am/amazon-music/package.nix): installerの固定、launcher、registry、installerから抽出したicon、desktop entry（`StartupWMClass=amazon music.exe`）。
