# ssh

単独localhostサーバーは `modules.ssh.server.enable = true`で[OpenSSH](module-openssh)をloopbackだけへ配備し、firewallを開けません。既存 `modules.ssh.enable`は以下のclient機能のままです。endpoint登録・ユーザー作成はしません。サーバーの追加入力は既存 `modules.openssh`で指定します。

OpenSSH **client**の共通接続先・多重化・keepaliveを全Home Manager（HM）ユーザーへ適用します。scopeはNixOS + HMですが、client enableはsshdやfirewallを有効化しません。server presetは[openssh](module-openssh)、endpoint登録は[公開サービス](module-public-services)の別APIです。

[共通設定](Home)の共有flake import・HM設定が前提です。client経路に依存moduleはありません。

## Packageとバージョン

HM標準`programs.ssh`でOpenSSH clientを使用します。**利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）**。custom package・OCI imageはありません。

利用側flakeで確認します（`HOST`は構成名）。

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.pkgs.openssh.version'
```

## 設定項目

### client API

| 独自option | 型 | 既定値 | 必須条件・意味 |
| --- | --- | --- | --- |
| `modules.ssh.enable` | boolean | `false` | 共通client設定を有効化 |

追加Host・`HostName`・`User`・`Port`・`IdentityFile`等は各ユーザーの標準`programs.ssh.settings`へ指定します。独自freeform Host aliasはありません。共通directiveは`mkDefault`なので通常代入で上書きできます。

| Host | HostName | User | IdentityFile・補足 |
| --- | --- | --- | --- |
| `attofort` | `attofort.attodao.cc` | `attodao` | `~/.ssh/id_ed25519` |
| `attobox` | `attobox.attodao.cc` | `attodao` | 同上 |
| `devcon` | `dev.attodao.cc` | `dev` | 同上 |
| `desktop` | `desk.attodao.cc` | `attodao` | 同上 |
| `git` / `git.attodao.cc` | `git.attodao.cc` | `git` | 同上、`IdentitiesOnly=true` |
| `github` / `github.com` | `github.com` | `git` | 同上、`IdentitiesOnly=true` |

共通`"*"`の既定directive:

| directive | 値 |
| --- | --- |
| `ForwardAgent` / `Compression` / `HashKnownHosts` | `false` |
| `AddKeysToAgent` | `"no"` |
| `StrictHostKeyChecking` | `"accept-new"` |
| `Port` | `22` |
| `UserKnownHostsFile` | `"~/.ssh/known_hosts"` |
| `ControlMaster` / `ControlPersist` / `ControlPath` | `"auto"` / `"10m"` / `"~/.ssh/cm-%C"` |
| `ServerAliveInterval` / `ServerAliveCountMax` | `30` / `3` |

HM標準`programs.ssh.enable=true`・`enableDefaultConfig=false`を設定します。NixOS標準`programs.ssh.systemd-ssh-proxy.enable`は`mkDefault false`です。生成configは`home.activation.installSshConfig`で配置し、通常の`home.file.".ssh/config"`のsymlink導入は無効にします。

### 公開SSH endpoint登録（clientとは独立）

prefixは`modules.public-services."<FQDN>".ssh`です。

| option | 型 | 既定値 | 必須条件・意味 |
| --- | --- | --- | --- |
| `enable` | boolean | `false` | endpoint登録時`true` |
| `host` | null / 非空文字列 | `null` | 有効時必須の所有OS名 |
| `deploy` | boolean | `true` | hostがlocal OS名と一致すれば`modules.openssh.enable=true` |
| `private` | boolean | `true` | public CNAMEから除外 |
| `address` | null または空でない文字列 | `null` | **enable時必須（remoteでも必要）**。local DNS用address |
| `user` | null または空でない文字列 | `null` | client有効時のFQDN Host blockに反映。ユーザー作成・認可はしない |

client有効時は登録FQDNのHostName・User・IdentityFile既定値を生成し、OpenSSHのfirst-matchを考慮してlegacy aliasより前へDAG配置します。標準HMでユーザー別に上書きできます。SSHには`backendUrl` optionがなく、HTTP routeは作りません。実際のserver port・鍵・アクセス許可は標準`services.openssh`と利用側firewallで管理します。

## 設定例

共有flakeをimportしたclientホスト:

```nix
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice.home.stateVersion = "25.11";
  modules.ssh.enable = true;
  home-manager.users.alice.programs.ssh.settings = {
    extra = {
      HostName = "extra.example.org";
      User = "operator";
      Port = 2222;
      IdentityFile = "~/.ssh/extra_key";
    };
    attofort.User = "operator";
    git.IdentityFile = "~/.ssh/git_key";
    "*".ServerAliveInterval = 60;
  };
}
```

鍵は各ユーザーが安全に配置します。remote endpointだけを登録するgatewayの例（HM不要）:

```nix
modules.public-services."dev.example.org".ssh = {
  enable = true;
  host = "development";
  deploy = false;
  address = "10.88.0.10";
  user = "dev";
  # private=true が既定
};
```

DNSの実運用には[dns](module-dns)等を別途設定します。local serverを立てる場合は`host`をlocalの`networking.hostName`へ一致させ、利用側でserverの認証・`services.openssh.ports`等を設定してください。

## 設定の注意

- activationは`~/.ssh`を0700で作成し、configを**ユーザー所有の実ファイル0600**で置き換えます。store symlinkのowner check問題を避けますが、手編集は次回activationで失われます。追加設定は標準HM `programs.ssh.settings`へ書きます。
- private key・known_hostsは配布・生成・上書きしません。新しいhost keyは自動登録し、変更されたkeyは拒否します。初回keyの正当性確認は別途行ってください。
- 共通Hostとregistry由来のFQDNは全HMユーザーへ配布します。ユーザー別の追加Host・鍵配置・接続権限は標準HMと利用側で管理します。
- 多重化した接続は最大10分残ります。接続先や権限の変更時は古いcontrol connectionも確認してください。
- endpointの`private`は掲載方針であり、SSH serverそのもののACLではありません。VPN・firewall・sshdの認証設定でアクセスを制限してください。
- 利用する共有input revisionが、このページで説明するAPIを含むことを確認してください。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ssh/default.nix): enable-only APIとHM接続。
- [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ssh/home.nix): 共通Host・registry FQDNのDAG順序、mkDefault、実ファイルactivation。
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ssh/nixos.nix): systemd SSH proxyの既定無効化。
- [公開namespace](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/public-services/default.nix): endpoint schemaとOpenSSH依存（これも新規source）。
- [評価テスト](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/ssh.nix): server非有効化、設定上書き、実ファイル配置、複数HMユーザーを検証（新規source）。
