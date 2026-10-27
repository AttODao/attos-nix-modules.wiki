# floorp

Floorpブラウザーへ検索・拡張機能の共通policyと、policyで設定できない既定値（autoconfig）を配布します。

**Scope:** Home Manager（HM）。独自moduleの自動依存なし。

## Packageとバージョン

- ブラウザーは`pkgs.floorp-bin`に`extraPrefs`（autoconfigの`defaultPref`）を足したもの。HMはpolicyを組み込んだ`programs.floorp.finalPackage`を導入します。HMの`programs.floorp`は`cfg`・`extraPolicies`・`pkcs11Modules`だけをoverrideするので、先に渡した`extraPrefs`は残ります。
- Ghostery、Bitwarden、youtube-addon、adblock-for-youtube、youtube-nonstop、Open-Deck、ttv-ab-twitch-ad-blockerはMozilla Add-onsの`downloads/latest/.../latest.xpi`から強制インストール。拡張のバージョン・hashは**未固定**です。

## 設定項目

| 独自option | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `modules.floorp.enable` | bool | `false`。有効時の追加必須値なし |
| `modules.floorp.defaultPreferences` | attrsOf (bool / int / str) | `{ "services.sync.engine.passwords" = false; "floorp.mousegesture.enabled" = true; }`。autoconfigの`defaultPref`で入れ、ユーザーが後から変更できる。利用側で定義すると既定の集合を置き換える |
| `modules.floorp.vaultwardenUrl` | null or 非空文字列 | `null`。指定時だけBitwardenの接続先を設定 |

標準HM optionは`home-manager.users.<user>.programs.floorp`以下の`enable`、`package`、`policies`、`profiles`などです。共有policyの内容:

- Firefox Accountsを許可。Floorp 12.xのpolicy engineは`Sync` policy（`Unknown policy`）と、許可された接頭辞（`browser.`・`gfx.`・`sidebar.`など）以外の`Preferences`（`identity.fxaccounts.*`・`services.sync.engine.*`・`floorp.*`）を拒否するので、policyには入れません。Floorpの既定値と違うパスワード同期オフ・マウスジェスチャーオンは`defaultPreferences`で入れます。
- 内蔵ログイン保存、Password Manager、住所・カードのautofillは無効化。
- 既定検索はDuckDuckGo。追加検索engineは許可。
- `Preferences`は`Status = "default"`で縦タブとsidebar revampを設定。
- `vaultwardenUrl`を指定するとBitwardenの接続先に設定。
- 上記7拡張を`installation_mode = "force_installed"`に設定。

## 設定例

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

- Bitwarden接続先と拡張の強制導入は全HMユーザーに適用されます。サーバー・アカウント・秘密は作成しません。
- `latest.xpi`の内容は更新され、オフライン時の導入や将来の拡張互換性は保証しません。
- 共有policyは通常優先度なので同じ値の変更は`lib.mkForce`等が必要です。policyを変更するNix優先度と、ブラウザー内の`Status = "default"`は別の概念です。
- プロファイル、履歴、ログイン情報を共有moduleが宣言的に初期化することはありません。内蔵保存を無効にしても既存データの削除を保証しません。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/floorp/default.nix): enable・`defaultPreferences`・`vaultwardenUrl`とHM接続。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/floorp/home.nix): package（`extraPrefs`）、全policy、拡張IDとURL。
