# hermes

単独利用は `modules.hermes.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gatewayを不要にします（localhost既定: 9119）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN連携説明は公開record経由の場合です。

Hermes Agentの公式gatewayとdashboard（Chat/PTYを含むAgent全体）を、upstreamのNixOS module（`services.hermes-agent`）でnative systemd serviceとして配置するNixOS専用moduleです。Home Manager設定はありません。両unitは`sandbox = true`（既定）で既定拒否のsandboxで動き、Hermesが読み書きできるhost pathは`dataDir`だけです。追加の閲覧専用pathは`readOnlyPaths`へ明示します。Hermesはsudo・Nixの`trusted-users`を持たず、`nix shell`とdevenvで作業用の環境を自分で組みます。dashboardは内蔵password認証を前提とし、公開recordは常にprivateです。`.env`・credential・履歴はmoduleが生成・管理しません。

## Packageとバージョン

| 対象 | sourceの既定値 | 固定状況 |
| --- | --- | --- |
| Hermes Agent・NixOS module | 共有flakeの`hermes-agent` input（release tagは`flake.nix`を参照） | revisionは`flake.lock`を参照。upstreamのPython環境・nixpkgsはupstreamのlockに従う（followsしない） |
| nix・devenv・nodejs・ripgrep・ffmpeg-headless（Hermesの`PATH`） | 利用ホストのnixpkgs | 利用側のlockに従う |
| cua-driver（`botDesktop`時） | `attopkgs.cua-driver`（upstreamのprebuilt Linux binary） | version・hashは共有repoの`packages/by-name/cu/cua-driver/package.nix`を参照。HermesのPM lockのpinと揃える |
| TigerVNC・Xfce core・X11 tool・at-spi・DejaVu／Noto CJK font（`botDesktop`時） | 利用ホストのnixpkgs | 利用側のlockに従う |
| VirtualGL（`botDesktop`時） | `attopkgs.virtualgl` | 共有repoの`packages/by-name/vi/virtualgl/package.nix`を参照 |

更新は共有repoの`flake.nix`でinputのtagを書き換えてから、`nix flake update hermes-agent`でlockを更新します。[Hermes Desktop](module-hermes-desktop)も同じinputを使います。

## 設定項目

ローカル配備は`enable && deploy && host == networking.hostName`のときだけです。別hostの登録や`deploy = false`では保存先を要求しません。

公開時は`modules.public-services."<FQDN>".hermes`内に指定します。単独利用の`modules.hermes`には`host`・`deploy`・`private`・`backendUrl`がなく、代わりに`hostname`（既定`"localhost"`）がありますが、このmoduleの設定生成では使いません。

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.hermes.apiServerBackendUrl` | null or non-empty string | `null` | Optional HTTP upstream of the gateway's OpenAI-compatible API server (API_SERVER_*, default port 8642) reachable by the gateway. When set, the same hostname routes /api-server/ to it with the prefix stripped, behind the same private allowlist, for mobile clients that need the dashboard and the API server on one origin. Does not enable or bind the API server. |
| `modules.hermes.botDesktop` | boolean | `false` | Whether to enable Hermes Bot Screen (TigerVNC Xvnc + Xfce core, streamed to Hermes Desktop) and the computer_use driver (cua-driver) for the gateway, dashboard backend and SSH/Desktop sessions; requires sandbox = false. |
| `modules.hermes.dataDir` | null or string | `null` | Writable state directory (HOME): HERMES_HOME is &lt;dataDir&gt;/.hermes and the workspace &lt;dataDir&gt;/workspace. The only writable host path; additional read-only paths require explicit readOnlyPaths. |
| `modules.hermes.enable` | boolean | `false` | Whether to enable Hermes Agent gateway and dashboard as sandboxed native services. |
| `modules.hermes.group` | non-empty string | `"hermes"` | Existing consumer-owned group running Hermes and owning dataDir. |
| `modules.hermes.hostname` | string matching the pattern [a-zA-Z0-9]([a-zA-Z0-9.-]*[a-zA-Z0-9])? | `"localhost"` | Hostname advertised by the standalone service; does not register DNS or a proxy route. |
| `modules.hermes.readOnlyPaths` | list of string | `[ ]` | Explicit read-only host paths visible in both default-deny sandboxes; absent paths are ignored. Does not grant write access or bypass Unix permissions. Do not expose credentials or management sockets. |
| `modules.hermes.sandbox` | boolean | `true` | Run both units in the default-deny filesystem sandbox. Set false only when the whole OS is a dedicated trust boundary for Hermes (for example its own container): the units then see the whole filesystem, the hermes CLI is installed system-wide, and HERMES_HOME, HERMES_MANAGED and HERMES_MANAGED_DIR are exported to every PAM session so login shells and Hermes Desktop SSH connections (which start `hermes serve` over SSH) share the gateway's state and managed scope. This also disables upstream NoNewPrivileges, ProtectSystem and PrivateTmp so tools can use consumer-granted sudo and write across the system, with /tmp shared with SSH sessions. readOnlyPaths must then stay empty. |
| `modules.hermes.user` | non-empty string | `"hermes"` | Existing consumer-owned account running Hermes and owning dataDir. |
| `modules.public-services.<name>.hermes.apiServerBackendUrl` | null or non-empty string | `null` | Optional HTTP upstream of the gateway's OpenAI-compatible API server (API_SERVER_*, default port 8642) reachable by the gateway. When set, the same hostname routes /api-server/ to it with the prefix stripped, behind the same private allowlist, for mobile clients that need the dashboard and the API server on one origin. Does not enable or bind the API server. |
| `modules.public-services.<name>.hermes.backendUrl` | null or non-empty string | `null` | HTTP upstream of the dashboard reachable by the gateway; required for every enabled record. |
| `modules.public-services.<name>.hermes.botDesktop` | boolean | `false` | Whether to enable Hermes Bot Screen (TigerVNC Xvnc + Xfce core, streamed to Hermes Desktop) and the computer_use driver (cua-driver) for the gateway, dashboard backend and SSH/Desktop sessions; requires sandbox = false. |
| `modules.public-services.<name>.hermes.dataDir` | null or string | `null` | Writable state directory (HOME): HERMES_HOME is &lt;dataDir&gt;/.hermes and the workspace &lt;dataDir&gt;/workspace. The only writable host path; additional read-only paths require explicit readOnlyPaths. |
| `modules.public-services.<name>.hermes.deploy` | boolean | `true` | Deploy on the owner host when enabled. False explicitly registers an externally managed endpoint without creating local dependencies or units. |
| `modules.public-services.<name>.hermes.enable` | boolean | `false` | Whether to enable Hermes Agent gateway and dashboard as sandboxed native services. |
| `modules.public-services.<name>.hermes.group` | non-empty string | `"hermes"` | Existing consumer-owned group running Hermes and owning dataDir. |
| `modules.public-services.<name>.hermes.host` | null or non-empty string | `null` | Owner's networking.hostName, required when enabled. Every fleet configuration imports the same registry; only this host deploys the service. |
| `modules.public-services.<name>.hermes.private` | boolean | `true` | Keep this management dashboard out of public CNAMEs and behind the gateway's private-network allowlist. |
| `modules.public-services.<name>.hermes.privateExtraNetworks` | list of non-empty string | `[ ]` | Additional source ranges admitted to this service's private HTTP gateway routes on top of modules.traefik.privateNetworks; requires private = true. Does not change TCP routes. |
| `modules.public-services.<name>.hermes.readOnlyPaths` | list of string | `[ ]` | Explicit read-only host paths visible in both default-deny sandboxes; absent paths are ignored. Does not grant write access or bypass Unix permissions. Do not expose credentials or management sockets. |
| `modules.public-services.<name>.hermes.sandbox` | boolean | `true` | Run both units in the default-deny filesystem sandbox. Set false only when the whole OS is a dedicated trust boundary for Hermes (for example its own container): the units then see the whole filesystem, the hermes CLI is installed system-wide, and HERMES_HOME, HERMES_MANAGED and HERMES_MANAGED_DIR are exported to every PAM session so login shells and Hermes Desktop SSH connections (which start `hermes serve` over SSH) share the gateway's state and managed scope. This also disables upstream NoNewPrivileges, ProtectSystem and PrivateTmp so tools can use consumer-granted sudo and write across the system, with /tmp shared with SSH sessions. readOnlyPaths must then stay empty. |
| `modules.public-services.<name>.hermes.user` | non-empty string | `"hermes"` | Existing consumer-owned account running Hermes and owning dataDir. |

<!-- attos-options:end -->

`absolutePath`は引用符付き絶対文字列で、Nix path literal、store内、colon、改行を拒否します。

`dataDir`の配置（upstreamのlayout）:

| path | 内容 |
| --- | --- |
| `<dataDir>` | HOME（`~/.nix-profile`、cacheなど） |
| `<dataDir>/.hermes` | `HERMES_HOME`（`config.yaml`、`.env`、`auth.json`、`state.db`、memory・skills・cron・sessions・logs等） |
| `<dataDir>/workspace` | 作業directory（`terminal.cwd`）。devenvのprojectを置く |

関連する標準optionは`services.hermes-agent.*`（`backend.host`・`backend.port`・`backend.waitFor`・`extraPackages`・`settings`等）と`systemd.services.{hermes-agent,hermes-backend}`です。moduleは`enable`・`createUser = false`・`user`/`group`・`stateDir = dataDir`・native modeでは`extraArgs`の先頭に`run --replace`（gatewayは`hermes gateway run --replace`で起動します。Hermesのclient（Kanban worker・cron・chat）はupstreamのunit名`hermes-gateway.service`しか探さず、gatewayの再起動中にunit外のidle終了付きgatewayを自動起動するので、unitがそれを引き継ぎます。利用側の`extraArgs`はこの後ろに付きます）・`extraPackages = [ nix devenv nodejs ripgrep ffmpeg-headless ]`（後の3つはupstreamの実行時toolで、terminalの`bash -l`がpackage wrapperのPATHを外すため）を設定し、`backend.mode`（既定`"dashboard"`）と`backend.host`（既定は単独時`127.0.0.1`、公開時`0.0.0.0`）は`lib.mkDefault`です。

## 設定例

```nix
{
  networking.hostName = "server"; # hostと一致させる
  users.groups.hermes.gid = 1100;
  users.users.hermes = {
    isSystemUser = true;
    uid = 1100;
    group = "hermes";
    home = "/srv/hermes";
  };
  # dashboardはgatewayから届くaddressだけで待ち受ける。
  services.hermes-agent.backend = {
    host = "10.0.0.2";
    waitFor = "interface";
    interfaceName = "eth0";
  };

  modules.public-services."hermes.example.org".hermes = {
    enable = true;
    host = "server";
    backendUrl = "http://10.0.0.2:9119";
    dataDir = "/srv/hermes";
  };
}
```

HTTPS公開には別途[Traefik](module-traefik)の`privateNetworks`等が必要です（[公開サービス](module-public-services)）。gatewayから9119番への到達はfirewallで許可します。

## Sandbox

`sandbox = true`（既定）の場合、両unit（`hermes-agent`、`hermes-backend`）に同じ設定を掛けます。Hermesがterminalで起動するprocess、devenvの`devenv up`もunit内で動くため同じ制限を受けます。

- `/mnt` `/media` `/srv` `/opt` `/var` `/run`をread-onlyのtmpfsで空にし、`ProtectHome = "tmpfs"`で`/home` `/root`を空にしたうえで、`dataDir`だけをbindします。これらの下に他サービスのデータが増えても、Hermesからは見えません。
- read-onlyで戻すのは、`bash -l`がPATHを組むための`/run/current-system`、glibcが`/var/run/nscd`で探すnscdのsocket、systemd-resolvedの`/run/systemd/resolve`（`/etc/resolv.conf`のlink先。Goなどnscdを使わないresolver用）に加え、`readOnlyPaths`を`-<path>`でbindします（[host-report](module-host-report)のJSON等）。既定は空で、書き込みを許しません。`/etc`・`/nix`はread-onlyで見えます（秘密を置かない前提）。`/boot`は不可視。
- `ProtectSystem=strict`、`NoNewPrivileges`、`CapabilityBoundingSet=`（capabilityなし）、`PrivateTmp`、`PrivateDevices`、`ProtectProc=invisible`（他processを見せない）、`ProtectKernel*`、`ProtectControlGroups`、`ProtectClock`、`ProtectHostname`、`RestrictSUIDSGID`、`RestrictAddressFamilies`（unix・inet・netlink）。
- `users.users.<user>.linger`は禁止です（assertion）。upstreamはlinger時、cronのworkerをuser managerの`systemd-run --user --scope`で起動し、そのworkerはsandboxの外で動くためです。無効時cronはgatewayのprocess内で動きます（gatewayの再起動で実行中のjobは中断）。
- 宛先の制限はmoduleでは行いません。host固有のaddressになるため、利用側のfirewallで、Hermesのuidとnixのbuilder（FODはhostのnetworkを使う）から、private network・localhostへの新規接続を拒否してください。
- 外部moduleがunitへ追加のbindをする場合、`/opt`等の空にしたtree内へread-onlyでbindできます（例: [hermes-share-knowledges](https://git.attodao.cc/AttODao/hermes-share-knowledges)の`/opt/hsk`）。

### 専用OSでsandboxを無効にする

`sandbox = false`はOS全体がHermes専用の信頼境界（専用container等）の場合だけ選びます。両unitから全filesystemが見えるため、`readOnlyPaths`は空必須です。linger禁止のassertionは適用しません。両unitでupstreamの`NoNewPrivileges`・`ProtectSystem`・`PrivateTmp`も無効にし、gatewayの子として動くagentのtoolが利用側で許可されたsudo・system全体への書込みを使えるようにします。`/tmp`はSSH sessionと共有します。sudo権限そのものはこのmoduleでは付与せず、consumerが管理します。

```nix
modules.hermes = {
  enable = true;
  dataDir = "/var/lib/hermes";
  sandbox = false;
};
```

Hermes CLIとpython3をsystem-wideに導入します。全PAM sessionに`HERMES_HOME = "<dataDir>/.hermes"`、`HERMES_MANAGED = "false"`、両unitと同じstore pathの`HERMES_MANAGED_DIR`をexportします。upstreamの`environment.variables.HERMES_HOME`とも同じ値です。login shellとHermes DesktopのSSH接続（remoteで`hermes serve`を起動）はgatewayと同じstate・managed scopeを使います。SSH鍵・ログイン権限・shell・OS全体の保護はconsumerが管理します。

## Bot Screenとcomputer_use（botDesktop）

`botDesktop = true`は、Hermes公式のBot Screen（TigerVNCのXvnc + Xfce core。Hermes Desktopの「Open Screen」へ配信）と、computer_use toolのdriver（cua-driver）を使える環境を入れます。`sandbox = false`が必須です（既定拒否のsandboxは`/tmp/.X11-unix`などdesktopの資源を隠し、X11 socketをsession間で共有できないため）。

- TigerVNC、xfwm4・xfce4-panel・xfdesktop・xfce4-settings・xfce4-terminal、dbus、xauth・xdpyinfo・setxkbmap・xprop・xsetroot・xset、at-spi2-core、cua-driver、VirtualGLを、両unitのPATH（`services.hermes-agent.extraPackages`）とsystemPackagesへ入れます。packageのlistとfontは[bot-screen-host](module-bot-screen-host)が持ち、`botDesktop`はそれを有効にします。Bot Screenのlauncherはgatewayからも、Hermes DesktopのSSH sessionからも起動するためです。DejaVuと、日本語localeのXfce・appが豆腐にならないようNoto CJK（Sans）のfontも入れます。
- 両unitと全PAM sessionに`HERMES_CUA_DRIVER_CMD`（cua-driverのNix store上の絶対path）を渡し、Hermesのpackage managerが`~/.cua-driver`へ独自にinstall・repairするのを避けます。
- computer_use toolsetの有効化と`bot_desktop.*`の設定はmoduleでは行いません。運用者が`hermes config set`でNixの外で管理します。
- GPUでの描画のdevice・権限はhost固有なので、利用側が用意します。VirtualGLは共有repoの`attopkgs.virtualgl`を使えます（nixpkgsより新しいreleaseで、EGL back endでのMinecraft: Java Editionの描画不具合を直したもの。versionは`packages/by-name/vi/virtualgl/package.nix`を参照）。

```nix
modules.hermes = {
  enable = true;
  dataDir = "/var/lib/hermes";
  sandbox = false;
  botDesktop = true;
};
```

## 作業環境（nix・devenv）

- Hermesはuntrusted userとしてnix daemonを使います。`nix shell nixpkgs#<pkg>`で一時的にtoolを使い、繰り返す作業は`<dataDir>/workspace/<project>`に`devenv init`で`devenv.nix`・`devenv.yaml`・`devenv.lock`を作り、`devenv shell -- <cmd>`・`devenv tasks run`・`devenv up`で使います。
- `trusted-users`へは入れません（root相当）。devenvのbinary cache（`devenv.cachix.org`）を使う場合は、利用側が`nix.settings`でsubstituterとして追加します。追加しなくても動きますが、buildが増えます。
- `nix profile`の常用toolは`~/.nix-profile`に入り、`bash -l`のPATHに含まれます。
- Docker（terminalのdocker backend）は使えません。Docker socketはroot相当のため渡しません。

## 設定の注意

- upstreamはactivation時に`<dataDir>`・`.hermes`・`workspace`等を作成してHermesのaccount/groupへchownし（setgid 2770）、`config.yaml`へNixの`settings`（既定は`terminal.cwd`のみ）をdeep mergeし、`.managed`を置きます。他のkey・`.env`・認証・履歴は変更しません。
- `.managed`（upstreamの`HERMES_MANAGED`）はconfig.yamlの全keyの変更を拒否します。moduleは両unitで`HERMES_MANAGED=false`にし、Nixが書くkey（`terminal.cwd`と`services.hermes-agent.settings`）だけをHermesのmanaged scope（`HERMES_MANAGED_DIR`、Nix storeの`config.yaml`）で固定します。Hermesは他のkeyを`hermes config set`で変更でき、固定keyの変更は拒否されます。sandbox有効時のunit外のshell（`sudo -u hermes hermes ...`）は`.managed`を読むため、全keyが変更不可のままです。sandbox無効時のPAM sessionは上記のmanaged scopeを共有します。
- unit内のHermesは非managedとして動くため、自分で作るfileを0600、directoryを0700にします（managed時はgroup可読）。`hermes update`はNixのinstallとして引き続き拒否されます。
- provider/model、内蔵password認証（`.env`の`HERMES_DASHBOARD_BASIC_AUTH_*`）、`dashboard.public_url`・`dashboard.trusted_proxies`は運用者がruntimeでbootstrapします。非loopback bindでは認証が必須です。dashboardはHost headerを検査し、bind addressと`dashboard.public_url`のhostnameだけを受け付けます。`trusted_proxies`はgatewayの送信元IPだけにします。
- `apiServerBackendUrl`を指定すると、[Traefik](module-traefik)が同じhostnameの`/api-server/`をprefixを外してAPI serverへ転送し、dashboardと同じprivate allowlist（`privateExtraNetworks`を含む）を付けます。dashboardとAPI serverを1つのoriginで使うmobile client向けです。API serverの有効化・bind・key（`.env`の`API_SERVER_*`、`platforms.api_server`）はruntimeの設定で、このoptionは行いません。gatewayから8642番への到達はfirewallで許可します。
- `<dataDir>`全体がmutable stateです。backupでは`state.db`等のSQLiteを停止中または整合性のある方法で保存します。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/hermes/default.nix): 公開option、private・lingerのassertion（backendUrl必須は[公開サービスAPI](module-public-services)のassertion）。
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/hermes/nixos.nix): `services.hermes-agent`の設定、両unitのsandbox、`botDesktop`のpackage・環境変数・assertion。
- [cua-driver/package.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/cu/cua-driver/package.nix): cua-driverのprebuilt binaryの取得・autoPatchelf・install check。
- [traefik/nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/traefik/nixos.nix): `/api-server/`のrouter・service・`api-server-strip` middleware。
- [公開サービス共通lib](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/public-services/lib.nix): runtime path、local/単独選択。
- upstream: `hermes-agent` inputの`nix/nixosModules.nix`（採用tag・revisionは共有repoの`flake.nix`・`flake.lock`を参照）。
