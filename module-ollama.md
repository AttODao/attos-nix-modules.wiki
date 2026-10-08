# Ollama / Open WebUI

`modules/ollama/` がnative Ollamaと任意のOpen WebUIを一つのmoduleとして提供します。NixOS scopeのみ、HMユーザー不要です。入口は[共通設定](Home)、配置は[公開サービスAPI](module-public-services)に従います。

## 公開API

namespaceは`modules.public-services."<FQDN>".ollama`です。`enable=true`で所有OSのOllamaを有効化し、**`webui=true`**でOpen WebUIも有効化します。`webui`の既定はfalseです。単独利用は同じ入力を `modules.ollama`へ指定します（hostname既定localhost、host/deploy/private等不要）。旧公開recordの`open-webui`は使いません。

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
| `ollamaUrl` | null / 非空文字列、null | WebUI local有効時だけ必須。containerから到達するOllama URL |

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

APIは既定127.0.0.1:11434（firewallを開けない）、WebUIはhost network＋loopback listenerでlocalhost:8080から使用します。ollamaUrl未指定ならlocal APIへ接続します。Swarm・公開record・Terminal・検索は必須ではありません。Terminal/searchを使う場合は各moduleを明示設定します。Terminal接続URL/API認証はUIのAdmin Settings等で設定し、単独時の接続先は`http://127.0.0.1:8001`です。既存DBを上書きしたり接続設定を自動移行しません。Pyodide/RAG/context compactionの独立した既定は共通で、embeddinggemma/lfm2.5等の必要モデルは既存`loadModels`やnative OCI environmentで選択してください。public branchの以下の要件は従来どおりです。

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

UIを使う場合は[Swarm](module-swarm)のrole/address入力、[Open Terminal](module-open-terminal)の`dataDir/environmentFile/uid/gid`、有効な[SearXNG](module-searxng)登録が必要です。runtime envはTerminalと共用し、secretは引用符付きの復号済みpathで供給します。別hostの検索登録でも内部`http://searxng:8080/search`への到達性はconsumerが用意します。private proxyは[Traefik](module-traefik)の非空privateNetworksを必要とします。

## Packageとruntime既定

| 対象 | 既定 |
| --- | --- |
| native Ollama | 利用ホストのnixpkgsに依存。package/GPU driver/unfreeはconsumerが選択 |
| Open WebUI | `ghcr.io/open-webui/open-webui:v0.11.4`（tag、digest未指定） |
| Open Terminal | `ghcr.io/open-webui/open-terminal:0.14.0`（tag、digest未指定） |

Ollamaは`OLLAMA_NO_CLOUD=1`、context32768、parallel1、keepalive10m、`syncModels=false`を共有既定とし、`openFirewall`は公開recordならtrue、単独利用ならfalseです。env公開入力はkeyごとにmergeし、標準native optionの明示上書きも可能です。無認証APIを外部へ露出させず、必要なら`services.ollama.openFirewall=false`とinterface別firewallを指定してください。

home/modelsDirのmountとnetwork-onlineを待ち、異常終了時5秒後に再起動します。WebUIはoverlay・Ollama・model-loaderの後に起動します。orderingはendpoint healthの保証ではありません。

UIはSearXNG web search、embeddinggemma/hybrid RAG、Pyodide code実行、lfm2.5のcontext compactionを維持します。認証keyは`/app/backend/data/.webui_secret_key`、既存`dataDir/data`を同じcontainer pathへmountします。DBのConfigVarはenvironmentより優先するため、変更時はUIのAdmin Settingsを確認してください。

## 保持と安全性

- module統合・webui切替で既存モデル・認証・DB・保存先・pairingは移動・削除しません。UI無効化は可変データの削除ではありません。
- runtime pathへsecret内容を読み込んだりstoreへ埋め込んだりしません。owner/mode・復号順・rotationのrestartはconsumerの責務です。
- containerのloopbackではhost Ollamaへ届きません。listenAddress、ollamaUrl、routing/firewallを揃えます。
- UI/Terminalは従来のcontainer/service名を保持し、Terminalにhost全体・Docker socketをmountしません。Terminal実行・CORS・workspace UID/GIDを確認してください。
- 公開registryにはhostが必須ですが、modules.ollamaの単独利用には不要です。同じ所有OSに同種local deploymentは1件までです。

## 実装と検証

- [ollama/default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ollama/default.nix): 公開schema・WebUI flag/依存・OCI。
- [ollama/nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ollama/nixos.nix): native backend・既存runtime既定。
- [tests/ollama.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/ollama.nix): backend-only/UI toggle・型・配置・HTTP route・保存先検査。
- [tests/public-apps.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/public-apps.nix): OCI image/env・Terminal/CORS・remoteとnative上書き。

評価手順は[共通設定](Home)参照。評価成功はbuild・モデル取得・GPU・chat/search/Terminalの実機動作を保証しません。
