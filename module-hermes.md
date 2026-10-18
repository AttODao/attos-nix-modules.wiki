# hermes

単独利用は `modules.hermes.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gateway/Swarmを不要にします（localhost既定: 9119）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN/Swarm連携説明は公開record経由の場合です。

Hermes Agentの公式gatewayとdashboard（Chat/PTYを含むAgent全体）をDocker OCI containerとして配置するNixOS専用moduleです。Home Manager設定はありません。local配置では[Docker](module-docker)を、公開record経由の場合はさらに[Swarm](module-swarm)を自動有効化します。dashboardは内蔵password認証を前提とし、公開recordは常にprivateです。`config.yaml`・`.env`・credential・履歴はmoduleが生成・管理しません。

## Packageとバージョン

| 対象 | sourceの既定値 | 固定状況 |
| --- | --- | --- |
| Hermes Agent OCI | `nousresearch/hermes-agent:rc.4-v0.21.6@sha256:9774f4f39a9bb8c2f68ce728ed5e99ddbad282163be56764afacf88ed952b784` | tag rc.4-v0.21.6、digest固定 |
| Docker等のホストpackage | 利用ホストのnixpkgsに依存 | 利用側のlockに従う |

Docker Hubの版番号tag（例: `v0.21.6`）はGitHub releaseと別の古いcommitを指すことがあります。更新時はGitHub releaseのreceiptが指すtag（現在は`rc.4-v0.21.6`）のdigestを固定します。現在のdigestはcommit `818c13be1dc4fd28987e1e881a9408224afd4535`（web/TUI asset込み）のindexです。imageは`lib.mkDefault`で上書きできます。

## 設定項目

ローカル配備は`enable && deploy && host == networking.hostName`のときだけです。別hostの登録や`deploy = false`では保存先・UID/GIDを要求しません。HTTP経路は既定で内部の`http://hermes:9119`です。

公開時は`modules.public-services."<FQDN>".hermes`内に指定します。単独利用の`modules.hermes`には`host`・`deploy`・`private`・`backendUrl`がなく、代わりに`hostname`（既定`"localhost"`）がありますが、このmoduleの設定生成では使いません。

| 独自option | 型 | 既定値 | 必須条件 |
| --- | --- | --- | --- |
| `enable` | `bool` | `false` | 登録・配置を有効化 |
| `host` | `nullOr nonEmptyStr` | `null` | 有効時必須。配備所有者の`networking.hostName` |
| `deploy` | `bool` | `true` | `false`は管理外endpointの登録のみ |
| `private` | `bool` | `true` | 有効な公開recordでは`true`必須（assertion）。公開CNAMEから除外し、Traefikのallowlistで制限 |
| `backendUrl` | `nullOr nonEmptyStr` | `null` | 明示upstream。nullなら配備時は`http://hermes:9119`、`deploy = false`ではHTTP routeを生成しない |
| `dataDir` | `nullOr absolutePath文字列` | `null` | local配置時必須。書込可能な`HERMES_HOME` |
| `uid` | `nullOr (ints.between 1 65534)` | `null` | local配置時必須。container実行と保存先ownerのUID |
| `gid` | `nullOr (ints.between 1 65534)` | `null` | local配置時必須。同GID |

`absolutePath`は引用符付き絶対文字列で、Nix path literal、store内、colon、改行を拒否します。`uid`/`gid`は`users.users`との照合をしません。account/groupは利用側で用意します。

関連する標準optionは`virtualisation.oci-containers.containers.hermes.{image,ports,cmd,environment,volumes,networks,autoRemoveOnStop,extraOptions}`と`systemd.services.docker-hermes`です。OCIの各値は`lib.mkDefault`（`environment`はkeyごと）です。ただし`volumes`は他moduleがmountを追加できるよう通常のlistで、置き換える場合は`lib.mkForce`を使います。

## 設定例

公開record経由のlocal配置には[Swarm](module-swarm)のrole別入力も必要です。

```nix
{
  networking.hostName = "server"; # hostと一致させる
  users.groups.hermes.gid = 1100;
  users.users.hermes = {
    isSystemUser = true;
    uid = 1100;
    group = "hermes";
  };

  modules.public-services."hermes.example.org".hermes = {
    enable = true;
    host = "server";
    dataDir = "/srv/hermes";
    uid = 1100;
    gid = 1100;
  };
}
```

HTTPS公開には別途[Traefik](module-traefik)の`privateNetworks`等が必要です（[公開サービス](module-public-services)）。

## 設定の注意

- `docker-hermes`には`ConditionPathExists = [ "${dataDir}/config.yaml" "${dataDir}/.env" ]`があり、両fileを運用者が用意するまでcontainerは起動しません。server-dotfilesでは手動bootstrap手順（`.env`の`HERMES_DASHBOARD_BASIC_AUTH_*`、`config.yaml`の`dashboard.public_url`・`dashboard.trusted_proxies`等）を[docs/secrets.md](https://git.attodao.cc/AttODao/server-dotfiles/src/branch/main/docs/secrets.md#hermes)に記載しています。
- `${dataDir}`全体をcontainerの`/opt/data`へ書込可能mountします。`config.yaml`・`.env`・provider credential・skills・sessions等はすべてこのmutable stateに含まれるため、既存directoryを保持・backupしてください。
- tmpfilesは`${dataDir}`と`${dataDir}/workspace`を0700・`uid:gid`で作成します。container作業directoryは`/opt/data/workspace`です。
- environmentは`HERMES_UID`/`HERMES_GID`（`uid`/`gid`）、`HERMES_HOME=/opt/data`、`HOME=/opt/data`、`XDG_CACHE_HOME=/opt/data/.cache`、`PYTHONUNBUFFERED=1`、`HERMES_DASHBOARD=1`、`HERMES_DASHBOARD_HOST=0.0.0.0`、`HERMES_DASHBOARD_PORT=9119`。公式entrypointがrootでhermes accountをremapしてから権限を落とすため、`--user`は渡しません。
- `--cap-drop=ALL`後に`CHOWN`・`DAC_OVERRIDE`・`FOWNER`・`SETGID`・`SETUID`・`KILL`のみ付与し、`no-new-privileges:true`。s6をPID 1に保つため`--init`は使いません。
- commandは公式構成の`gateway run`。s6がgateway（cronを実行）とdashboardを監督します。gateway API（8642）はpublishしません。公開時はhost portを公開せず、network`backend-hermes`（Swarm overlay）のみ。単独利用時はnetwork`local-services`で`127.0.0.1:9119:9119`のみpublishします。
- `--restart=unless-stopped`、`autoRemoveOnStop = false`。`RequiresMountsFor`は`dataDir`のみで、network unitへ`wants`/`after`を設定します。
- local配置は各所有hostで1件のみで、単独利用と公開local配置の同時有効化は不可です。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/hermes/default.nix): 公開option、private必須assertion、Docker/Swarm依存。
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/hermes/nixos.nix): tmpfiles、unit条件、OCI設定。
- [公開サービス共通lib](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/public-services/lib.nix): runtime path、local/単独選択、backend URL・network名。
