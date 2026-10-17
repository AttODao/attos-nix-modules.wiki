# openssh

OpenSSH serverを有効化する最小のpresetです。scope: NixOS。依存なし。SSH client設定は別の [ssh](module-ssh)です。

## 設定項目

| option | 型・既定値 | 内容 |
| --- | --- | --- |
| `modules.openssh.enable` | bool、false | `services.openssh.enable = true` |
| `modules.openssh.passwordAuthentication` | bool、false | `PasswordAuthentication`・`KbdInteractiveAuthentication`の既定値。falseではどちらもpassword loginを有効にできない（assertion） |
| `modules.openssh.settings` | attrset、`{}` | native sshd_config設定。上記2 key以外の未指定keyを変更しない |
| `modules.openssh.listenAddresses` | native形のlist | native既定（通常`[]`）。`{ addr = "192.0.2.10"; port = 2222; }`、port未指定はnull |
| `modules.openssh.startWhenNeeded` | bool | native既定（通常false、NixOS containerではtrue） |
| `modules.openssh.openFirewall` | bool | native既定（通常true） |
| `modules.openssh.waitForNetwork` | bool、false | listenerのwants/afterへnetwork-online.targetを追加 |
| `modules.openssh.listenServices` | `.service`名list、`[]` | listener（socket activation含む）のwants/afterへ追加するnetwork準備unit（例`wireguard-wg0.service`） |

認証policy、bind address、socket activation、SSH portのfirewallは上記公開入力で指定します。listenAddresses/startWhenNeeded/openFirewallは**明示した場合だけ**nativeへ設定し、未指定時は他のnative設定・container既定を保持します。settingsは指定keyだけ調整可能な既定値として転送します。
port・packageは標準 `services.openssh.{ports,package}`、鍵は `users.users.<name>.openssh.authorizedKeys` へ残します。

## 設定例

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

- enableだけでもpassword・keyboard-interactive認証は既定で無効です。password loginを使う場合は`passwordAuthentication = true`を明示します。`PasswordAuthentication = false`なら`KbdInteractiveAuthentication`もfalseが必須です（PAM経由のpassword login防止）。
- waitForNetwork・listenServicesは常駐時にservices.sshd、socket activation時にsockets.sshdへ適用します。
- [公開サービスAPI](module-public-services)の`ssh.user`はclient設定用で、serverのユーザー作成・権限付与は行いません。portは標準SSH client / OpenSSH optionへ指定します。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/openssh/default.nix)
