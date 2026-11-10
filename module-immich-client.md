# immich-client

Immich CLI（`immich upload --watch`）でローカルのディレクトリを監視し、写真・動画をImmichサーバーへuploadするuser serviceを全Home Manager（HM）ユーザーへ設定します。scopeはHMのみ。自動有効化する依存moduleはありません。サーバーを構築する[Immich](module-immich)とは別機能です。

## Packageとバージョン

| Package | バージョン・供給元 |
| --- | --- |
| `pkgs.immich-cli` | 利用ホストのnixpkgsに依存 |

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.immich-client.enable` | boolean | `false` | Whether to enable Immich CLI uploader that watches local directories. |
| `modules.immich-client.watchDirectories` | null or (non-empty (list of string)) | `[ config.xdg.userDirs.pictures ] of each user` | Directories uploaded recursively at start and watched for new media; null uses each user's XDG Pictures directory. Sign in once with `immich login <url> <api-key>`; credentials are never managed declaratively. |

<!-- attos-options:end -->

関連する標準HM option:

- `home.packages`: `immich` コマンド。
- `systemd.user.services.immich-upload`: `immich upload --recursive --watch --no-progress <watchDirectories>`。起動時に再帰uploadし、以後新しいファイルを監視します。`Restart=on-failure`（30秒）、`WantedBy=default.target`。
- `ConditionPathExists=%h/.config/immich/auth.yml`: `immich login` で認証情報ができるまでserviceは起動しません。

## 設定例

```nix
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice.home.stateVersion = "25.11";
  modules.immich-client = {
    enable = true;
    watchDirectories = [ "/mnt/photos" ];
  };
}
```

各ホストで一度だけ次を実行し、user serviceを起動します。

```sh
immich login https://immich.example.org <api-key>
systemctl --user start immich-upload.service
```

## 設定の注意

- API keyなどの認証情報は宣言的に管理しません（`~/.config/immich/auth.yml`に`immich login`が書く）。
- `watchDirectories`は全HMユーザーで共通です。ユーザーごとに変える場合は標準HMの`systemd.user.services.immich-upload`を上書きします。
- uploadは追加のみで、サーバー側の削除やアルバム整理は行いません。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/immich-client/default.nix): optionとHM接続。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/immich-client/home.nix): packageとuser service。
