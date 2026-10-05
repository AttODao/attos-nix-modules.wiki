# thunderbird

Thunderbird ESRを日本語language packと共有メールprofile付きで全Home Manager（HM）ユーザーへ導入します。scopeはNixOS + HM。NixOSのEvolution Data ServerとGNOME Keyringを自動有効化します。

[共通設定](Home)の共有flake import・HM設定が前提です。現在の作業ツリーに基づきます。**固定メールアカウントも全HMユーザーへ適用される**ため、移行時に必ず確認してください。

## Packageとバージョン

| Package・取得物 | バージョン・供給元 |
| --- | --- |
| `pkgs.thunderbird-esr` / 日本語language pack | 利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない） |
| Minimize on Startup拡張 | **1.1**、固定XPI URLとhash `sha256-Q6YeL6JSFQDy3Vt8WbIIoEI6paJ1uzgejVskwaujQb0=` |
| Evolution Data Server / GNOME Keyring | 利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない） |

OCI imageはありません。ホストの実ESR versionは利用側flakeで確認します（`HOST`は構成名）。

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.pkgs.thunderbird-esr.version'
```

## 設定項目

| 独自option | 型 | 既定値 | 必須条件 |
| --- | --- | --- | --- |
| `modules.thunderbird.enable` | boolean | `false` | 使用時に`true` |

関連する標準option・共有設定:

- NixOS `services.gnome.evolution-data-server.enable=true`、`services.gnome.gnome-keyring.enable=true`。
- HM `programs.thunderbird.enable=true`、`package=pkgs.thunderbird-esr`、`languagePacks=[ "ja" ]`。
- HM `programs.thunderbird.profiles.attodao`: default profile。`accountsOrder=[ "attodao" "gmail" ]`、固定拡張1件。
- profile settings: `extensions.autoDisableScopes=0`、`mail.shell.checkDefaultClient=false`、`mail.spellcheck.inline=true`、`mailnews.start_page.enabled=false`。
- HM `accounts.calendar.basePath=".local/share/calendars"`（ユーザーhome基準）。

HM `accounts.email.accounts`の固定定義:

| account | 共有設定 |
| --- | --- |
| `attodao` | primary。address/userName `attodao@attodao.cc`、realName `AttODao`。IMAP `mail.attodao.cc:993` TLS・plain認証、SMTP `mail.attodao.cc:587` STARTTLS・plain認証 |
| `gmail` | address `atsuatat@gmail.com`、realName `AttODao`、flavor `gmail.com` |

両accountで`thunderbird.enable=true`。password・OAuth tokenは定義しません。共有値は通常優先度なので、同じscalarの変更には`lib.mkForce`が必要です。

## 設定例

共有flakeをimportしたホストで、既存profileの設定を調整する例:

```nix
{ lib, ... }:
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  modules.thunderbird.enable = true;
  home-manager.users.alice = {
    home.stateVersion = "25.11";
    programs.thunderbird.profiles.attodao.settings.
      "mail.spellcheck.inline" = lib.mkForce false;
  };
}
```

固定accountを使わず、自分のaccount構成を用意する場合は標準HM optionを置き換えます。**account集合だけでなく共有profileのaccountsOrderも合わせて変更**します。

```nix
home-manager.users.alice = {
  accounts.email.accounts = lib.mkForce {
    personal = {
      primary = true;
      address = "alice@example.org";
      userName = "alice@example.org";
      realName = "Alice";
      imap = { host = "mail.example.org"; port = 993; tls.enable = true; };
      smtp = {
        host = "mail.example.org";
        port = 587;
        tls = { enable = true; useStartTls = true; };
      };
      thunderbird.enable = true;
    };
  };
  programs.thunderbird.profiles.attodao.accountsOrder =
    lib.mkForce [ "personal" ];
};
```

後者は`{ lib, ... }:`を受け取るホストmoduleへ追加します。認証は起動後に安全に設定し、秘密をNix式/storeへ取り込まないでください。

## 設定の注意

- moduleは汎用の空メールclientではなく、AttODaoの2 accountを含む共有設定です。複数ユーザーへの配布・既存profileとの衝突に注意してください。
- EDS / Keyring enableだけでログイン時のkeyring unlockや全desktop統合を保証しません。PAM・セッション・credentialの運用は利用側で確認します。
- 拡張はMinimize on Startupですが、自動起動service自体は作りません。desktop起動を希望する場合は利用側で設定します。
- profile・メール・既存password DBを事前にバックアップします。認証・メール履歴をこのmoduleで宣言的に上書きする設計ではありません。
- 依存するGNOME serviceへの通常の`false`は競合します。共有scalarを変更する場合は動作条件を確認して標準optionへ上書きします。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/thunderbird/default.nix): optionとHM接続。
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/thunderbird/nixos.nix): EDS / Keyring。
- [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/thunderbird/home.nix): ESR、XPI、profile、メールaccount。
- [評価テスト](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/thunderbird.nix): package・profile・account・service・activationを検証。実際のメール認証・送受信は移行後に確認します。
