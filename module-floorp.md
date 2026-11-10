# floorp

Floorpブラウザーへ検索・拡張機能の共通policyと、policyで設定できない既定値（autoconfig）を配布します。

**Scope:** Home Manager（HM）。独自moduleの自動依存なし。

## Packageとバージョン

- ブラウザーは`pkgs.floorp-bin`に`extraPrefs`（autoconfigの`defaultPref`）を足したもの。HMはpolicyを組み込んだ`programs.floorp.finalPackage`を導入します。HMの`programs.floorp`は`cfg`・`extraPolicies`・`pkcs11Modules`だけをoverrideするので、先に渡した`extraPrefs`は残ります。
- Ghostery、Bitwarden、youtube-addon、adblock-for-youtube、youtube-nonstop、Open-Deck、ttv-ab-twitch-ad-blocker（既定の`extensions`）はMozilla Add-onsの`downloads/latest/.../latest.xpi`からpolicyで導入。拡張のバージョン・hashは**未固定**です。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.floorp.defaultPreferences` | attribute set of (boolean or signed integer or string) | `{ "floorp.mousegesture.enabled" = true; "services.sync.engine.passwords" = false; }` | Preferences the enterprise policy cannot set, applied as defaultPref through autoconfig; users may change them. A consumer definition replaces the whole default set. |
| `modules.floorp.enable` | boolean | `false` | Whether to enable shared Floorp configuration. |
| `modules.floorp.extensions` | attribute set of non-empty string | `{ "firefox@ghostery.com" = "https://addons.mozilla.org/firefox/downloads/latest/ghostery/latest.xpi"; "jid1-q4sG8pYhq8KGHs@jetpack" = "https://addons.mozilla.org/firefox/downloads/latest/adblock-for-youtube/latest.xpi"; "opd_release@kwdev" = "https://addons.mozilla.org/firefox/downloads/latest/open-deck/latest.xpi"; "{0d7cafdd-501c-49ca-8ebb-e3341caaa55e}" = "https://addons.mozilla.org/firefox/downloads/latest/youtube-nonstop/latest.xpi"; "{3c6bf0cc-3ae2-42fb-9993-0d33104fdcaf}" = "https://addons.mozilla.org/firefox/downloads/latest/youtube-addon/latest.xpi"; "{446900e4-71c2-419f-a6a7-df9c091e268b}" = "https://addons.mozilla.org/firefox/downloads/latest/bitwarden-password-manager/latest.xpi"; "{71e91189-9cd2-4e46-895d-bcc38f0053c4}" = "https://addons.mozilla.org/firefox/downloads/latest/ttv-ab-twitch-ad-blocker/latest.xpi"; }` | Extension ID to install URL, installed by policy as normal_installed (users may disable them). A consumer definition replaces the whole default set. |
| `modules.floorp.vaultwardenUrl` | null or non-empty string | `null` | Self-hosted server preset for the Bitwarden extension; null leaves the extension's environment untouched. |

<!-- attos-options:end -->

標準HM optionは`home-manager.users.<user>.programs.floorp`以下の`enable`、`package`、`policies`、`profiles`などです。共有policyの内容:

- Firefox Accountsは制限しない（`DisableFirefoxAccounts`等のpolicyを置かない）。Floorp 12.xのpolicy engineは`Sync` policy（`Unknown policy`）と、許可された接頭辞（`browser.`・`gfx.`・`sidebar.`など）以外の`Preferences`（`identity.fxaccounts.*`・`services.sync.engine.*`・`floorp.*`）を拒否するので、policyには入れません。Floorpの既定値と違うパスワード同期オフ・マウスジェスチャーオンは`defaultPreferences`で入れます。
- 内蔵ログイン保存、Password Manager、住所・カードのautofillは無効化。
- 既定検索はDuckDuckGo。追加検索engineは制限しない。
- `Preferences`は`Status = "default"`で縦タブとsidebar revampを設定。
- `vaultwardenUrl`を指定するとBitwardenの接続先に設定。
- `extensions`の各拡張を`installation_mode = "normal_installed"`に設定（ユーザーは無効化できる）。

## 設定例

```nix
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  modules.floorp.enable = true;
  home-manager.users.alice = {
    home.stateVersion = "25.11"; # 既存値を保持
    programs.floorp.policies."3rdparty".Extensions.
      "{446900e4-71c2-419f-a6a7-df9c091e268b}".environment.base =
        "https://vault.example.org";
  };
}
```

Vaultwardenサーバーの構築は別機能です。必要なら[公開サービス](module-public-services)を参照してください。

## 設定の注意

- Bitwarden接続先と拡張の導入は全HMユーザーに適用されます。サーバー・アカウント・秘密は作成しません。
- `latest.xpi`の内容は更新され、オフライン時の導入や将来の拡張互換性は保証しません。
- 共有policyは各leafが`lib.mkDefault`なので、`home-manager.users.<name>.programs.floorp.policies`から`mkForce`なしに一部だけ上書きできます。policyを変更するNix優先度と、ブラウザー内の`Status = "default"`は別の概念です。
- プロファイル、履歴、ログイン情報を共有moduleが宣言的に初期化することはありません。内蔵保存を無効にしても既存データの削除を保証しません。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/floorp/default.nix): enable・`defaultPreferences`・`vaultwardenUrl`・`extensions`とHM接続。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/floorp/home.nix): package（`extraPrefs`）と全policy。
