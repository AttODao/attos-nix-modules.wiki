# paseo

単独利用は既存 `modules.paseo.enable = true`。`hostname`はlocalhostが既定で、公開recordやDNS/gateway登録は不要です。

Paseoのuser daemonをHome Manager（HM）で構成し、Piをagent providerとして有効化します。scopeはHM。依存する[pi](module-pi)を自動有効化します。公開登録は[公開サービス](module-public-services)のnamespaceへ置き、既存`modules.paseo` APIとの互換bridgeを保持しています。

## Packageとバージョン

| Package | バージョン・供給元 |
| --- | --- |
| `attopkgs.paseo` | 固定したGitHub revisionのarchiveとnpm依存をhash固定し、web UIなしのCLI/daemonをsourceからbuild。versionは`packages/by-name/pa/paseo/package.nix`を参照 |
| Pi / context-mode | [pi](module-pi)経由。versionはpi moduleのpageを参照 |

## 設定項目

### 公開namespace

以下のprefixは`modules.public-services."<FQDN>".paseo`です。

| option | 型 | 既定値 | 必須条件・意味 |
| --- | --- | --- | --- |
| `enable` | boolean | `false` | 登録時`true` |
| `host` | null または非空文字列 | `null` | 有効時必須。実体が動くOSの`networking.hostName` |
| `deploy` | boolean | `true` | `false`は管理外endpoint登録のみ。local daemon・Pi依存を作らない |
| `private` | boolean | `false` | trueならこのrecordを公開CNAMEの根拠にしない（hostname内の全有効サービスがprivateならCNAMEから除外） |
| `environmentFile` | null または絶対runtime path文字列 | `null` | localでは既存envが必要。nullは各ユーザーの`~/paseo/daemon.env` |

hostnameは小文字の有効なFQDNをnamespace keyに指定します。local deploymentは1件までで、**標準`home-manager.users`全体のユーザー数が正確に1名**であることを要求します。Paseoには`backendUrl` optionがなく、HTTP Traefik routeは自動生成しません。

### 既存API（互換bridgeの接続先）

| option | 型 | 既定値 | 必須条件 |
| --- | --- | --- | --- |
| `modules.paseo.enable` | boolean | `false` | legacyで直接起動する場合`true` |
| `modules.paseo.hostname` | 空でない文字列 | `"localhost"` | daemonが広告するhostname |
| `modules.paseo.environmentFile` | null または絶対runtime path文字列 | `null` | nullはユーザーの`~/paseo/daemon.env` |

公開登録で`enable=true; deploy=true; host == networking.hostName`の場合、bridgeが上記3項目を通常代入します。**逆方向のbridgeではありません**。legacy enableだけでは公開namespaceへ登録しません。両経路を別々の値で指定すると競合します。

pathは引用符付き文字列で指定します。store内・colon・改行・Nixパスリテラルは拒否されます。HM標準`programs.pi-coding-agent.configDir`はdaemonの`PI_CODING_AGENT_DIR`へ反映されます。調整には`systemd.user.services.paseo-daemon`を使います。

## 設定例

HMユーザー1名とruntime envを用意します。Piのcontext-modeに対するunfree許可も必要です。

```nix
{ lib, ... }:
{
  networking.hostName = "development"; # 既存OSでは実hostnameを保持
  users.users.dev.isNormalUser = true;
  modules.home-manager.users = [ "dev" ];
  home-manager.users.dev.home.stateVersion = "25.11";
  nixpkgs.config.allowUnfreePredicate =
    pkg: lib.getName pkg == "context-mode";

  modules.public-services."dev.example.org".paseo = {
    enable = true;
    host = "development";
    environmentFile = "/run/secrets/paseo.env";
  };
}
```

`/run/secrets/paseo.env`は利用側で復号・配置し、`dev`が読める権限にします。legacyのみ使うなら公開登録の代わりに次を指定します。

```nix
modules.paseo = {
  enable = true;
  hostname = "dev.example.org";
  # environmentFile未指定: ~/paseo/daemon.env
};
```

共有moduleで管理しないendpointの登録だけなら`enable=true; host="<所有OS>"; deploy=false;`とします。local HMユーザー・env・Piはその登録には不要です。共有管理する別OS/guestは同じregistryを読み、`deploy`を既定trueのままにします。非所有OSではhost不一致によりlocal daemonは作られません。

## 設定の注意

- listenerは固定`127.0.0.1:6767`です。legacy経路は全HMユーザーへ配布するため、複数daemonの同時起動は競合します。公開local経路は1ユーザーassertionで防ぎます。
- `relay.enabled=true`、Piを常に有効化し、[claude-code](module-claude-code)有効時だけClaude Code providerも有効化します（daemon PATHのHM profileにある`claude`を使用し、認証は各ユーザーの`~/.claude`）。MCP/injection・dictation・voiceMode・webUiと他agent providerは無効です。hostname指定だけでHTTP UIが公開されるわけではありません。
- envがないと`ConditionPathExists`により起動しません。unitは`default.target`で起動し`Restart=on-failure`、5秒後再試行、起動timeoutは5分です。
- 起動前に`~/paseo`を0700で作成し、**`config.json`を0600で置き換えます**。手編集のconfigは維持されません。npm cacheは`~/paseo/npm-cache`、`UMask=0077`。
- 認証・履歴・可変データを宣言的管理しません。ログアウト後の常駐に必要なlingerは利用側の責務です。
- `modules.pi.enable=false`を通常代入すると依存と競合します。

## option一覧

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.paseo.enable` | boolean | `false` | Whether to enable shared Paseo daemon configuration. |
| `modules.paseo.environmentFile` | null or string | `null` | Runtime environment file; null uses each user’s ~/paseo/daemon.env. |
| `modules.paseo.hostname` | non-empty string | `"localhost"` | Hostname advertised by Paseo; standalone defaults to localhost. |
| `modules.paseo.relay.enable` | boolean | `false` | Whether to enable the Paseo relay, which exposes the daemon beyond the local listener through the relay service. |

<!-- attos-options:end -->

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/paseo/default.nix): legacy API、Pi依存、runtime path型。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/paseo/home.nix): JSON、user unit。
- [package](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/pa/paseo/package.nix): 固定sourceからのbuild。
- [公開bridge](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/public-services/default.nix) / [共通型](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/public-services/lib.nix): 公開namespaceとruntime path型。
