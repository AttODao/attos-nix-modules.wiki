# openssh

OpenSSH serverを有効化する最小のpresetです。scope: NixOS。依存なし。SSH client設定は別の [ssh](module-ssh)です。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.openssh.enable` | boolean | `false` | Whether to enable shared OpenSSH server support. |
| `modules.openssh.listenAddresses.*.addr` | null or string | `null` | Host, IPv4 or IPv6 address to listen to.  |
| `modules.openssh.listenAddresses.*.port` | null or 16 bit unsigned integer; between 0 and 65535 (both inclusive) | `null` | Port to listen to.  |
| `modules.openssh.openFirewall` | boolean | `services.openssh.openFirewall (normally true)` | Open the native OpenSSH ports in the firewall. |
| `modules.openssh.passwordAuthentication` | boolean | `false` | Allow SSH password and PAM keyboard-interactive login by default. When false, neither authentication setting may enable password login. |
| `modules.openssh.settings` | attribute set of anything | `{ }` | sshd_config settings in native services.openssh.settings shape; unspecified keys keep their native defaults. |
| `modules.openssh.startWhenNeeded` | boolean | `services.openssh.startWhenNeeded (normally false)` | Use socket activation instead of a persistent sshd. |
| `modules.openssh.waitForNetwork` | boolean | `false` | Order the sshd listener (the socket with startWhenNeeded) after network-online.target and pull that target in, for listenAddresses configured during boot. |

<!-- attos-options:end -->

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
- waitForNetworkは常駐時にservices.sshd、socket activation時にsockets.sshdへ適用します。
- [公開サービスAPI](module-public-services)の`ssh.user`はclient設定用で、serverのユーザー作成・権限付与は行いません。portは標準SSH client / OpenSSH optionへ指定します。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/openssh/default.nix)
