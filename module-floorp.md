# floorp

Floorpブラウザーへ検索・Sync・拡張機能の共通policyを配布します。現在の作業ツリーを記述しています（moduleはgit HEADにも存在）。

**Scope:** Home Manager（HM）。独自moduleの自動依存なし。共有flakeとHMの準備は[共通設定](Home)を参照してください。

## Packageとバージョン

- ブラウザーは`pkgs.floorp-bin`。利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）。HMはpolicyを組み込んだ`programs.floorp.finalPackage`を導入します。
- Ghostery、Bitwarden、youtube-addon、adblock-for-youtube、youtube-nonstop、Open-Deck、ttv-ab-twitch-ad-blockerはMozilla Add-onsの`downloads/latest/.../latest.xpi`から強制インストール。拡張のバージョン・hashは**未固定**です。

利用ホストのflakeで`HOST`・`USER`を置換します。

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.config.home-manager.users.USER.programs.floorp.package.version'
```

## 設定項目

| 独自option | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `modules.floorp.enable` | bool | `false`。有効時の追加必須値なし |

標準HM optionは`home-manager.users.<user>.programs.floorp`以下の`enable`、`package`、`policies`、`profiles`などです。共有policyの内容:

- Firefox Accountsを許可。SyncはAddons・Bookmarks・History・OpenTabs・Settingsを有効化し、Passwords・Addresses・PaymentMethodsを無効化。Sync policyは`Locked = false`。
- 内蔵ログイン保存、Password Manager、住所・カードのautofillは無効化。
- 既定検索はDuckDuckGo。追加検索engineは許可。
- `Preferences`は`Status = "default"`でSync engine、縦タブ、sidebar revamp、マウスジェスチャーを設定。
- Bitwardenの接続先を`https://vaultwarden.attodao.cc`に設定。
- 上記7拡張を`installation_mode = "force_installed"`に設定。

## 設定例

共有moduleを[共通設定](Home)の手順でimportしたNixOS設定です。Bitwarden接続先の個別変更例も含みます。

```nix
{ lib, ... }:
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  modules.floorp.enable = true;
  home-manager.users.alice = {
    home.stateVersion = "25.11"; # 既存値を保持
    programs.floorp.policies."3rdparty".Extensions.
      "{446900e4-71c2-419f-a6a7-df9c091e268b}".environment.base =
        lib.mkForce "https://vault.example.org";
  };
}
```

Vaultwardenサーバーの構築は別機能です。必要なら[公開サービス](module-public-services)を参照してください。

## 設定の注意

- 固定Bitwarden接続先と拡張の強制導入は全HMユーザーに適用されます。自分の環境に合うか確認してください。サーバー・アカウント・秘密は作成しません。
- `latest.xpi`の内容は更新され、オフライン時の導入や将来の拡張互換性は保証しません。
- 共有policyは通常優先度なので同じ値の変更は`lib.mkForce`等が必要です。policyを変更するNix優先度と、ブラウザー内の`Status = "default"`は別の概念です。
- プロファイル、履歴、ログイン情報を共有moduleが宣言的に初期化することはありません。内蔵保存を無効にしても既存データの削除を保証しません。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/floorp/default.nix): enableとHM接続。
- [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/floorp/home.nix): package、全policy、拡張IDとURL。
- [tests/floorp.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/floorp.nix): package、Sync、拡張、activationを評価。ブラウザー実起動のテストではありません。
