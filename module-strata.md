# strata

StrataのAMD向けDocker APIを、greeterの`Strata (API only)`から必要な間だけ起動します。GUIアプリではありません。[Strata Desktop](module-strata-desktop)とは独立です。

**Scope:** NixOS。ローカル配置時の自動依存は[Docker](module-docker)。HMユーザーは不要ですが、session用の既存accountが必要です。[Greeter](module-greeter)・[Hyprland](module-hyprland)・GPU設定は自動で有効にしません。

## Packageとバージョン

- AMD用の公式imageをtagとdigestで固定します。flavorごとのimage・version・digestは[modules/strata/nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/strata/nixos.nix)を参照してください。runtime latest取得はしません。週次の`update/packages`が、[Strata Desktop](module-strata-desktop)と同じ版のtag・digestへ一緒に更新します（全flavorが公開されるまでは両方据え置き）。
- `attopkgs.strata-headless-session { sessionConfig = ...; }`がPython/evdevのVT session・制御CLI・session entryを供給します。consumer設定を受けるbuilderなのでflakeの`packages`出力には入りません。

## 設定項目

公開配置は`modules.public-services."<FQDN>".strata`、localhost単独利用は`modules.strata`です。[公開サービスAPI](module-public-services)の配置条件・singleton制約を共用します。

| option | 型・既定値 | 条件・内容 |
| --- | --- | --- |
| `enable` | bool、false | 機能を有効化。boot時のAPI自動起動ではない |
| `flavor` | null / enum、null | ローカル必須。`rocm-gfx110x` / `rocm-gfx120x` / `rocm-gfx1151`からGPUに合うimageを選ぶ |
| `dataDir` | null / runtime絶対path文字列、null | ローカル必須。containerの`/data`へmountする永続保存先 |
| `models` | 非空の文字列list、`[ "IQ3_S" ]` | Strataの`MODEL`識別子。先頭がcountdown時の既定 |
| `context` | null / 非空文字列、null | `CONTEXT`として渡す。例`"32k"`。nullならStrataに任せる |
| `apiKeyFile` | null / runtime絶対path文字列、null | ローカル必須。root:root 0400の通常fileにAPI keyだけを格納 |
| `user` | null / 非空文字列、null | ローカル必須。sessionとモデルunit操作を許可する既存account |
| `hostname` | hostname文字列、`"localhost"` | 単独利用のみ。表示URLのhostname。bind先は127.0.0.1のまま |
| `host` / `deploy` | null / 文字列、null / bool、true | 公開のみ。enable時は所有OSの`host`が必須。local配置は`enable && deploy && host一致` |
| `backendUrl` | null / 非空文字列、null | 公開enable時必須。`http://<address>:<port>`。所有OSがpublishする先でもある |
| `private` | bool、false | 公開のみ。通常は明示的にtrueを選び、gatewayを制限する |
| `privateExtraNetworks` | 非空文字列のlist、`[]` | 公開のみ。private HTTPの追加許可範囲。非空ならprivate=true必須 |

pathは引用符付き文字列で渡し、Nix path・store内・colon・改行は使いません。`models`の各識別子は`[A-Za-z0-9][A-Za-z0-9_.-]*`に一致し、小文字化と`_`・`.`→`-`の置換後のunit名が一意である必要があります。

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
    models = [ "IQ3_S" "IQ3_XXS" "Q2_0" ];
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
- unit名は`strata-headless-<正規化したmodel>.service`（例`strata-headless-iq3-s.service`）。boot時のWantedByはなく、異常終了時の自動restartもありません。
- 全モデルunitは互いにConflictsを持ち、旧containerの停止後に次を開始する順序を設定します。container名は共通の`strata-headless`です。
- readinessは認証なしの`/health`を直接pollし、`service = strata`かつ`loaded = true`を確認します。unitのactiveだけではreadyではありません。keyをargvへ渡すupstream Docker healthcheckは無効にします。
- ready後はLinux consoleにblank 1分・powerdown 2分を設定します。実際の画面消灯はdriver/console環境にも依存します。
- **Escを2回、またはpower buttonを2回、5秒以内に同じキーで押すと停止します。** Ctrl-C・Ctrl-Z・Ctrl-\では終了しません。SIGHUP/SIGTERM時もunitを停止します。
- `strata-headless status`はactiveなunit/modelとendpointを表示します。readyの保証ではありません。
- SSHからも指定accountで`ssh <host> strata-headless stop`を使えます。container停止完了まで待ちます。session側も停止完了を待ってgreeterへ戻ります。containerの停止猶予は120秒、systemdの既定TimeoutStopSecは150秒です。
- polkitはこのaccountと構成済みunitだけに、localかつactiveなsessionからのstart、場所を問わないstopを許可します。restart等の権限は追加しません。通常の管理者権限とは別です。

## 利用側の前提・安全性

- ローカル配置は`x86_64-linux`のみです。選んだAMD imageに合うGPU、`/dev/kfd`・`/dev/dri`、hostの`video`・`render` group、必要なRAM/VRAM/保存容量・download経路をconsumerが用意します。moduleはCPU命令やGPUの適合を検査しません。
- power buttonを使うaccountには**`input` group**等のevdev読み取り権限が必要です。moduleはユーザー・group membershipを作りません。logindによる同時poweroffを避けるpolicyもconsumerの責任です。Hyprland moduleでは通常`HandlePowerKey = "ignore"`ですが、**Incus agent有効時は`"poweroff"`**なので一律にignoreとは扱えません。
- `apiKeyFile`はsymlinkではないroot:root 0400の通常fileを、起動前にprovisionしてください。内容は空白を含まない印字可能ASCIIの非空key（最大8192 bytes、末尾LFは1つだけ可）。長くランダムなkeyを使います。秘密をNix式やstoreへ入れません。
- keyは起動時に読み、root専用runtime subdirectoryの0600 environment fileへ書きます。sessionにはkeyを渡しません。rotation後は再起動が必要です。秘密provisionerへの依存は必要に応じて標準`systemd.services.<unit>`で追加します。
- `dataDir`は`RequiresMountsFor`でmountを待ち、`/data`へread-writeで渡します。models・prepared packs・tuning・state等の永続データを置く先です。共有側は`user`:primary group、0750のdirectoryを作り、各モデルの起動前に`dataDir`内（同一filesystemのみ）で所有者が`user`:primary groupでないfileをchownします（以前のroot実行で作られたfileの引き継ぎ）。containerが`/data/state`に書くAPI keyの控えも`user`から読めます。
- containerは`--user <user>:<primary group>`と`video`・`render` groupで動かします。[Strata Desktop](module-strata-desktop)の保存先に`<dataDir>/Strata-data`を選ぶと、models・packs・draft layerを共有できます（アプリ側で選ぶ設定で、moduleは自動では共有しません）。両者の同時起動はVRAMと可変データが競合するので、consumer側で避けます。
- 単独時は127.0.0.1:8080、公開時はbackendUrlのaddress/portへcontainerの8080をpublishします。**Dockerのport publishはNixOS host firewallを迂回します。** gatewayのprivate allowlistはbackendへの直接接続を保護しません。到達性を別途制限し、API keyを必ず使います。
- console出力はjournalとroot:primary-group 0640の`/run/<unit名から.serviceを除いた名前>/console.log`へ残ります。0750のruntime directoryは停止後も保持し、そのモデルの次回開始でlogを切り詰めます。稼働中のrotationはありません。primary groupの他accountにもlogが読めることを考慮します。

## 制約・未検証事項

この設定の評価は実機動作の保証ではありません。GPU推論・VRAM解放・初回download、greeterからのVT起動、polkitのlocal/active判定、evdevのpower button、logindとの共存、console blankingは対象ホストで確認してください。upstreamのモデル・CPU/GPU要件や準備時間を、このmoduleの型検査で保証することはできません。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/strata/default.nix): schema・Docker依存。
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/strata/nixos.nix): モデルunit・image・mount・polkit。
- [session.py](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/strata/session.py) / [prepare.py](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/strata/prepare.py): VT/CLI・secret検査。
- [package.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/st/strata-headless-session/package.nix): session builder。
