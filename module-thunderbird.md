# thunderbird

Thunderbird ESRを日本語language packと共有profile付きで全Home Manager（HM）ユーザーへ導入し、利用側が宣言したメールaccountを結び付けます。scopeはNixOS + HM。NixOSのEvolution Data ServerとGNOME Keyringを自動有効化します。

## Packageとバージョン

| Package・取得物 | バージョン・供給元 |
| --- | --- |
| `pkgs.thunderbird-esr` / 日本語language pack | 利用ホストのnixpkgsに依存 |
| Minimize on Startup拡張 | 固定XPI URLとhash（`modules/thunderbird/home.nix`を参照） |
| Evolution Data Server / GNOME Keyring | 利用ホストのnixpkgsに依存 |

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.thunderbird.accounts` | attribute set of raw value | `{ }` | Email accounts in Home Manager accounts.email.accounts shape, applied to every Home Manager user with thunderbird.enable defaulting to true. Exactly one account must set primary when any is declared; credentials stay in each user's Thunderbird profile. |
| `modules.thunderbird.enable` | boolean | `false` | Whether to enable shared Thunderbird configuration. |
| `modules.thunderbird.profile` | string matching the pattern [A-Za-z0-9._-]+ | `"default"` | Name of the default Thunderbird profile created for every Home Manager user. |

<!-- attos-options:end -->

関連する標準option・共有設定:

- NixOS `services.gnome.evolution-data-server.enable=true`、`services.gnome.gnome-keyring.enable=true`。
- HM `programs.thunderbird.enable=true`、`package=pkgs.thunderbird-esr`（`mkDefault`）、`languagePacks=[ "ja" ]`。
- HM `programs.thunderbird.profiles.<profile>`: default profile、固定拡張1件。
- profile settings（各`mkDefault`）: `extensions.autoDisableScopes=0`（同梱拡張を手作業なしで有効化）、`mail.shell.checkDefaultClient=false`、`mailnews.start_page.enabled=false`。
- `accounts`の各accountはHM `accounts.email.accounts`へそのまま渡し、`thunderbird.enable`を既定trueにする。password・OAuth tokenは定義せず、各ユーザーのThunderbird profileに残ります。

## 設定例

```nix
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  modules.thunderbird = {
    enable = true;
    profile = "alice";
    accounts.work = {
      primary = true;
      address = "alice@example.org";
      realName = "Alice";
      userName = "alice@example.org";
      imap = { host = "mail.example.org"; port = 993; tls.enable = true; };
      smtp = {
        host = "mail.example.org";
        port = 587;
        tls = { enable = true; useStartTls = true; };
      };
    };
  };
  home-manager.users.alice = {
    home.stateVersion = "25.11";
    programs.thunderbird.profiles.alice.settings."mail.spellcheck.inline" = false;
  };
}
```

## 設定の注意

- `accounts`は全HMユーザーへ同じものが入ります。ユーザーごとに変える場合は標準HMの`accounts.email.accounts`をユーザー側で書きます。
- 既存profileを使い続ける場合は`profile`をその名前にします。
- EDS / Keyring enableだけでログイン時のkeyring unlockや全desktop統合を保証しません。GNOME Keyringはこのmoduleを通じて有効になるため、他のアプリ（Secret Service利用）もこれに依存し得ます。
- 拡張はMinimize on Startupですが、自動起動service自体は作りません。desktop起動を希望する場合は利用側で設定します。
- 認証・メール履歴をこのmoduleで宣言的に上書きする設計ではありません。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/thunderbird/default.nix): optionとHM接続。
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/thunderbird/nixos.nix): EDS / Keyring。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/thunderbird/home.nix): ESR、XPI、profile、メールaccount。
