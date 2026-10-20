# ccpocket

[CC Pocket](https://github.com/K9i-0/ccpocket)のBridge Serverを、Home Manager（HM）のuser serviceとして構成します。スマートフォン・desktopのCC PocketアプリからWebSocketで接続し、このOS上でClaude・Codexのsessionを操作します。scopeはHMで、依存moduleはありません。

## Packageとバージョン

| Package | バージョン・供給元 |
| --- | --- |
| `attopkgs.ccpocket-bridge` | **1.90.0**。GitHub tag `bridge/v1.90.0`（`f20a339dd100c5e0f60060340b171eb5315fd9f4`）のarchiveとupstream root lockのnpm依存をhash固定し、sourceからbuild。起動時のnpx/npm fetchなし |
| Claude Code（Claude session用） | Claude Agent SDKに同梱のbinary（package内、interpreterのみpatch） |

## 設定項目

| option | 型 | 既定値 | 必須条件・意味 |
| --- | --- | --- | --- |
| `modules.ccpocket.enable` | boolean | `false` | 全HMユーザーへuser serviceを導入 |
| `modules.ccpocket.port` | port | `8765` | 全addressでlistenするWebSocket port。firewallは利用側で開ける |
| `modules.ccpocket.allowClaudeOAuth` | boolean | `false` | `BRIDGE_ALLOW_CLAUDE_OAUTH=1`。API keyの代わりにこのOSのClaude Codeログイン（`~/.claude`）でClaude sessionを動かす。upstreamは利用規約上の不確実性を明記した明示opt-inとしている |
| `modules.ccpocket.environmentFile` | null または絶対runtime path文字列 | `null` | nullは各ユーザーの`~/.ccpocket/bridge.env` |

固定portのため、標準`home-manager.users`全体のユーザー数は**1名以下**をassertionで要求します。pathは引用符付き文字列で指定します。store内・colon・改行・Nixパスリテラルは拒否されます。調整には`systemd.user.services.ccpocket-bridge`を使います。

### environmentFile

秘密を含むruntime fileで、利用側が0600・対象user所有で配置します。

| 変数 | 意味 |
| --- | --- |
| `BRIDGE_API_KEY` | 必須。空なら起動を拒否します。アプリでの接続時に入力 |
| `ANTHROPIC_API_KEY` | Claude sessionをAPI keyで使う場合 |
| `OPENAI_API_KEY` | Codexを使う場合（`~/.codex/auth.json`でも可） |
| `BRIDGE_PUBLIC_WS_URL` | 起動時に表示する接続URL（reverse proxy等） |
| `BRIDGE_ALLOWED_DIRS` | project directory（既定`$HOME`） |

その他の`BRIDGE_*`は[upstream README](https://github.com/K9i-0/ccpocket/tree/main/packages/bridge#configuration)を参照してください。

## 設定例

```nix
{
  modules.home-manager.users = [ "dev" ];
  modules.ccpocket = {
    enable = true;
    allowClaudeOAuth = true;
    environmentFile = "/run/secrets/ccpocket/bridge.env"; # 利用側でSOPS等から復号
  };
  # VPN側のinterfaceだけ開ける例
  networking.firewall.interfaces.wg0.allowedTCPPorts = [ 8765 ];
}
```

envfile（対象user所有、0400/0600）:

```sh
BRIDGE_API_KEY=<ランダムな文字列>
```

アプリでは`ws://<OSのaddress>:8765`とAPI keyを入力して接続します。

## 設定の注意

- envがないと`ConditionPathExists`により起動しません。unitは`default.target`で起動し`Restart=on-failure`、5秒後に再試行します。ログアウト後の常駐に必要なlingerは利用側の責務です。
- Bridgeは全addressでlistenし、接続者にshell相当の操作を許します。firewallは信頼できるinterfaceだけを開けてください。
- `BRIDGE_DEMO_MODE=1`により、起動時のdeep link・QRにAPI keyを含めません（journalへ秘密を出さないため）。QRにはtokenが無いので、アプリでAPI keyを入力します。
- mDNS広告は無効です（`BRIDGE_DISABLE_MDNS=1`）。
- `ccpocket-bridge setup`は使いません（`npx @latest`を起動する管理外unitを書くため）。
- PATHは各ユーザーのHM profileを先頭にし、auto-rename・commit message補助はprofileの`claude`/`codex`を使います。
- envを更新してもunitは自動で再起動しません。rotation後は対象userで`systemctl --user restart ccpocket-bridge`を実行します。
- 履歴・設定（`~/.ccpocket`）・認証は宣言的管理しません。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ccpocket/default.nix): option、ユーザー数assertion。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ccpocket/home.nix): user unit。
- [package](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/cc/ccpocket-bridge/package.nix): 固定sourceからのbuild。
