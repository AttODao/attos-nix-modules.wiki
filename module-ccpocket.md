# ccpocket

[CC Pocket](https://github.com/K9i-0/ccpocket)のBridge Serverを、Home Manager（HM）のuser serviceとして構成します。スマートフォン・desktopのCC PocketアプリからWebSocketで接続し、このOS上でClaude・Codexのsessionを操作します。scopeはHMで、依存moduleはありません。

公開登録は[公開サービス](module-public-services)の`modules.public-services."<FQDN>".ccpocket`、単独利用は`modules.ccpocket`です。どちらも同じ型付き入力を使います。

## Packageとバージョン

| Package | バージョン・供給元 |
| --- | --- |
| `attopkgs.ccpocket-bridge` | GitHub tag `bridge/v<version>`（versionは[package.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/cc/ccpocket-bridge/package.nix)を参照。週次の`update/packages`が最新の`bridge/v*`へ更新）のsourceとupstream root lockのnpm依存をhash固定し、sourceからbuild。起動時のnpx/npm fetchなし |
| Claude Code（Claude session用） | Claude Agent SDKに同梱のbinary（package内、interpreterのみpatch） |

## 設定項目

### 公開namespace

以下のprefixは`modules.public-services."<FQDN>".ccpocket`です。

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.ccpocket.allowClaudeOAuth` | boolean | `false` | Whether to enable Claude sessions using this OS's Claude Code login (BRIDGE_ALLOW_CLAUDE_OAUTH=1) instead of ANTHROPIC_API_KEY; upstream marks this as an explicit opt-in. |
| `modules.ccpocket.enable` | boolean | `false` | Whether to enable the shared CC Pocket Bridge user service. |
| `modules.ccpocket.environmentFile` | null or string | `null` | Runtime environment file with BRIDGE_API_KEY and Claude/Codex credentials; null uses each user’s ~/.ccpocket/bridge.env. |
| `modules.ccpocket.hostname` | string matching the pattern [a-zA-Z0-9]([a-zA-Z0-9.-]*[a-zA-Z0-9])? | `"localhost"` | Hostname advertised by the standalone service; does not register DNS or a proxy route. |
| `modules.ccpocket.port` | 16 bit unsigned integer; between 0 and 65535 (both inclusive) | `8765` | WebSocket port; the consumer opens its firewall. The bridge speaks plain ws:// without TLS, so the listen address and the registered hostname must only be reachable over the private DNS/VPN network. |
| `modules.public-services.<name>.ccpocket.allowClaudeOAuth` | boolean | `false` | Whether to enable Claude sessions using this OS's Claude Code login (BRIDGE_ALLOW_CLAUDE_OAUTH=1) instead of ANTHROPIC_API_KEY; upstream marks this as an explicit opt-in. |
| `modules.public-services.<name>.ccpocket.deploy` | boolean | `true` | Deploy on the owner host when enabled. False explicitly registers an externally managed endpoint without creating local dependencies or units. |
| `modules.public-services.<name>.ccpocket.enable` | boolean | `false` | Whether to enable the shared CC Pocket Bridge user service. |
| `modules.public-services.<name>.ccpocket.environmentFile` | null or string | `null` | Runtime environment file with BRIDGE_API_KEY and Claude/Codex credentials; null uses each user’s ~/.ccpocket/bridge.env. |
| `modules.public-services.<name>.ccpocket.host` | null or non-empty string | `null` | Owner's networking.hostName, required when enabled. Every fleet configuration imports the same registry; only this host deploys the service. |
| `modules.public-services.<name>.ccpocket.port` | 16 bit unsigned integer; between 0 and 65535 (both inclusive) | `8765` | WebSocket port; the consumer opens its firewall. The bridge speaks plain ws:// without TLS, so the listen address and the registered hostname must only be reachable over the private DNS/VPN network. |
| `modules.public-services.<name>.ccpocket.private` | boolean | `true` | Keep this hostname out of public CNAME records; the bridge is reached over the private network. |
| `modules.public-services.<name>.ccpocket.privateExtraNetworks` | list of non-empty string | `[ ]` | Additional source ranges admitted to this service's private HTTP gateway routes on top of modules.traefik.privateNetworks; requires private = true. Does not change TCP routes. |

<!-- attos-options:end -->

公開recordは、**同じhostnameに`ssh` recordが必須**です（assertion）。local DNSはそのhostnameに`ssh.address`を返し、所有OSのbridgeはその`ssh.address`でlistenします。起動時のURL・QRは`ws://<FQDN>:<port>`（`BRIDGE_PUBLIC_WS_URL`）になります。

### 単独利用

`modules.ccpocket`は上表から`host`・`deploy`・`private`を除き、`hostname`（既定`localhost`、表示用）を加えたものです。単独利用は**127.0.0.1**でlistenし、DNS・公開URLを作りません（SSH port forward等で使う）。同じOSで単独利用と公開local配置を同時に有効にすると拒否します。

固定portのため、標準`home-manager.users`全体のユーザー数は**1名以下**をassertionで要求します。pathは引用符付き文字列で指定します。store内・colon・改行・Nixパスリテラルは拒否されます。調整には`systemd.user.services.ccpocket-bridge`を使います。

### environmentFile

秘密を含むruntime fileで、利用側が対象user所有・0400/0600で配置します。

| 変数 | 意味 |
| --- | --- |
| `BRIDGE_API_KEY` | 必須。空なら起動を拒否します。アプリでの接続時に入力 |
| `ANTHROPIC_API_KEY` | Claude sessionをAPI keyで使う場合 |
| `OPENAI_API_KEY` | Codexを使う場合（`~/.codex/auth.json`でも可） |
| `BRIDGE_ALLOWED_DIRS` | project directory（既定`$HOME`） |

その他の`BRIDGE_*`は[upstream README](https://github.com/K9i-0/ccpocket/tree/main/packages/bridge#configuration)を参照してください。

## 設定例

```nix
{
  networking.hostName = "dev-host";
  modules.home-manager.users = [ "dev" ];
  modules.public-services."dev.example.org" = {
    ssh = {
      enable = true;
      host = "dev-host";
      address = "10.0.0.10";
    };
    ccpocket = {
      enable = true;
      host = "dev-host";
      allowClaudeOAuth = true;
      environmentFile = "/run/secrets/ccpocket/bridge.env"; # 利用側でSOPS等から復号
    };
  };
  # VPN側のinterfaceだけ開ける例
  networking.firewall.interfaces.wg0.allowedTCPPorts = [ 8765 ];
}
```

envfile:

```sh
BRIDGE_API_KEY=<ランダムな文字列>
```

アプリでは`ws://dev.example.org:8765`とAPI keyを入力して接続します（clientがlocal DNSで名前を解決できること）。

## 設定の注意

- envがないと`ConditionPathExists`により起動しません。unitは`default.target`で起動し`Restart=on-failure`、5秒後に再試行します（boot直後にlisten addressがまだ無い場合も再試行で起動）。ログアウト後の常駐に必要なlingerは利用側の責務です。
- Bridgeは接続者にshell相当の操作を許します。firewallは信頼できるinterfaceだけを開けてください。
- `BRIDGE_DEMO_MODE=1`により、起動時のdeep link・QRにAPI keyを含めません（journalへ秘密を出さないため）。QRにはtokenが無いので、アプリでAPI keyを入力します。
- mDNS広告は無効です（`BRIDGE_DISABLE_MDNS=1`）。
- `ccpocket-bridge setup`は使いません（`npx @latest`を起動する管理外unitを書くため）。
- PATHは各ユーザーのHM profileを先頭にし、auto-rename・commit message補助はprofileの`claude`/`codex`を使います。
- envを更新してもunitは自動で再起動しません。rotation後は対象userで`systemctl --user restart ccpocket-bridge`を実行します。
- 履歴・設定（`~/.ccpocket`）・認証は宣言的管理しません。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ccpocket/default.nix): 公開・単独共通option、ssh record・ユーザー数assertion。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ccpocket/home.nix): user unit、listen address・公開URL。
- [package](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/cc/ccpocket-bridge/package.nix): 固定sourceからのbuild。
