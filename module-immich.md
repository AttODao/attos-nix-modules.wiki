# immich

単独利用は `modules.immich.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gatewayを不要にします（localhost既定: 2283）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN連携説明は公開record経由の場合です。

写真・動画管理のImmichを標準NixOS `services.immich`（native systemd）で動かすNixOS専用moduleです。server・machine learning・同じhostのPostgreSQL（UNIX socket）・Redisはupstream moduleの既定で有効になります。既存のmedia layoutを維持し、利用側から公開名・保存先を受け取ります。Home Manager設定はなく、Dockerは使いません。

公開名とgatewayの設定は[公開サービス](module-public-services)を参照してください。

## Packageとバージョン

利用ホストのnixpkgsの`pkgs.immich`（`services.immich.package`で変更可）と、upstream moduleが選ぶPostgreSQL拡張（VectorChord）・Redisを使います。既存DBを作ったversionより古いImmichへ戻さないよう、nixpkgsの更新・固定時にversionを確認します。

## 設定項目

ローカル配備は`enable && deploy && host == networking.hostName`のときだけです。別hostの登録や`deploy = false`では保存先・ローカル依存を要求しません。各OSは同じ登録をimportし、通常は`deploy = true`のまま所有hostを選びます。`false`は管理外backendの登録用です。有効な公開登録では`backendUrl = "http://<address>:<port>"`（port明示）が必須です。gatewayのHTTP upstreamであり、所有hostのserverはこの`<address>:<port>`でlistenします。

公開登録は`modules.public-services."<FQDN>".immich`以下です。単独入口`modules.immich`は`host`/`deploy`/`private`/`backendUrl`を持たず`hostname`（既定`"localhost"`）を持ちます。同じOSで単独入口と公開local配備は併用できません。

| option | 型 | 既定値 | 用途・必須条件 |
| --- | --- | --- | --- |
| `enable` | bool | `false` | 公開サービス登録を有効化 |
| `deploy` | bool | `true` | 所有hostに配備（既定true）。`false`は登録のみ |
| `private` | bool | `false` | 公開CNAMEから除外し、Traefikでallowlist制限 |
| `host` | null またはnonEmptyStr | `null` | 有効時必須。配備所有者の`networking.hostName` |
| `backendUrl` | null またはnonEmptyStr | `null` | 有効時必須。`http://<address>:<port>`形式のgateway upstreamかつ所有hostのlisten先 |
| `dataDir` | null または絶対runtime path文字列 | `null` | `enable && deploy && host == networking.hostName`の評価時に必須。mediaを置く`library`のroot |

型・path検査は値を指定すれば無効時にも適用されます。remote登録では`dataDir`を要求せず、local unit・依存を生成しません。

関連する標準NixOS option:

- `services.immich.{package,settings,environment,accelerationDevices,machine-learning,database,redis}`。DB・Redis・machine learningの有効/無効やGPU利用は標準optionで調整します。
- `services.postgresql.{package,dataDir}`、`systemd.services.immich-server`、`networking.firewall`。

## 設定例

```nix
{ ... }:
{
  networking.hostName = "server"; # hostと一致させる

  modules.public-services."photos.example.org".immich = {
    enable = true;
    host = "server";
    backendUrl = "http://10.250.0.2:2283";
    dataDir = "/srv/immich";
  };
}
```

DBのrole・databaseはupstream moduleが作成し、peer認証で接続するため、DB credentialのruntime envは不要です。

Web公開には別途[Traefik](module-traefik)・DNS・証明書が必要です。[公開サービス](module-public-services)の設定を併用します。このmoduleだけではgatewayを有効化しません。公開配備では`backendUrl`のaddress:portで、単独入口では`127.0.0.1:2283`でlistenします。

配備なしの登録例（gatewayから到達可能な`backendUrl`が必須）:

```nix
modules.public-services."photos.example.org".immich = {
  enable = true;
  host = "app-node";
  deploy = false;
  backendUrl = "http://10.250.0.2:2283";
};
```

## 設定の注意

- pathは`"/srv/immich"`のような絶対runtime文字列です。Nixパスリテラル、store内、colon・改行を含むpathは拒否されます。
- FQDNは小文字の有効なDNS labelで、無効時も検査されます。同じhostnameの有効サービスはvisibilityを一致させ、HTTP backendは1件のみ。同一backendのpublic/private alias混在も不可です。`private`利用時はgatewayのallowlistも設定します。
- Immichのローカル配備は各所有hostで1件まで。remote登録は追加可能です。`deploy = false`でlocal unit・tmpfiles・必須pathは発生しません。
- `mediaLocation`は`/data`で、`immich-server`だけに`${dataDir}/library`を`/data`へbindします。DBが公式image由来の絶対path `/data/...`を保持しているため、このlayoutを変えません。tmpfilesは`dataDir`をroot:root 0755、`library`とhostの`/data`（bind先）をimmich:immich 0700にします。
- 公開時、`backendUrl`のaddressが`127.x`以外なら、firewallはそのaddress宛てのportだけを開けます。`immich-server`は`network-online.target`の後に起動し、`dataDir`のmountを待ちます。
- PostgreSQLの保存先は利用側の`services.postgresql.dataDir`で選びます。同じhostのForgejoとPostgreSQLを共有します。
- GPU・hardware acceleration・unfree許可・追加library mountは利用側で管理します。HMユーザーは不要です。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/immich/default.nix): 公開option・singleton検査・`services.immich`設定・tmpfiles・bind・firewall。
