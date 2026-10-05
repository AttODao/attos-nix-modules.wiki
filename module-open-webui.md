# open-webui

Ollama向けのチャットUI・RAG・web search・コード実行をOpen WebUI OCI containerで提供します。NixOS scopeのみ、HMユーザー不要です。local配置で[Docker](module-docker)・[Swarm](module-swarm)・[Ollama](module-ollama)・[Open Terminal](module-open-terminal)を自動有効化します。SearXNG moduleはimportしますが自動enableはしません。importは[共通設定](Home)、公開経路は[公開サービス](module-public-services)参照。

**公開状態:** 作業ツリーの新規module（本体未コミット）。

現在の作業ツリーを記載しています。`git ls-tree HEAD modules/open-webui/default.nix`に登録はなく、mainのsourceリンクは本体のcommit・pushまで利用できません。

## Packageとバージョン

| 対象 | sourceの既定値 | 固定状況 |
| --- | --- | --- |
| Open WebUI OCI | `ghcr.io/open-webui/open-webui:v0.11.4` | version tag指定、digest未指定 |
| 依存Open Terminal OCI | `ghcr.io/open-webui/open-terminal:0.14.0` | version tag指定、digest未指定 |
| local SearXNGを使う場合 | `searxng/searxng:2026.10.4-d48c4b555` | version tag指定、digest未指定 |
| native Ollama・Docker等 | 利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない） | 利用側のlockに従う |

OCI imageは`lib.mkDefault`で上書き可能です。通常のモデル一覧はOllama moduleで固定しませんが、WebUI environmentはembedding用`embeddinggemma`・context compaction用`lfm2.5:8b-a1b-q4_K_M`を既定指定します。モデルtagの内容は未固定で、package versionやdigest固定を意味しません。ホストの実際の選択package版の確認例（`HOST`を置換）:

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.config.services.ollama.package.version'
```

## 設定項目

namespaceは`modules.public-services."<FQDN>".open-webui`です。globalな`modules.open-webui.enable`はありません。

| option | 型 | 既定値 | 必須条件・意味 |
| --- | --- | --- | --- |
| `enable` | `bool` | `false` | hostname登録 |
| `deploy` | `bool` | `true` | `enable && deploy`でlocal配置。`false`ならremote登録のみ |
| `private` | `bool` | `false` | 公開CNAME除外・Traefik allowlist |
| `backendUrl` | `nonEmptyStr` | `"http://open-webui:8080"` | Traefikから到達できるHTTP(S) URL。remoteは明示 |
| `dataDir` | `nullOr absolutePath文字列` | `null` | local配置時必須。`data`と認証stateを含むroot |
| `environmentFile` | `nullOr absolutePath文字列` | `null` | local時に未指定なら`modules.open-terminal.environmentFile`を使用（実効値必須） |
| `ollamaUrl` | `nullOr nonEmptyStr` | `null` | local配置時必須。containerから到達できるOllama HTTP endpoint |
| `searxngUrl` | `nullOr nonEmptyStr` | `null` | local時に明示、または有効SearXNG登録ちょうど1件から導出 |

`searxngUrl`未指定ならlocal/remoteを問わず唯一のSearXNG登録の`backendUrl`の末尾slashを取り除き`/search`を追加します。0件・複数件ならlocal評価時に必須値不足となります。明示すると登録件数に依存しません。

local必須値は`enable && deploy`の設定評価時に要求され、無効時・remote登録時には要求されません。指定した値の型検査は無効時にも適用されます。runtime pathは引用符付き絶対文字列とし、Nix path literal・store内・colon・改行を拒否します。実ファイル・secret・mount・権限は実行時に利用側が用意します。

依存のOpen Terminalでは`modules.open-terminal.{dataDir,environmentFile,uid,gid}`も有効時必須です。`allowedOrigins`はこのmoduleが`mkDefault "https://<FQDN>"`を供給します。WebUI専用envを指定してもTerminalのenv要求はなくなりません。

関連する標準option:

- `virtualisation.oci-containers.containers.open-webui.{image,environment,environmentFiles,volumes,extraOptions}`: 詳細機能の調整。envの既定値は`mkDefault`。
- `services.ollama.{home,modelsDir,host,port,loadModels,package,openFirewall,environmentVariables}`: 保存先・listener・モデル・GPU等はconsumerが設定。
- `systemd.services.docker-open-webui`、`systemd.services.ollama`: unit順序・secret producer等の追加依存。

WebUIの既定envはweb search（SearXNG、言語`all`、3件・並行2）、Ollama RAG embedding（`embeddinggemma`）とhybrid search、Pyodide code execution/interpreter（file persistence無効）、context compaction（threshold 24000 / cap 32000 / retention 40%）を有効にします。Web loader並行3、fetch最大20000。モデルmetadataはbuiltin tools・code interpreter・terminal・web searchを許可し、既定featureはweb searchとcode interpreter、terminal IDは`open-terminal`、function callingは`native`です。認証key fileは`/app/backend/data/.webui_secret_key`を参照します。

## 設定例

[共通設定](Home)をimport済みのNixOS設定です。local配置には[Swarm](module-swarm)のrole別入力が必要です。以下はmanagerと外部検索endpointの例です。アドレス・storage・UID/GIDはホストに合わせて変更します。

```nix
{
  modules.swarm = {
    role = "manager";
    advertiseAddress = "10.250.0.1";
    networkSubnet = "10.251.0.0/24";
    networkGateway = "10.251.0.1";
  };
  modules.public-services."chat.example.org".open-webui = {
    enable = true;
    dataDir = "/srv/open-webui";
    environmentFile = "/run/secrets/webui.env";
    ollamaUrl = "http://10.250.0.1:11434";
    searxngUrl = "https://search-backend.example.org/search";
  };
  modules.open-terminal = {
    dataDir = "/srv/open-terminal";
    environmentFile = "/run/secrets/terminal.env";
    uid = 1300;
    gid = 1301;
  };
  services.ollama = {
    home = "/srv/ollama";
    modelsDir = "/srv/ollama/models";
    host = "10.250.0.1";
    port = 11434;
    openFirewall = false; # 必要なbackend経路だけ利用側で許可
    loadModels = [ "embeddinggemma" "lfm2.5:8b-a1b-q4_K_M" ];
  };
}
```

envの内容・Terminal認証の設定はruntimeに安全に供給します。Ollamaにはchatで使うモデルも必要に応じて追加します。containerからOllamaへのfirewall・routingをconsumerが許可してください。HTTPS公開には別途[Traefik](module-traefik)設定が必要です。

local検索を使う場合は`searxngUrl`を省略し、[SearXNG](module-searxng)を1件登録します:

```nix
modules.public-services."search.example.org".searxng = {
  enable = true;
  private = true;
  environmentFile = "/run/secrets/searxng.env";
};
```

このenvにはruntimeの`SEARXNG_SECRET`が必要です。private検索のgateway routeにはTraefikの非空`privateNetworks`も必要です。

remote WebUIの登録だけなら依存やsecret・storage・URL入力は不要です:

```nix
modules.public-services."chat.example.org".open-webui = {
  enable = true;
  deploy = false;
  backendUrl = "http://10.250.0.2:8080";
};
```

## 設定の注意

- local配置は1件まで。小文字FQDN、visibility・HTTP backend・alias制約は[公開サービス](module-public-services)に従います。
- `dataDir`と`dataDir/data`はroot所有0700で作成し、後者を`/app/backend/data`へmountします。認証・DB・`.webui_secret_key`を含む既存stateを保持し、backup・移行・権限はconsumerが確認します。
- Open Terminalは別workspaceのみをmountしhost filesystem全体やDocker socketをmountしませんが、コード実行機能を提供します。`modules.open-terminal.uid/gid`はworkspaceのownerでありcontainer userを変更しません。採用imageのuserまたは標準OCI `user`・user namespace mappingと整合させます。認証・CORS・backend到達範囲・信頼する利用者を確認してください。runtime envをNix storeへ取り込まないでください。
- Ollama moduleはlistenerをconsumerに任せます。native既定の`127.0.0.1`はDocker containerのloopbackでは到達できません。`ollamaUrl`にcontainerから到達できるhost addressを指定します。GPU設定・unfree policyも別途必要です。
- WebUIはOpen Terminalと、local SearXNGがある場合そのcontainerに`dependsOn`を設定します。Swarm overlay準備・Ollama・モデルloader unit後に起動しますが、unit順序は実endpointのhealth保証ではありません。
- `traefik` overlay上で`--restart=unless-stopped`・`autoRemoveOnStop = false`を使用します。public/private proxy制限は直接backendのfirewallに代わりません。
- secret producerの起動順序・同一pathのrotation時restart、Swarm通信のLAN-only許可、既存WebUI UI設定との整合性はconsumerの責務です。依存enableを通常優先度`false`にすると競合します。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/open-webui/default.nix): 公開option、検索URL導出、依存、WebUI env・OCI。
- [open-terminal/nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/open-terminal/nixos.nix): workspace・実行container。
- [ollama/nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ollama/nixos.nix): nativeサービス共通設定。
- [public-apps.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/public-apps.nix): image・env・依存、明示/remote検索URL、標準option上書き、remote配置抑制。

評価手順は[共通設定](Home)参照。評価成功はimageのbuild、モデル取得、chat/search/terminalの実機動作を保証しません。
