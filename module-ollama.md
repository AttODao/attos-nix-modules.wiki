# Ollama / Open WebUI

`modules/ollama/` がnative Ollamaと任意のOpen WebUIを一つのmoduleとして提供します。NixOS scopeのみ、HMユーザー不要です。配置は[公開サービスAPI](module-public-services)に従います。

## 公開API

namespaceは`modules.public-services."<FQDN>".ollama`です。`enable=true`で所有OSのOllamaを有効化し、**`webui=true`**でOpen WebUIも有効化します。`webui`の既定はfalseです。単独利用は同じ入力を `modules.ollama`へ指定します（hostname既定localhost、host/deploy/private等不要）。公開recordに`open-webui` serviceはなく、WebUIは`ollama.webui`で有効化します。

| option | 型・既定値 | 意味 |
| --- | --- | --- |
| `enable` | bool、false | Ollamaの登録・有効化 |
| `host` | null / 非空文字列、null | 有効時必須。所有OSの`networking.hostName` |
| `deploy` | bool、true | falseは管理外登録だけ。local serviceを作らない |
| `private` | bool、false | CNAME除外・WebUI gateway allowlist |
| `webui` | bool、false | local Open WebUI・Docker/Swarm/Open Terminal依存とHTTP routeを有効化 |
| `package` | native package型・既定 | CPU/Vulkan等のbackend package |
| `home` | native string型、`/var/lib/ollama` | 既存service home |
| `modelsDir` | native string型、実効home配下`models` | 既存model保存先 |
| `listenAddress` | native host型、`127.0.0.1` | native `services.ollama.host`。所有OSを指定する`host`とは別 |
| `port` | native port型、11434 | listener port |
| `loadModels` | native string list型、`[]` | 起動後に取得するモデル |
| `environmentVariables` | native string attrs型、`{}` | 共有既定へkeyごとにmerge。非秘密のみ |
| `dataDir` | null / runtime絶対path文字列、null | WebUI local有効時だけ必須。既存UI data/auth root |
| `ollamaUrl` | null / 非空文字列、null | 公開WebUI local有効時だけ必須。containerから到達するOllama URL |
| `backendUrl` | null / 非空文字列、null | WebUIの明示HTTP(S) upstream。`webui=true`の`deploy=false`登録で必須、nullは内部`http://open-webui:8080` |

backendは`enable && deploy && host一致`、UIはさらに`webui`がtrueの場合だけ配備します。無効・remote・deploy=falseでlocal unitや依存・必須pathを要求しません。backend-onlyではDocker/Swarm/Terminal・UI secret・検索登録は不要です。

`webui=false`ではHTTP proxy routeを作らず、Ollama APIを自動的にHTTP proxyへ公開しません。enabled backendのDNS/CNAME登録とprivate制約は通常の公開サービス契約に従います。native listenerのfirewallとアクセス制限はconsumerの責務です。

## localhost単独利用

```nix
modules.ollama = {
  enable = true;
  webui = true;
  dataDir = "/srv/open-webui";
};
```

APIは既定127.0.0.1:11434（firewallを開けない）、WebUIはhost network＋loopback listenerでlocalhost:8080から使用します。ollamaUrl未指定ならlocal APIへ接続します。Swarm・公開record・Terminal・検索は必須ではありません。Terminal/searchを使う場合は各moduleを明示設定します。Terminal接続URL/API認証はUIのAdmin Settings等で設定し、単独時の接続先は`http://127.0.0.1:8001`です。既存DBを上書きしたり接続設定を自動移行しません。Pyodide/RAG/context compactionの独立した既定は共通で、embeddinggemma/lfm2.5等の必要モデルは既存`loadModels`やnative OCI environmentで選択してください。

## 設定例

```nix
modules.public-services."llm.example.org".ollama = {
  enable = true;
  host = "server";
  private = true;
  webui = true; # falseならOllamaだけ。既存モデルを削除しない
  home = "/srv/ollama";
  modelsDir = "/srv/ollama/models";
  listenAddress = "10.250.0.1";
  port = 11434;
  loadModels = [ "embeddinggemma" "lfm2.5:8b-a1b-q4_K_M" ];
  dataDir = "/srv/open-webui";
  ollamaUrl = "http://10.250.0.1:11434";
};
```

UIを使う場合は[Swarm](module-swarm)のrole/address入力、[Open Terminal](module-open-terminal)の`dataDir/environmentFile/uid/gid`、有効な[SearXNG](module-searxng)登録が必要です。runtime envはTerminalと共用し、secretは引用符付きの復号済みpathで供給します。検索先は有効なSearXNG登録のHTTP upstream（既定の内部`http://searxng:8080`、または`backendUrl`）に`/search`を付けたURLで、別hostの検索登録でも到達性はconsumerが用意します。private proxyは[Traefik](module-traefik)の非空privateNetworksを必要とします。

## Packageとruntime既定

| 対象 | 既定 |
| --- | --- |
| Open WebUI | `ghcr.io/open-webui/open-webui:v0.11.4@sha256:9591b13f13843c7721c2b8eaf7382846c81b3ffe126526d1888d1fed50c6a33f`（tag・digest固定） |
| Open Terminal | `ghcr.io/open-webui/open-terminal:0.14.0@sha256:81a5394b3cd4ae32adb600f2135f09ee124de37f26b0a780e2f5692472c0fc5c`（tag・digest固定） |

Ollamaは`OLLAMA_NO_CLOUD=1`、context32768、parallel1、keepalive10m、`syncModels=false`、`openFirewall=false`を共有既定とします（公開record・単独利用共通）。env公開入力はkeyごとにmergeします。無認証APIを外部へ露出させず、必要な到達はsource/interface別firewallで許可してください。

home/modelsDirのmountとnetwork-onlineを待ち、異常終了時5秒後に再起動します。WebUIはoverlay・Ollama・model-loaderの後に起動します。

UIはSearXNG web search、embeddinggemma/hybrid RAG、Pyodide code実行、lfm2.5のcontext compactionを維持します。認証keyは`/app/backend/data/.webui_secret_key`、既存`dataDir/data`を同じcontainer pathへmountします。DBのConfigVarはenvironmentより優先するため、変更時はUIのAdmin Settingsを確認してください。

## 保持と安全性

- webui切替で既存モデル・認証・DB・保存先・pairingは移動・削除しません。UI無効化は可変データの削除ではありません。
- containerのloopbackではhost Ollamaへ届きません。listenAddress、ollamaUrl、routing/firewallを揃えます。
- container名は`open-webui`・`open-terminal`で、Terminalにhost全体・Docker socketをmountしません。
- 同じ所有OSに同種local deploymentは1件までです。

## 実装

- [ollama/default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ollama/default.nix): 公開schema・WebUI flag/依存・OCI。
- [ollama/nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ollama/nixos.nix): native backend・既存runtime既定。
