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
| `webui` | bool、false | local Open WebUI・Docker/Open Terminal依存とHTTP routeを有効化 |
| `package` | native package型・既定 | CPU/Vulkan等のbackend package |
| `home` | native string型、`/var/lib/ollama` | 既存service home |
| `modelsDir` | native string型、実効home配下`models` | 既存model保存先 |
| `listenAddress` | native host型、`127.0.0.1` | native `services.ollama.host`。所有OSを指定する`host`とは別 |
| `port` | native port型、11434 | listener port |
| `loadModels` | native string list型、`[]` | 起動後に取得するモデル |
| `environmentVariables` | native string attrs型、`{}` | 共有既定へkeyごとにmerge。非秘密のみ |
| `dataDir` | null / runtime絶対path文字列、null | WebUI local有効時だけ必須。既存UI data/auth root |
| `ollamaUrl` | null / 非空文字列、null | 公開WebUI local有効時だけ必須。containerから到達するOllama URL |
| `backendUrl` | null / 非空文字列、null | `webui=true`の有効時必須。`http://<address>:<port>`形式のWebUI gateway upstreamかつ所有hostのpublish先（container 8080） |

backendは`enable && deploy && host一致`、UIはさらに`webui`がtrueの場合だけ配備します。無効・remote・deploy=falseでlocal unitや依存・必須pathを要求しません。backend-onlyではDocker/Terminal・UI secret・検索登録・`backendUrl`は不要です。

`webui=false`ではHTTP proxy routeを作らず、Ollama APIを自動的にHTTP proxyへ公開しません。enabled backendのDNS/CNAME登録とprivate制約は通常の公開サービス契約に従います。native listenerのfirewallとアクセス制限はconsumerの責務です。

## localhost単独利用

```nix
modules.ollama = {
  enable = true;
  webui = true;
  dataDir = "/srv/open-webui";
};
```

APIは既定127.0.0.1:11434（firewallを開けない）、WebUIはhost network＋loopback listenerでlocalhost:8080から使用します。ollamaUrl未指定ならlocal APIへ接続します。公開record・Terminal・検索は必須ではありません。Terminal/searchを使う場合は各moduleを明示設定します。Terminal接続URL/API認証はUIのAdmin Settings等で設定し、単独時の接続先は`http://127.0.0.1:8001`です。既存DBを上書きしたり接続設定を自動移行しません。Pyodide/RAG/context compactionの独立した既定は共通で、embeddinggemma/lfm2.5等の必要モデルは既存`loadModels`やnative OCI environmentで選択してください。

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
  backendUrl = "http://127.0.0.1:8080"; # gatewayと同じhostの場合
  port = 11434;
  loadModels = [ "embeddinggemma" "lfm2.5:8b-a1b-q4_K_M" ];
  dataDir = "/srv/open-webui";
  ollamaUrl = "http://10.250.0.1:11434";
};
```

UIを使う場合は[Open Terminal](module-open-terminal)の`dataDir/environmentFile/uid/gid`と、有効な[SearXNG](module-searxng) recordが必要です（配置hostは問わない）。runtime envはTerminalと共用し、secretは引用符付きの復号済みpathで供給します。検索先はSearXNG recordの`<backendUrl>/search`なので、`backendUrl`はcontainerから届くaddress（`127.x`以外）にします。同じhostにSearXNGを配備する場合は`searx.service`の後に起動します。WebUIはlocal Docker bridge `backend-ollama`・`backend-open-terminal`（[Docker](module-docker)が自動作成）だけに接続し、Terminalへは後者で接続します。`backend-ollama`のinterface名は`br-open-webui`固定で、hostのOllamaへの到達はconsumerのfirewallでこのinterfaceに許可します。private proxyは[Traefik](module-traefik)の非空privateNetworksを必要とします。

## Packageとruntime既定

| 対象 | 既定 |
| --- | --- |
| Open WebUI | tag・digest固定のimage。値は[ollama/default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ollama/default.nix)を参照 |
| Open Terminal | tag・digest固定のimage。値は[open-terminal/nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/open-terminal/nixos.nix)を参照 |

Ollamaは`OLLAMA_NO_CLOUD=1`、context32768、parallel1、keepalive10mを共有既定とします（公開record・単独利用共通）。`syncModels`・`openFirewall`はupstream既定のfalseのままで、宣言外のモデルを消さず、firewallも開けません。env公開入力はkeyごとにmergeします。無認証APIを外部へ露出させず、必要な到達はsource/interface別firewallで許可してください。

home/modelsDirのmountとnetwork-onlineを待ち、異常終了時5秒後に再起動します。WebUIはbridge・Ollama・model-loaderの後に起動します。

UIはSearXNG web search、embeddinggemma/hybrid RAG、Pyodide code実行、lfm2.5のcontext compactionを維持します。認証keyは`/app/backend/data/.webui_secret_key`、既存`dataDir/data`を同じcontainer pathへmountします。DBのConfigVarはenvironmentより優先するため、変更時はUIのAdmin Settingsを確認してください。

## 保持と安全性

- webui切替で既存モデル・認証・DB・保存先・pairingは移動・削除しません。UI無効化は可変データの削除ではありません。
- containerのloopbackではhost Ollamaへ届きません。listenAddress、ollamaUrl、routing/firewallを揃えます。
- container名は`open-webui`・`open-terminal`で、Terminalにhost全体・Docker socketをmountしません。
- 同じ所有OSに同種local deploymentは1件までです。

## 実装

- [ollama/default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ollama/default.nix): 公開schema・WebUI flag/依存・OCI。
- [ollama/nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ollama/nixos.nix): native backend・既存runtime既定。
