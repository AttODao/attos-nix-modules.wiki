# strata

StrataのAMD向けAPI専用Docker containerを、greeterの`Strata (API only)`またはHyprlandなどデスクトップのターミナルの`strata-headless start`から必要な間だけ起動します。

**Scope:** NixOS。ローカル配置時の自動依存は[Docker](module-docker)。HMユーザーは不要ですが、session用の既存accountが必要です。[Greeter](module-greeter)・[Hyprland](module-hyprland)・GPU設定は自動で有効にしません。

## Packageとバージョン

- AMD用の公式imageをtagとdigestで固定します。flavorごとのimage・version・digestは[modules/strata/nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/strata/nixos.nix)を参照してください。runtime latest取得はしません。週次の`update/packages`がregistryのtag一覧を取得し、構成された全flavorの`<version>-<flavor>`が揃う最新の数値版（数字とドットのみ、`sort -V`順）を選びます。全flavorのdigestをmanifest HEADで取得してからtag・digestをまとめて更新し、揃う版がない場合や取得失敗時はfileを変更しません。
- `attopkgs.strata-headless-session { sessionConfig = ...; }`がPython/evdevのVT session・制御CLI・session entryを供給します。consumer設定を受けるbuilderなのでflakeの`packages`出力には入りません。

## 設定項目

公開配置は`modules.public-services."<FQDN>".strata`、localhost単独利用は`modules.strata`です。[公開サービスAPI](module-public-services)の配置条件・singleton制約を共用します。

| option | 型・既定値 | 条件・内容 |
| --- | --- | --- |
| `enable` | bool、false | 機能を有効化。boot時のAPI自動起動ではない |
| `flavor` | null / enum、null | ローカル必須。`rocm-gfx110x` / `rocm-gfx120x` / `rocm-gfx1151`からGPUに合うimageを選ぶ |
| `dataDir` | null / runtime絶対path文字列、null | ローカル必須。containerの`/data`へmountする永続保存先 |
| `models` | 非空list（文字列または`{ family; model; settings; }`）、`[ "IQ3_S" ]` | 1要素1unit。文字列はStrata既定familyの`MODEL`（`FAMILY`は渡さない）。`{ family; model; settings; }`は`FAMILY`も渡し、id `<family>-<model>`がunit名・preset名・`strata-headless start`の選択名になる。`settings`（既定`[]`、例`[ "vram-reserve=2048" ]`）は`STRATA_SET`（`strata launch --set`）として渡し、Strataがpresetへ保存する（ここから消してもdataDirのpresetには残る）。先頭がcountdown時・CLI省略時・wake起動時の既定 |
| `context` | null / 非空文字列、null | `CONTEXT`として渡す。例`"32k"`。nullならStrataに任せる |
| `apiKeyFile` | null / runtime絶対path文字列、null | ローカル必須。root:root 0400の通常fileにAPI keyだけを格納 |
| `user` | null / 非空文字列、null | ローカル必須。sessionとモデルunit操作を許可する既存account |
| `hostname` | hostname文字列、`"localhost"` | 単独利用のみ。表示URLのhostname。bind先は127.0.0.1のまま |
| `host` / `deploy` | null / 文字列、null / bool、true | 公開のみ。enable時は所有OSの`host`が必須。local配置は`enable && deploy && host一致` |
| `backendUrl` | null / 非空文字列、null | 公開enable時必須。`http://<address>:<port>`。所有OSがpublishする先でもある |
| `private` | bool、false | 公開のみ。通常は明示的にtrueを選び、gatewayを制限する |
| `privateExtraNetworks` | 非空文字列のlist、`[]` | 公開のみ。private HTTPの追加許可範囲。非空ならprivate=true必須 |
| `wake.*` | 下記[オンデマンド起動](#オンデマンド起動wake) | 公開のみ。POSTでの起動・WoL・idle停止 |

pathは引用符付き文字列で渡し、Nix path・store内・colon・改行は使いません。`models`の文字列と`family`・`model`は`[A-Za-z0-9][A-Za-z0-9_.-]*`に一致し、id（文字列そのもの、または`<family>-<model>`）を小文字化して`_`・`.`→`-`に置換したunit名が一意である必要があります。presetは`headless-<小文字のid>`です。

remote record・`deploy = false`ではlocalの必須入力・Docker・unit・sessionを作りません。単独利用と同じOSの公開local配置は併用できません。

## 設定例

共有入口をimportし、GPU・ユーザー・greeterの設定を別途用意したOSでの単独利用例です。

```nix
{
  users.users.alice = {
    isNormalUser = true;
    extraGroups = [ "input" ]; # power buttonをevdevで読む場合
  };
  modules.strata = {
    enable = true;
    user = "alice";
    flavor = "rocm-gfx110x";
    dataDir = "/srv/strata";
    apiKeyFile = "/run/secrets/strata-api-key";
    models = [
      "IQ3_S"
      # Qwen4-35B-A3B（FAMILYが必要なfamily）
      # 12GB cardではMTP draft layerの分のVRAMを残す
      { family = "qwen4-35b-a3b"; model = "Compact"; settings = [ "vram-reserve=2048" ]; }
    ];
    context = "32k";
  };
}
```

公開する場合は同じservice入力を次のnamespaceへ移します。gatewayと所有OSで同じregistryを読み込み、[Traefik](module-traefik)・DNS等は別途有効化します。

```nix
modules.public-services."ai.example.org".strata = {
  enable = true;
  host = "ai-host";
  private = true;
  privateExtraNetworks = [ "192.168.50.0/24" ];
  backendUrl = "http://192.168.50.10:8080";
  user = "alice";
  flavor = "rocm-gfx110x";
  dataDir = "/srv/strata";
  apiKeyFile = "/run/secrets/strata-api-key";
};
```

## Session・起動・停止

- greeterで`user`のaccountとして`Strata (API only)`を選びます。Wayland session entryとして登録しますが、実行するのはcompositorでなくVT programです。実際のgreeter/VT接続はconsumerで用意します。
- モデル番号＋Enterで開始し、操作がなければ10秒後に先頭モデルを開始します。unit状態と直近のconsole出力を表示します。
- unit名は`strata-headless-<正規化したid>.service`（例`strata-headless-iq3-s.service`、`{ family = "qwen4-35b-a3b"; model = "Compact"; }`は`strata-headless-qwen4-35b-a3b-compact.service`）。boot時のWantedByはなく、異常終了時の自動restartもありません。同じhostで[attos-jobs](module-attos-jobs)を有効にすると、これらのunitを`modules.attos-jobs.units`へ足し、稼働中のmodelを一覧・停止できます。
- 全モデルunitは互いにConflictsを持ち、旧containerの停止後に次を開始する順序を設定します。container名は共通の`strata-headless`です。
- readinessは認証なしの`/health`を直接pollし、`service = strata`かつ`loaded = true`を確認します。unitのactiveだけではreadyではありません。keyをargvへ渡すupstream Docker healthcheckは無効にします。
- ready後はLinux consoleにblank 1分・powerdown 2分を設定します。実際の画面消灯はdriver/console環境にも依存します。
- **Escを2回、またはpower buttonを2回、5秒以内に同じキーで押すと停止します。** Ctrl-C・Ctrl-Z・Ctrl-\では終了しません。SIGHUP/SIGTERM時もunitを停止します。
- デスクトップのターミナルから`strata-headless start [モデル名|番号]`を使えます。モデル名は構成済みの識別子（大小文字不問）、番号は1始まり、省略時は先頭です。不明な指定は利用可能な一覧付きでエラーになります。他モデルがactiveなら切り替えを表示し、systemdのConflictsで旧containerを停止します。
- startは新しいconsole出力を追い、healthのloadedを確認して`Serving <model> at <endpoint>`を表示して戻ります。既にactiveなら過去logは再表示しません。`--no-wait`は待機しません。Ctrl+Cは待機だけを中断し、起動・稼働は続きます（終了コード130）。VT専用の端末モード・signal設定・画面消灯は行いません。
- `strata-headless status`はactiveなunit/model・状態・`ready=yes|no`とendpointを表示します。readyは照会時点のhealth結果です。
- SSHからも指定accountで`ssh <host> strata-headless stop`を使えます。container停止完了まで待ちます。session側も停止完了を待ってgreeterへ戻ります。containerの停止猶予は120秒、systemdの既定TimeoutStopSecは150秒です。
- polkitはこのaccountと構成済みunitだけに、localかつactiveなsessionからのstart、場所を問わないstopを許可します。greeter sessionだけでなく、デスクトップのターミナルも対象です。polkitはUWSMのapp scopeのようにprocess自身がsession scope外にある場合、uidのdisplay sessionへfallbackしてlocal/activeを判定します。SSHからのstartはこのruleでは許可しません。restart等の権限は追加しません。通常の管理者権限とは別です。

## オンデマンド起動（wake）

`modules.public-services.<FQDN>.strata.wake.enable = true` で、API へ POST が来たときに Strata を起動し、自動で起動した分を無通信が続いたら止める。registry は gateway（Traefik の host）と owner の両方が読むので、両方の構成に同じ値を書く。

| option | 型 | 既定 | 説明 |
| --- | --- | --- | --- |
| `wake.enable` | bool | false | 有効にすると gateway に `strata-wake-gate`、owner に `strata-wake-control` を置き、Traefik の upstream を gate に替える |
| `wake.controlUrl` | `http://<address>:<port>` | null（有効時必須） | owner が bind し gate が呼ぶ操作 API。port は利用側の firewall で gateway だけに絞る |
| `wake.gatewayListen` | `address:port` | `127.0.0.1:8090` | gate の待受。Traefik はここへ転送する |
| `wake.macAddress` | MAC（小文字） | null | owner の NIC。null なら WoL しない |
| `wake.broadcast` | `address:port` | `255.255.255.255:9` | magic packet の宛先 |
| `wake.idleMinutes` | 正の整数 | 30 | gate が起動した unit を止めるまでの無通信時間 |
| `wake.powerOff` | bool | false | gate が WoL で起こした owner だけ、idle 停止の後に電源オフする。local ログイン中は切らず（そのまま起動しておく）、SSH セッション・Docker コンテナ（CI job）・heavy の実行中は次の確認まで延期 |

### 動作

- backend の health が通れば、そのまま転送する（SSE も逐次）。
- 止まっているとき、POST なら control の `/v1/status` を見る。届かなければ WoL を送って最大5分待つ。desktop 使用中（Strata 以外の local・active な wayland/x11 session）なら起動せず 503（`Retry-After: 600`）。止まっていれば先頭モデルを起動し、health が通るまで最大15分リクエストを待たせる。
- GET・HEAD 等では起動せず 503 を返す（`/v1/models` の取得や監視で起こさないため）。
- gate が起動した unit だけを `/var/lib/strata-wake/state.json` に記録し、無通信が `idleMinutes` を超えたとき、または desktop が使われ始めて処理中のリクエストが無いときに停止する。greeter・デスクトップ・Stream Deck で手動起動したものは止めない。
- `POST /_strata-wake/wake`（公開名の同じ route。Strata は起動しない）: owner が止まっていれば WoL で起こし、control に届くまで待って 200 `{"awake":true,"holdUntil":…}` を返す（client が切れても起こす処理は続く）。呼ぶたびに hold を「今から `idleMinutes`」に延ばし、hold 中は gate が起こした owner でも電源オフしない。hold が切れ、gate が起動した unit も無ければ、`powerOff` の規則で電源オフを頼む（SSH セッションが残っていれば延期、local ログインがあれば諦めて起動したまま）。Hermes の Bot Screen（ssh terminal backend）のように、Strata 以外の用途で owner を使う client 向け。GET 等は 405。
- gate の状態: gateway で `curl -s http://127.0.0.1:8090/_strata-wake/status`（`holdUntil` を含む）。control の状態: `strata-wake status --control-url http://<owner>:<port>`。

### 利用側の例（attodesk の firewall）

```nix
networking.firewall.extraCommands = ''
  iptables -A nixos-fw -p tcp -s 192.168.0.100 --dport 8091 -j nixos-fw-accept
'';
```

### WoL の試験

owner を電源オフにして、gateway から `strata-wake wol --mac <MAC> --broadcast <broadcast>:9` を送る。起動しなければ BIOS の ErP（Deep Sleep）をオフ、Wake on LAN／PCIe PME をオンにする。

## 利用側の前提・安全性

- ローカル配置は`x86_64-linux`のみです。選んだAMD imageに合うGPU、`/dev/kfd`・`/dev/dri`、hostの`video`・`render` group、必要なRAM/VRAM/保存容量・download経路をconsumerが用意します。moduleはCPU命令やGPUの適合を検査しません。
- power buttonを使うaccountには**`input` group**等のevdev読み取り権限が必要です。moduleはユーザー・group membershipを作りません。logindによる同時poweroffを避けるpolicyもconsumerの責任です。Hyprland moduleでは通常`HandlePowerKey = "ignore"`ですが、**Incus agent有効時は`"poweroff"`**なので一律にignoreとは扱えません。
- `apiKeyFile`はsymlinkではないroot:root 0400の通常fileを、起動前にprovisionしてください。内容は空白を含まない印字可能ASCIIの非空key（最大8192 bytes、末尾LFは1つだけ可）。長くランダムなkeyを使います。秘密をNix式やstoreへ入れません。
- keyは起動時に読み、root専用runtime subdirectoryの0600 environment fileへ書きます。sessionにはkeyを渡しません。rotation後は再起動が必要です。秘密provisionerへの依存は必要に応じて標準`systemd.services.<unit>`で追加します。
- `dataDir`は`RequiresMountsFor`でmountを待ち、`/data`へread-writeで渡します。models・prepared packs・tuning・state等の永続データを置く先です。共有側は`user`:primary group、0750のdirectoryを作り、各モデルの起動前に`dataDir`内（同一filesystemのみ）で所有者が`user`:primary groupでないfileをchownします（以前のroot実行で作られたfileの引き継ぎ）。containerが`/data/state`に書くAPI keyの控えも`user`から読めます。
- containerは`--user <user>:<primary group>`と`video`・`render` groupで動かします。デスクトップ起動中はcompositorやアプリとVRAMを共有するため、空き容量に注意します。デスクトップのVRAM使用を避ける場合はログアウトし、greeterのAPI専用sessionを使います。
- 単独時は127.0.0.1:8080、公開時はbackendUrlのaddress/portへcontainerの8080をpublishします。**Dockerのport publishはNixOS host firewallを迂回します。** gatewayのprivate allowlistはbackendへの直接接続を保護しません。到達性を別途制限し、API keyを必ず使います。
- console出力はjournalとroot:primary-group 0640の`/run/<unit名から.serviceを除いた名前>/console.log`へ残ります。0750のruntime directoryは停止後も保持し、そのモデルの次回開始でlogを切り詰めます。稼働中のrotationはありません。primary groupの他accountにもlogが読めることを考慮します。

## 制約・未検証事項

この設定の評価は実機動作の保証ではありません。GPU推論・VRAM解放・初回download、greeterからのVT起動、デスクトップのターミナルからの起動（UWSM app scopeを含む）、polkitのlocal/active判定、evdevのpower button、logindとの共存、console blankingは対象ホストで確認してください。upstreamのモデル・CPU/GPU要件や準備時間を、このmoduleの型検査で保証することはできません。

## option一覧

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.public-services.<name>.strata.apiKeyFile` | null or string | `null` | Runtime root:root 0400 file containing only the API key; required locally. |
| `modules.public-services.<name>.strata.backendUrl` | null or non-empty string | `null` | HTTP upstream reachable by the gateway, with an explicit port (for example http://10.250.0.2:3000); required when enabled. The owner publishes the service on this address and port. |
| `modules.public-services.<name>.strata.context` | null or non-empty string | `null` | CONTEXT passed to Strata, such as 32k; null lets Strata choose. |
| `modules.public-services.<name>.strata.dataDir` | null or string | `null` | Persistent /data volume (models, prepared packs, tuning and state). |
| `modules.public-services.<name>.strata.deploy` | boolean | `true` | Deploy on the owner host when enabled. False explicitly registers an externally managed endpoint without creating local dependencies or units. |
| `modules.public-services.<name>.strata.enable` | boolean | `false` | Whether to enable Strata on-demand AMD LLM API. |
| `modules.public-services.<name>.strata.flavor` | null or one of "rocm-gfx110x", "rocm-gfx120x", "rocm-gfx1151" | `null` | AMD image flavor matching the GPU; required for local deployment. |
| `modules.public-services.<name>.strata.host` | null or non-empty string | `null` | Owner's networking.hostName, required when enabled. Every fleet configuration imports the same registry; only this host deploys the service. |
| `modules.public-services.<name>.strata.models` | list of (string matching the pattern [A-Za-z0-9][A-Za-z0-9_.-]* or (submodule)) | `[ "IQ3_S" ]` | Models offered by the session, one unit each; the first is the default (the session starts it after ten seconds, the wake gateway starts it). A string is a MODEL of Strata's default family (no FAMILY is passed; unit `strata-headless-<model>`). `{ family; model; settings; }` also passes FAMILY (and STRATA_SET); its id `<family>-<model>` names the unit, the preset and the choice in `strata-headless start`.  |
| `modules.public-services.<name>.strata.private` | boolean | `false` | Restrict this service's gateway HTTP/TCP routes to the configured private networks. The hostname is excluded from public CNAMEs only when every enabled service on it is private. |
| `modules.public-services.<name>.strata.privateExtraNetworks` | list of non-empty string | `[ ]` | Additional source ranges admitted to this service's private HTTP gateway routes on top of modules.traefik.privateNetworks; requires private = true. Does not change TCP routes. |
| `modules.public-services.<name>.strata.user` | null or non-empty string | `null` | Existing consumer-owned account that owns dataDir, runs the containers and may start/stop the model units from its local session (the Strata greeter session); required when deployed locally. |
| `modules.public-services.<name>.strata.wake.broadcast` | non-empty string | `"255.255.255.255:9"` | Broadcast address:port for the magic packet. |
| `modules.public-services.<name>.strata.wake.controlUrl` | null or non-empty string | `null` | http://address:port of the owner's control API; the owner binds it and the gateway calls it. Required when wake is enabled. The consumer restricts the port to the gateway in its firewall. |
| `modules.public-services.<name>.strata.wake.enable` | boolean | `false` | Whether to enable on-demand start: the gateway wakes the owner (Wake-on-LAN), starts Strata for POST requests and stops what it started after idleness. |
| `modules.public-services.<name>.strata.wake.gatewayListen` | non-empty string | `"127.0.0.1:8090"` | address:port of the gateway-side proxy that Traefik routes to instead of backendUrl. |
| `modules.public-services.<name>.strata.wake.idleMinutes` | positive integer, meaning &gt;0 | `30` | Stop a Strata unit that the gateway started after this many minutes without requests. |
| `modules.public-services.<name>.strata.wake.macAddress` | null or string matching the pattern ([0-9a-f]{2}:){5}[0-9a-f]{2} | `null` | Owner NIC MAC for Wake-on-LAN; null disables waking. |
| `modules.public-services.<name>.strata.wake.powerOff` | boolean | `false` | Whether to enable powering the owner off after an idle stop when the gateway had woken it with Wake-on-LAN; the owner refuses while a local login exists (then stays on), and postpones while an SSH session, a Docker container (CI job) or a heavy job runs. |
| `modules.strata.apiKeyFile` | null or string | `null` | Runtime root:root 0400 file containing only the API key; required locally. |
| `modules.strata.context` | null or non-empty string | `null` | CONTEXT passed to Strata, such as 32k; null lets Strata choose. |
| `modules.strata.dataDir` | null or string | `null` | Persistent /data volume (models, prepared packs, tuning and state). |
| `modules.strata.enable` | boolean | `false` | Whether to enable Strata on-demand AMD LLM API. |
| `modules.strata.flavor` | null or one of "rocm-gfx110x", "rocm-gfx120x", "rocm-gfx1151" | `null` | AMD image flavor matching the GPU; required for local deployment. |
| `modules.strata.hostname` | string matching the pattern [a-zA-Z0-9]([a-zA-Z0-9.-]*[a-zA-Z0-9])? | `"localhost"` | Hostname advertised by the standalone service; does not register DNS or a proxy route. |
| `modules.strata.models` | list of (string matching the pattern [A-Za-z0-9][A-Za-z0-9_.-]* or (submodule)) | `[ "IQ3_S" ]` | Models offered by the session, one unit each; the first is the default (the session starts it after ten seconds, the wake gateway starts it). A string is a MODEL of Strata's default family (no FAMILY is passed; unit `strata-headless-<model>`). `{ family; model; settings; }` also passes FAMILY (and STRATA_SET); its id `<family>-<model>` names the unit, the preset and the choice in `strata-headless start`.  |
| `modules.strata.user` | null or non-empty string | `null` | Existing consumer-owned account that owns dataDir, runs the containers and may start/stop the model units from its local session (the Strata greeter session); required when deployed locally. |
| `modules.strata.wake.broadcast` | non-empty string | `"255.255.255.255:9"` | Broadcast address:port for the magic packet. |
| `modules.strata.wake.controlUrl` | null or non-empty string | `null` | http://address:port of the owner's control API; the owner binds it and the gateway calls it. Required when wake is enabled. The consumer restricts the port to the gateway in its firewall. |
| `modules.strata.wake.enable` | boolean | `false` | Whether to enable on-demand start: the gateway wakes the owner (Wake-on-LAN), starts Strata for POST requests and stops what it started after idleness. |
| `modules.strata.wake.gatewayListen` | non-empty string | `"127.0.0.1:8090"` | address:port of the gateway-side proxy that Traefik routes to instead of backendUrl. |
| `modules.strata.wake.idleMinutes` | positive integer, meaning &gt;0 | `30` | Stop a Strata unit that the gateway started after this many minutes without requests. |
| `modules.strata.wake.macAddress` | null or string matching the pattern ([0-9a-f]{2}:){5}[0-9a-f]{2} | `null` | Owner NIC MAC for Wake-on-LAN; null disables waking. |
| `modules.strata.wake.powerOff` | boolean | `false` | Whether to enable powering the owner off after an idle stop when the gateway had woken it with Wake-on-LAN; the owner refuses while a local login exists (then stays on), and postpones while an SSH session, a Docker container (CI job) or a heavy job runs. |

<!-- attos-options:end -->

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/strata/default.nix): schema・Docker依存。
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/strata/nixos.nix): モデルunit・image・mount・polkit。
- [lib.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/strata/lib.nix): `models`の1要素からfamily・model・id・unit名を導く（nixos.nix・catalog.nixが共用）。
- [session.py](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/strata/session.py) / [prepare.py](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/strata/prepare.py): VT session・デスクトップからのstart/health待機・status/stop CLI・secret検査。
- [package.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/st/strata-headless-session/package.nix): session builder。
- [gateway.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/strata/gateway.nix): gatewayの`strata-wake-gate`。ownerの`strata-wake-control`とpolkitは`nixos.nix`。
- [strata-wake](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/st/strata-wake/main.go): gate・control・WoLのGo program。
