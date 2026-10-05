# openssh

OpenSSH serverを有効化する最小のpresetです。scope: NixOS。依存なし。SSH client設定は別の [ssh](module-ssh)です。

**公開状態:** 作業ツリーの新規module（本体未コミット）。[共通設定と対象範囲](Home)を参照してください。

## Packageとバージョン

| package | バージョン |
| --- | --- |
| OpenSSH | 利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない） |

```sh
nix eval --no-write-lock-file --raw '/path/to/dotfiles#nixosConfigurations.HOST.config.services.openssh.package.version'
```

## 設定項目

| option | 型・既定値 | 内容 |
| --- | --- | --- |
| `modules.openssh.enable` | bool、false | `services.openssh.enable = true` |

port、bind address、認証policy、firewallは標準 `services.openssh.{ports,listenAddresses,settings,openFirewall}`、鍵は `users.users.<name>.openssh.authorizedKeys` で指定します。module独自のそれらのoptionはありません。

## 設定例

[共通設定](Home)のimport後、NixOS側へ追加します。

```nix
{
  modules.openssh.enable = true;
  services.openssh = {
    ports = [ 2222 ];
    openFirewall = false; # LAN/VPN interfaceの許可を利用側で設定
    settings = {
      PasswordAuthentication = false;
      KbdInteractiveAuthentication = false;
      PermitRootLogin = "no";
    };
  };
  users.users.operator = {
    isNormalUser = true;
    openssh.authorizedKeys.keyFiles = [ ./operator.pub ]; # 公開鍵のみ
  };
}
```

## 設定の注意

- moduleが行うのはsshdの有効化だけです。標準NixOS optionの既定を含め、認証と公開範囲は必ず確認してください。
- authorized key・host key・secretの供給、ユーザー作成・権限は利用側に残ります。
- [公開サービスAPI](module-public-services)の `ssh.port` / `ssh.user` はendpoint metadataであり、server port・ユーザーを変更しません。
- port・認証を変更する前に別の管理接続を確保し、lockoutを防いでください。

## 実装

本体未公開のため、実装リンクは本体push後に有効になります。

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/openssh/default.nix)
