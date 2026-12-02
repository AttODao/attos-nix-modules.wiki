# mcsmanager

単独利用は `modules.mcsmanager.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gatewayを不要にします（localhost既定: web 23333、daemon 24444）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN/Traefik連携説明は公開record経由の場合です。

ゲームサーバー管理パネルMCSManagerのwebとdaemonを、別々の非root accountのnative systemd serviceとして実行するNixOS専用moduleです。Home Manager設定はありません。Dockerは有効化せず、daemonにもDocker socketを渡しません。ゲームはdaemonと同じUIDのnative processとして動きます。管理web/daemonのHTTP経路とゲームportの転送は[Traefik](module-traefik)側が公開recordから生成します。

## Packageとバージョン

| 対象 | sourceの既定値 | 固定状況 |
| --- | --- | --- |
| `attopkgs.mcsmanager` | MCSManager公式release `mcsmanager_linux_release.tar.gz` | version・hashは`packages/by-name/mc/mcsmanager/package.nix`を参照 |
| Node.js・JRE等の実行package | `pkgs.nodejs`、daemonのpathに`pkgs.jre_headless`（`java`）と`javaPackages`の各`java<name>` | 利用ホストのnixpkgsに依存 |

公式release tarballの同梱済み`app.js`を使い、npm installは行いません。`autoPatchelfHook`でbinaryを修正し、`x86_64-linux`・`aarch64-linux`向けの`pty`・`file_zip`・`7z` helperのみinstallします。postPatchでdaemonの認証keyのstdout/log出力、packaged helperへの`chmodSync`、upload writer停止失敗時のkeyを含むerror出力を除去します。installCheckは`node --check`とkey出力の残存検査を行います。同梱releaseの起動確認（web asset・daemon prefix・認証済みlocal node・key非出力）は`attopkgs.mcsmanager-init`のGo testが一時state・偽credentialで行います。

## 設定項目

ローカル配備は`enable && deploy && host == networking.hostName`のときだけです。別hostの登録や`deploy = false`では保存先・account・keyを要求しません。HTTP経路は固定backendを持たず、`backendUrl`・`daemonBackendUrl`の明示が必要です。

公開時は`modules.public-services."<FQDN>".mcsmanager`内に指定します。単独利用の`modules.mcsmanager`には`host`・`deploy`・`private`・`backendUrl`・`backendAddress`がなく、代わりに`hostname`（既定`"localhost"`）があります。

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.mcsmanager.daemonBackendUrl` | null or string matching the pattern https?://[^[:space:]]+ | `null` | Daemon upstream reachable by the same HTTPS gateway; route /daemon/ without stripping its prefix. |
| `modules.mcsmanager.daemonKeyFile` | null or string | `null` | Runtime plaintext daemon authentication key, loaded with systemd credentials. Required unless generateDaemonKey is true. Never supply a Nix path literal or key contents. |
| `modules.mcsmanager.daemonPort` | 16 bit unsigned integer; between 0 and 65535 (both inclusive) | `24444` | Daemon HTTP/WebSocket listener under /daemon/; never opened by this module. |
| `modules.mcsmanager.daemonUser` | null or non-empty string | `null` | Existing non-root account running the daemon and native game processes; must differ from webUser. |
| `modules.mcsmanager.dataDir` | null or string | `null` | Consumer-owned state root; web and daemon state are kept in separate subdirectories. |
| `modules.mcsmanager.enable` | boolean | `false` | Whether to enable MCSManager game management. |
| `modules.mcsmanager.generateDaemonKey` | boolean | `false` | Generate dataDir/daemon-key atomically on first startup, privately as root; never replace an existing key. daemonKeyFile must be null or that same path. False uses a consumer-supplied runtime credential. |
| `modules.mcsmanager.group` | null or non-empty string | `null` | Existing non-Docker group used by both service accounts (state files remain private to their owner). |
| `modules.mcsmanager.hostname` | string matching the pattern [a-zA-Z0-9]([a-zA-Z0-9.-]*[a-zA-Z0-9])? | `"localhost"` | Hostname advertised by the standalone service; does not register DNS or a proxy route. |
| `modules.mcsmanager.initialAdminFile` | null or string | `null` | Optional runtime JSON initial administrator (userName and bcrypt passWord hash); only used when no users exist. Null uses the official initialization UI over the private management route. |
| `modules.mcsmanager.javaPackages` | attribute set of package | `{ }` | Additional Java runtimes on the daemon PATH, each as the command `java<name>` running that package's `bin/java` (e.g. `java25` for start commands of instances that need Java 25). `java` stays the default `pkgs.jre_headless`. |
| `modules.mcsmanager.listenAddress` | non-empty string | `"127.0.0.1"` | Management web/daemon bind address. Public deployments may select a gateway-only backend interface; consumer firewall must deny direct non-gateway access. Standalone remains loopback-only. |
| `modules.mcsmanager.tcpPorts` | list of 16 bit unsigned integer; between 0 and 65535 (both inclusive) | `[ ]` | Game TCP ports forwarded independently by the gateway; private applies only to management. Does not open the host firewall or choose game listeners. |
| `modules.mcsmanager.udpPorts` | list of 16 bit unsigned integer; between 0 and 65535 (both inclusive) | `[ ]` | Game UDP ports forwarded independently by the gateway; private applies only to management. Does not open the host firewall or choose game listeners. |
| `modules.mcsmanager.webPort` | 16 bit unsigned integer; between 0 and 65535 (both inclusive) | `23333` | Management web HTTP listener; never opened by this module. |
| `modules.mcsmanager.webUser` | null or non-empty string | `null` | Existing non-root account running the management web service. |
| `modules.public-services.<name>.mcsmanager.backendAddress` | null or non-empty string | `null` | Native game backend address reachable by the gateway; independent of management visibility. |
| `modules.public-services.<name>.mcsmanager.backendUrl` | null or string matching the pattern https?://[^[:space:]]+ | `null` | Management web upstream reachable by the HTTPS gateway. |
| `modules.public-services.<name>.mcsmanager.daemonBackendUrl` | null or string matching the pattern https?://[^[:space:]]+ | `null` | Daemon upstream reachable by the same HTTPS gateway; route /daemon/ without stripping its prefix. |
| `modules.public-services.<name>.mcsmanager.daemonKeyFile` | null or string | `null` | Runtime plaintext daemon authentication key, loaded with systemd credentials. Required unless generateDaemonKey is true. Never supply a Nix path literal or key contents. |
| `modules.public-services.<name>.mcsmanager.daemonPort` | 16 bit unsigned integer; between 0 and 65535 (both inclusive) | `24444` | Daemon HTTP/WebSocket listener under /daemon/; never opened by this module. |
| `modules.public-services.<name>.mcsmanager.daemonUser` | null or non-empty string | `null` | Existing non-root account running the daemon and native game processes; must differ from webUser. |
| `modules.public-services.<name>.mcsmanager.dataDir` | null or string | `null` | Consumer-owned state root; web and daemon state are kept in separate subdirectories. |
| `modules.public-services.<name>.mcsmanager.deploy` | boolean | `true` | Deploy on the owner host when enabled. False explicitly registers an externally managed endpoint without creating local dependencies or units. |
| `modules.public-services.<name>.mcsmanager.enable` | boolean | `false` | Whether to enable MCSManager game management. |
| `modules.public-services.<name>.mcsmanager.generateDaemonKey` | boolean | `false` | Generate dataDir/daemon-key atomically on first startup, privately as root; never replace an existing key. daemonKeyFile must be null or that same path. False uses a consumer-supplied runtime credential. |
| `modules.public-services.<name>.mcsmanager.group` | null or non-empty string | `null` | Existing non-Docker group used by both service accounts (state files remain private to their owner). |
| `modules.public-services.<name>.mcsmanager.host` | null or non-empty string | `null` | Owner's networking.hostName, required when enabled. Every fleet configuration imports the same registry; only this host deploys the service. |
| `modules.public-services.<name>.mcsmanager.initialAdminFile` | null or string | `null` | Optional runtime JSON initial administrator (userName and bcrypt passWord hash); only used when no users exist. Null uses the official initialization UI over the private management route. |
| `modules.public-services.<name>.mcsmanager.javaPackages` | attribute set of package | `{ }` | Additional Java runtimes on the daemon PATH, each as the command `java<name>` running that package's `bin/java` (e.g. `java25` for start commands of instances that need Java 25). `java` stays the default `pkgs.jre_headless`. |
| `modules.public-services.<name>.mcsmanager.listenAddress` | non-empty string | `"127.0.0.1"` | Management web/daemon bind address. Public deployments may select a gateway-only backend interface; consumer firewall must deny direct non-gateway access. Standalone remains loopback-only. |
| `modules.public-services.<name>.mcsmanager.private` | boolean | `true` | Restrict management UI/API and daemon HTTP/WebSocket to private networks. Does not restrict game ports. |
| `modules.public-services.<name>.mcsmanager.privateExtraNetworks` | list of non-empty string | `[ ]` | Additional source ranges admitted to this service's private HTTP gateway routes on top of modules.traefik.privateNetworks; requires private = true. Does not change TCP routes. |
| `modules.public-services.<name>.mcsmanager.tcpPorts` | list of 16 bit unsigned integer; between 0 and 65535 (both inclusive) | `[ ]` | Game TCP ports forwarded independently by the gateway; private applies only to management. Does not open the host firewall or choose game listeners. |
| `modules.public-services.<name>.mcsmanager.udpPorts` | list of 16 bit unsigned integer; between 0 and 65535 (both inclusive) | `[ ]` | Game UDP ports forwarded independently by the gateway; private applies only to management. Does not open the host firewall or choose game listeners. |
| `modules.public-services.<name>.mcsmanager.webPort` | 16 bit unsigned integer; between 0 and 65535 (both inclusive) | `23333` | Management web HTTP listener; never opened by this module. |
| `modules.public-services.<name>.mcsmanager.webUser` | null or non-empty string | `null` | Existing non-root account running the management web service. |

<!-- attos-options:end -->

`absolutePath`は引用符付き絶対文字列で、Nix path literal、store内、colon、改行を拒否します。account/groupは`users.users`・`users.groups`に宣言済みで、UID/GIDが0でないことをassertionで検査します。

関連する標準optionは`systemd.services.{mcsmanager-web,mcsmanager-daemon}`の`path`（listなので利用側の追加はmergeされる）と`serviceConfig`の大半（`User`・`Group`・`ExecStart`・`LoadCredential`・sandbox設定等、`mkDefault`）です。上書き後の`User`/`Group`も非root・非Docker・web/daemon別accountであることを検査します。`InaccessiblePaths`のDocker socketは`mkDefault`ではありません。

## 設定例

```nix
{
  networking.hostName = "gateway"; # hostと一致させる
  users.groups.mcsmanager = { };
  users.users.mcsmanager-web = {
    isSystemUser = true;
    group = "mcsmanager";
  };
  users.users.mcsmanager-daemon = {
    isSystemUser = true;
    group = "mcsmanager";
  };

  modules.public-services."mine.example.org".mcsmanager = {
    enable = true;
    host = "gateway";
    listenAddress = "10.250.0.1";
    backendUrl = "http://10.250.0.1:23333";
    daemonBackendUrl = "http://10.250.0.1:24444";
    backendAddress = "10.250.0.1";
    dataDir = "/var/lib/mcsmanager";
    generateDaemonKey = true;
    webUser = "mcsmanager-web";
    daemonUser = "mcsmanager-daemon";
    group = "mcsmanager";
    tcpPorts = [ 25565 ];
    udpPorts = [ 19132 ];
    javaPackages."25" = pkgs.jdk25_headless; # daemonのPATHに java25
  };
}
```

gateway自身でゲームを動かす場合、server-nixは`tcpPorts`/`udpPorts`を空にし、host firewallでゲームportを直接開けています（[docs/environment.md](https://git.attodao.cc/AttODao/server-nix/src/branch/main/docs/environment.md)）。

## 設定の注意

- 保存先は`${dataDir}`（0711 root:root）、`${dataDir}/web`（0700 `webUser:group`）、`${dataDir}/daemon`（0700 `daemonUser:group`）。各serviceの`ReadWritePaths`は自分のsubdirectoryのみで、ゲームinstanceもdaemon側stateに含まれます。既存stateを保持してください。
- 保存先のdirectoryと、packageの`web/public`・daemon helper（`pty`・`file_zip`・`7z`）へのsymlinkは`systemd.tmpfiles.rules`（`L+`）で作り、各serviceの`ExecStartPre`も最初にroot権限の`systemd-tmpfiles --create --prefix=<dataDir>/<kind>`で再適用します（遅いmountとpackage更新に追従）。
- 続く`ExecStartPre`のGo program `mcsmanager-init`は毎起動時、既存JSONへmergeする形でdaemonの`data/Config/global.json`（`ip`・`port`・`prefix = "/daemon/"`・`key`・`ssl = false`・`updateSourceUrl = ""`）、webの`data/SystemConfig/config.json`（`httpIp`・`httpPort`・`reverseProxyMode`（公開時true）・`reverseProxyHeader = "X-Real-IP"`等）、ローカルdaemon node `data/RemoteServiceConfig/00000000000000000000000000000001.json`を書き換えます。公開時のnodeには`https://<FQDN>:443/daemon/`へのremote mappingを入れます。
- daemon keyは`LoadCredential`で両serviceへ渡し、`[A-Za-z0-9_-]{32,256}`以外なら起動失敗します。`generateDaemonKey = true`では`mcsmanager-key.service`がkey不在時のみ`openssl rand -hex 32`で一時fileから原子的に作成し、既存keyを置換しません。`mcsmanager-init`は失敗時に例外内容を出さず固定messageだけを出力します。
- `initialAdminFile`は`data/User`に`.json`が1つも無い場合だけ使います。`passWord`は`$2a$`/`$2b$`/`$2y$`形式のbcrypt hashに限ります。nullなら公式の初期化UIを使います。
- moduleはfirewallを開けません。`listenAddress`をgateway専用interfaceにする場合、gateway以外からの直接接続は利用側firewallで拒否します。[Traefik](module-traefik)はhost上で動き、`backendUrl`・`daemonBackendUrl`へ直接接続するため、gatewayからの接続をこのaddressで許可します。
- Traefikは管理routerとHost+`PathPrefix(/daemon/)`のdaemon routerを常に`private` middleware付きで生成し、daemon側のprefixを除去しません。ゲームportは`minecraft-<port>`（TCP）/`minecraft-bedrock-<port>`（UDP）entryPointとして`backendAddress`へ転送し、private制限をかけません。複数のmcsmanager recordでport・`backendAddress`が異なる構成は拒否されます。
- daemonのpathには`jre_headless`を含み、`java`はそのJava（nixpkgsの既定、現在21）です。別のJava versionが必要なinstance（Minecraft 26.xはJava 25）は`javaPackages`に`{ "25" = pkgs.jdk25_headless; }`のように追加し、MCSManagerの起動コマンドで`java25 -jar …`のように指定します。名前は`[A-Za-z0-9._+-]+`に限ります。ゲームはdaemonと同じUIDで動くため、ゲームの侵害はdaemon state/keyに及び得ます。
- unitは`Restart = "on-failure"`、`UMask = "0077"`、`ProtectSystem = "strict"`、`ProtectHome = true`、`CapabilityBoundingSet = []`等。webはdaemonの後に起動し`wants`します。
- local配置は各所有hostで1件のみで、単独利用と公開local配置の同時有効化は不可です。

公開recordの`privateExtraNetworks`は管理Webと`/daemon/`の両HTTP経路に同じ追加許可を与えます。game TCP/UDPの公開範囲は変えません（[公開サービスAPI](module-public-services)）。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/mcsmanager/default.nix): 公開option。
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/mcsmanager/nixos.nix): assertion、tmpfiles、key生成unit、web/daemon service。
- [mcsmanager-init](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/mc/mcsmanager-init/main.go): runtime設定・初期管理者の生成。同directoryの`main_test.go`が同梱releaseのsmoke test。
- [packages/by-name/mc/mcsmanager/package.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/mc/mcsmanager/package.nix): release tarball、patch、installCheck。
- [Traefik実装](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/traefik/nixos.nix): 管理/daemon route、ゲームport転送、assertion。
- [公開サービス共通lib](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/public-services/lib.nix): runtime path、local/単独選択。
