# Ollama / Open WebUI

`modules/ollama/` がnative Ollamaと任意のOpen WebUIを一つのmoduleとして提供します。NixOS scopeのみ、HMユーザー不要です。配置は[公開サービスAPI](module-public-services)に従います。

## 公開API

namespaceは`modules.public-services."<FQDN>".ollama`です。`enable=true`で所有OSのOllamaを有効化し、**`webui=true`**でOpen WebUIも有効化します。`webui`の既定はfalseです。単独利用は同じ入力を `modules.ollama`へ指定します（hostname既定localhost、host/deploy/private等不要）。公開recordに`open-webui` serviceはなく、WebUIは`ollama.webui`で有効化します。

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.ollama.dataDir` | null or string | `null` | Open WebUI root whose data/ directory holds its database and secret key; required when webui is enabled. |
| `modules.ollama.enable` | boolean | `false` | Whether to enable Ollama with optional Open WebUI. |
| `modules.ollama.environmentVariables` | attribute set of string | `{ }` | Set arbitrary environment variables for the ollama service.<br><br>Be aware that these are only seen by the ollama server (systemd service), not normal invocations like `ollama run`. Since `ollama run` is mostly a shell around the ollama server, this is usually sufficient.  |
| `modules.ollama.home` | string | `"/var/lib/ollama"` | The home directory that the ollama service is started in.  |
| `modules.ollama.hostname` | string matching the pattern [a-zA-Z0-9]([a-zA-Z0-9.-]*[a-zA-Z0-9])? | `"localhost"` | Hostname advertised by the standalone service; does not register DNS or a proxy route. |
| `modules.ollama.listenAddress` | string | `"127.0.0.1"` | Address the native Ollama API listens on (services.ollama.host). The module never opens the firewall for it; admit clients with the consumer's source/interface rules. |
| `modules.ollama.loadModels` | list of string | `[ ]` | Download these models using `ollama pull` as soon as `ollama.service` has started.<br><br>This creates a systemd unit `ollama-model-loader.service`. Use `services.ollama.syncModels` to automatically remove any models not currently declared here.<br><br>Search for models of your choice from: &lt;https://ollama.com/library&gt;  |
| `modules.ollama.modelsDir` | string | `"\${config.services.ollama.home}/models"` | The directory that the ollama service will read models from and download new models to.  |
| `modules.ollama.ollamaUrl` | null or non-empty string | `null` | Ollama URL that Open WebUI calls. Standalone defaults to http://127.0.0.1:&lt;services.ollama.port&gt; (the container uses host networking); a public WebUI requires an address reachable from the container's Docker bridge. Routing and firewall stay with the consumer. |
| `modules.ollama.package` | package | `pkgs.ollama` | The ollama package to use. Different packages use different hardware acceleration.<br><br>- `ollama`: default behavior; usually equivalent to `ollama-cpu` - if `nixpkgs.config.rocmSupport` is enabled, is equivalent to `ollama-rocm` - if `nixpkgs.config.cudaSupport` is enabled, is equivalent to `ollama-cuda` - otherwise defaults to `ollama-cpu` - `ollama-cpu`: disable GPU; only use CPU - `ollama-rocm`: supported by most modern AMD GPUs - may require overriding gpu type with `services.ollama.rocmOverrideGfx` if rocm doesn't detect your AMD gpu - `ollama-cuda`: supported by most modern NVIDIA GPUs - `ollama-vulkan`: supported by most GPUs  |
| `modules.ollama.port` | 16 bit unsigned integer; between 0 and 65535 (both inclusive) | `11434` | Which port the ollama server listens to.  |
| `modules.ollama.webui` | boolean | `false` | Also run the Open WebUI frontend in Docker. A public deployment then enables Open Terminal on the same host and needs an enabled SearXNG registry entry. False runs only Ollama and creates no HTTP proxy route. |
| `modules.public-services.<name>.ollama.backendUrl` | null or non-empty string | `null` | HTTP upstream reachable by the gateway, with an explicit port (for example http://10.250.0.2:3000); required when enabled. The owner publishes the service on this address and port. |
| `modules.public-services.<name>.ollama.dataDir` | null or string | `null` | Open WebUI root whose data/ directory holds its database and secret key; required when webui is enabled. |
| `modules.public-services.<name>.ollama.deploy` | boolean | `true` | Deploy on the owner host when enabled. False explicitly registers an externally managed endpoint without creating local dependencies or units. |
| `modules.public-services.<name>.ollama.enable` | boolean | `false` | Whether to enable Ollama with optional Open WebUI. |
| `modules.public-services.<name>.ollama.environmentVariables` | attribute set of string | `{ }` | Set arbitrary environment variables for the ollama service.<br><br>Be aware that these are only seen by the ollama server (systemd service), not normal invocations like `ollama run`. Since `ollama run` is mostly a shell around the ollama server, this is usually sufficient.  |
| `modules.public-services.<name>.ollama.home` | string | `"/var/lib/ollama"` | The home directory that the ollama service is started in.  |
| `modules.public-services.<name>.ollama.host` | null or non-empty string | `null` | Owner's networking.hostName, required when enabled. Every fleet configuration imports the same registry; only this host deploys the service. |
| `modules.public-services.<name>.ollama.listenAddress` | string | `"127.0.0.1"` | Address the native Ollama API listens on (services.ollama.host). The module never opens the firewall for it; admit clients with the consumer's source/interface rules. |
| `modules.public-services.<name>.ollama.loadModels` | list of string | `[ ]` | Download these models using `ollama pull` as soon as `ollama.service` has started.<br><br>This creates a systemd unit `ollama-model-loader.service`. Use `services.ollama.syncModels` to automatically remove any models not currently declared here.<br><br>Search for models of your choice from: &lt;https://ollama.com/library&gt;  |
| `modules.public-services.<name>.ollama.modelsDir` | string | `"\${config.services.ollama.home}/models"` | The directory that the ollama service will read models from and download new models to.  |
| `modules.public-services.<name>.ollama.ollamaUrl` | null or non-empty string | `null` | Ollama URL that Open WebUI calls. Standalone defaults to http://127.0.0.1:&lt;services.ollama.port&gt; (the container uses host networking); a public WebUI requires an address reachable from the container's Docker bridge. Routing and firewall stay with the consumer. |
| `modules.public-services.<name>.ollama.package` | package | `pkgs.ollama` | The ollama package to use. Different packages use different hardware acceleration.<br><br>- `ollama`: default behavior; usually equivalent to `ollama-cpu` - if `nixpkgs.config.rocmSupport` is enabled, is equivalent to `ollama-rocm` - if `nixpkgs.config.cudaSupport` is enabled, is equivalent to `ollama-cuda` - otherwise defaults to `ollama-cpu` - `ollama-cpu`: disable GPU; only use CPU - `ollama-rocm`: supported by most modern AMD GPUs - may require overriding gpu type with `services.ollama.rocmOverrideGfx` if rocm doesn't detect your AMD gpu - `ollama-cuda`: supported by most modern NVIDIA GPUs - `ollama-vulkan`: supported by most GPUs  |
| `modules.public-services.<name>.ollama.port` | 16 bit unsigned integer; between 0 and 65535 (both inclusive) | `11434` | Which port the ollama server listens to.  |
| `modules.public-services.<name>.ollama.private` | boolean | `false` | Restrict this service's gateway HTTP/TCP routes to the configured private networks. The hostname is excluded from public CNAMEs only when every enabled service on it is private. |
| `modules.public-services.<name>.ollama.privateExtraNetworks` | list of non-empty string | `[ ]` | Additional source ranges admitted to this service's private HTTP gateway routes on top of modules.traefik.privateNetworks; requires private = true. Does not change TCP routes. |
| `modules.public-services.<name>.ollama.webui` | boolean | `false` | Also run the Open WebUI frontend in Docker. A public deployment then enables Open Terminal on the same host and needs an enabled SearXNG registry entry. False runs only Ollama and creates no HTTP proxy route. |

<!-- attos-options:end -->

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
