# open-webui

Ollama向けのチャットUI・RAG・web search・コード実行をOpen WebUI OCI containerで提供します。NixOS scopeのみ、HMユーザー不要です。local配置で[Docker](module-docker)・[Swarm](module-swarm)・[Ollama](module-ollama)・[Open Terminal](module-open-terminal)を自動有効化します。SearXNG moduleはimportしますが自動enableはしません。importは[共通設定](Home)、公開経路は[公開サービス](module-public-services)参照。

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

ローカル配備は`enable && deploy && host == networking.hostName`のときだけです。別hostの登録や`deploy = false`では保存先・secret・ローカル依存を要求しません。各OSは同じ登録をimportし、通常は`deploy = true`のまま所有hostを選びます。`false`は管理外backendの登録用です。HTTP経路は内部の`http://open-webui:8080`で固定され、任意endpoint用の独自optionはありません。gatewayから同じ`traefik` overlay上のbackendに到達できる構成が前提です。
同種OCIサービスの内部名は共通なので、FQDNごとに別hostのbackendを分離する仕組みではありません。

namespaceは`modules.public-services."<FQDN>".open-webui`です。globalな`modules.open-webui.enable`はありません。

| option | 型 | 既定値 | 必須条件・意味 |
| --- | --- | --- | --- |
| `enable` | `bool` | `false` | hostname登録 |
| `deploy` | `bool` | `true` | 所有hostに配備（既定true）。`false`は登録のみ |
| `private` | `bool` | `false` | 公開CNAME除外・Traefik allowlist |
| `host` | `nullOr nonEmptyStr` | `null` | 有効時必須。配備所有者の`networking.hostName` |
| `dataDir` | `nullOr absolutePath文字列` | `null` | local配置時必須。`data`と認証stateを含むroot |
| `ollamaUrl` | `nullOr nonEmptyStr` | `null` | local配置時必須。containerから到達できるOllama HTTP endpoint |

WebUIのruntime envは`modules.open-terminal.environmentFile`を共用します。local配備には有効なSearXNG登録が必要で、検索URLは固定の`http://searxng:8080/search`です。検索登録の所有hostが異なる場合も、この内部経路への到達性は利用側で用意します。

local必須値は`enable && deploy && host == networking.hostName`の設定評価時に要求され、無効時・remote登録時には要求されません。指定した値の型検査は無効時にも適用されます。runtime pathは引用符付き絶対文字列とし、Nix path literal・store内・colon・改行を拒否します。実ファイル・secret・mount・権限は実行時に利用側が用意します。

依存のOpen Terminalでは`modules.open-terminal.{dataDir,environmentFile,uid,gid}`も有効時必須です。TerminalのCORSはlocal WebUIの`https://<FQDN>`を既定とし、標準OCI environmentで調整します。WebUI専用envが必要なら標準OCI `open-webui.environmentFiles`を通常代入できますが、Terminalのruntime env入力は引き続き必要です。

関連する標準option:

- `virtualisation.oci-containers.containers.open-webui.{image,environment,environmentFiles,volumes,networks,extraOptions,autoRemoveOnStop}`: 詳細機能の調整。フィールドごとの`mkDefault`で、通常代入でscalar/listを置換できます。Terminal・local検索への必須`dependsOn`や依存enable・unit順序/mount要件は保持します。
- `services.ollama.{home,modelsDir,host,port,loadModels,package,openFirewall,environmentVariables}`: 保存先・listener・モデル・GPU等はconsumerが設定。
- `systemd.services.docker-open-webui`、`systemd.services.ollama`: unit順序・secret producer等の追加依存。

WebUIの既定envはweb search（SearXNG、言語`all`、3件・並行2）、Ollama RAG embedding（`embeddinggemma`）とhybrid search、Pyodide code execution/interpreter（file persistence無効）、context compaction（threshold 24000 / cap 32000 / retention 40%）を有効にします。Web loader並行3、fetch最大20000。モデルmetadataはbuiltin tools・code interpreter・terminal・web searchを許可し、既定featureはweb searchとcode interpreter、terminal IDは`open-terminal`、function callingは`native`です。認証key fileは`/app/backend/data/.webui_secret_key`を参照します。

## 設定例

[共通設定](Home)をimport済みのNixOS設定です。local配置には[Swarm](module-swarm)のrole別入力が必要です。以下はmanagerとlocal検索の例です。アドレス・storage・UID/GIDはホストに合わせて変更します。

```nix
{
  networking.hostName = "server"; # hostと一致させる
  modules.swarm = {
    role = "manager";
    advertiseAddress = "10.250.0.1";
    networkSubnet = "10.251.0.0/24";
    networkGateway = "10.251.0.1";
  };
  modules.public-services."chat.example.org".open-webui = {
    enable = true;
    host = "server";
    dataDir = "/srv/open-webui";
    ollamaUrl = "http://10.250.0.1:11434";
  };
  modules.public-services."search.example.org".searxng = {
    enable = true;
    host = "server";
    private = true;
    environmentFile = "/run/secrets/searxng.env";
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

[SearXNG](module-searxng)のenvにはruntimeの`SEARXNG_SECRET`が必要です。private検索のgateway routeにはTraefikの非空`privateNetworks`も必要です。

remote WebUIの登録だけなら依存やsecret・storage・URL入力は不要です:

```nix
modules.public-services."chat.example.org".open-webui = {
  enable = true;
  host = "app-node";
  deploy = false;
};
```

## 設定の注意

- local配置は各所有hostで1件まで。小文字FQDN、visibility・HTTP backend・alias制約は[公開サービス](module-public-services)に従います。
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
- [public-apps.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/public-apps.nix): image・env・依存、固定検索経路と別hostの検索登録、標準option上書き、remote配置抑制。

評価手順は[共通設定](Home)参照。評価成功はimageのbuild、モデル取得、chat/search/terminalの実機動作を保証しません。
