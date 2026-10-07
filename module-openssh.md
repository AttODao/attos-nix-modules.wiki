# openssh

OpenSSH serverを有効化する最小のpresetです。scope: NixOS。依存なし。SSH client設定は別の [ssh](module-ssh)です。

[共通設定と対象範囲](Home)を参照してください。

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
| `modules.openssh.settings` | attrset、`{}` | native sshd_config設定。未指定keyを変更しない |
| `modules.openssh.listenAddresses` | native形のlist | native既定（通常`[]`）。`{ addr = "192.0.2.10"; port = 2222; }`、port未指定はnull |
| `modules.openssh.startWhenNeeded` | bool | native既定（通常false、NixOS containerではtrue） |
| `modules.openssh.openFirewall` | bool | native既定（通常true） |
| `modules.openssh.waitForNetwork` | bool、false | listenerのwants/afterへnetwork-online.targetを追加 |

認証policy、bind address、socket activation、SSH portのfirewallは上記公開入力で指定します。listenAddresses/startWhenNeeded/openFirewallは**明示した場合だけ**nativeへ設定し、未指定時は他のnative設定・container既定を保持します。settingsは指定keyだけ調整可能な既定値として転送します。
port・packageは標準 `services.openssh.{ports,package}`、鍵は `users.users.<name>.openssh.authorizedKeys` へ残します。

## 設定例

[共通設定](Home)のimport後、NixOS側へ追加します。

```nix
{
  services.openssh.ports = [ 2222 ];
  modules.openssh = {
    enable = true;
    listenAddresses = [ { addr = "192.0.2.10"; } ];
    startWhenNeeded = false;
    waitForNetwork = true;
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

- enableだけでは従来どおりsshdを有効にするだけです。標準NixOS optionの既定を含め、認証と公開範囲は必ず確認してください。
- waitForNetworkは常駐時にservices.sshd、socket activation時にsockets.sshdへ適用します。network-online.targetの実際の待機条件・NIC/DHCP設定はconsumerのnetwork設定に従います。
- authorized key・host key・secretの供給、ユーザー作成・権限は利用側に残ります。
- [公開サービスAPI](module-public-services)の`ssh.user`はclient設定用で、serverのユーザー作成・権限付与は行いません。portは標準SSH client / OpenSSH optionへ指定します。
- port・認証を変更する前に別の管理接続を確保し、lockoutを防いでください。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/openssh/default.nix)
- [consumer入力テスト](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/common-consumer-options.nix): native既定の保持、認証/listen/firewall入力、常駐・socket両経路のnetwork待機、無効時を評価。
