# forgejo-actions-runner

nixpkgs標準 `services.forgejo-runner.instances.default` で、Forgejoに作成済みのrunner（UUID + token）を起動します。scope: NixOS。依存: [Docker](module-docker)（`docker = true` の場合）。外部Forgejoも利用できます。

## Packageとバージョン

| package / image | バージョン |
| --- | --- |
| `pkgs.forgejo-runner` | 利用ホストのnixpkgsに依存 |
| `ubuntu-latest` image `ghcr.io/catthehacker/ubuntu:act-24.04` | Ubuntu 24.04、docker CLI / buildx入り、digest `sha256:62d572b92f9f32d3427b6d220ad1f9dca9c7b6ffad37d295425037dbff78abaf` 固定 |
| `docker` image `node:24.22.0-bookworm` | Node.js 24.22.0、digest `sha256:14078204b6bb268c107ceff6d3c43f45a888105e5c2b18b14c32b3409d93a1b0` 固定 |

## 設定項目

| `modules.forgejo-actions-runner` のoption | 型・既定値 | 内容 |
| --- | --- | --- |
| `enable` | bool、false | runner |
| `uuid` | null / 文字列、null | 有効時必須。Forgejoの「新しいランナーを作成」で表示されるUUID、または既存 `.runner` の `uuid`。秘密ではない |
| `tokenFile` | null / runtime絶対path文字列、null | 有効時必須。`uuid` と対になるrunner tokenだけを含むfile |
| `docker` | bool、true | trueでDockerを有効化し、既定labelを設定。falseはhost実行専用runner用 |
| `dockerHost` | null / 文字列、null | `container.docker_host`。nullは`"-"`（job containerへhostのDocker socketを渡さない）。`"automount"`は全jobへsocketを渡し、workflowがrunner hostのroot相当になる |
| `url` | null / 文字列、null | 接続先ForgejoのURL。nullならForgejo registryから導出（下記） |
| `fetchInterval` | null / `<数>ms`・`s`・`m`、null | `runner.fetch_interval`。nullはrunnerの既定（2s）。同じlabelのrunnerが複数あるとき、間隔の長いほうは相手の停止中・busy時に主にjobを拾う |
| `jobLimits.cpus` | null / 正の整数、null | job containerの`--cpus`。nullは無制限 |
| `jobLimits.memory` | null / `<数>k`・`m`・`g`、null | job containerの`--memory`と同値の`--memory-swap`（jobはswapしない）。nullは無制限 |

標準 `services.forgejo-runner.instances.default.settings` の `server.connections.default.url` と `runner.name` は`mkDefault`。`runner.name`は`networking.hostName`です。`url`は、`url` optionを指定すればその値、なければ同じOSで単独入口`modules.forgejo`が有効なら`http://<modules.forgejo.hostname>:3000`、それ以外は有効なForgejo registryがちょうど1件なら`https://<FQDN>`を導出します（local配備でなくても可）。0件・複数件なら`url` optionを指定してください。

`docker = true` の既定labelは `ubuntu-latest`（上記Ubuntu act image）と `docker`（上記Node image）です。`docker_host`の既定は`"-"`です。`dockerHost = "automount"`にするとrunner hostのDocker socketをjob containerの`/var/run/docker.sock`へmountし、`docker login` / `docker buildx`を使うworkflowを実行できます。`jobLimits`を指定すると`container.options`にDockerの`--cpus`・`--memory`・`--memory-swap`を`mkDefault`で入れます。`docker = false` ではDocker・label・`docker_host`を設定しないため、`settings.runner.labels`（例: `[ "nix:host" ]`）を利用側で指定します。

runtime pathには引用符付きの絶対文字列を使い、Nix path・store内・colon・改行は渡しません。

## 設定例

```nix
{
  networking.hostName = "builder-01";
  # 公開登録だけ。Forgejoのlocal secretや保存先は不要。
  modules.public-services."git.example.org".forgejo = {
    enable = true;
    host = "forgehost"; # Forgejo所有OSのnetworking.hostName
    deploy = false;
    backendUrl = "http://10.0.0.3:3000"; # deploy=falseでは必須
  };
  modules.forgejo-actions-runner = {
    enable = true;
    uuid = "00000000-0000-0000-0000-000000000000"; # 「新しいランナーを作成」のUUID
    tokenFile = "/run/secrets/forgejo-runner-token"; # 対になるtokenだけを含むfile
    fetchInterval = "30s"; # 先に取る別runnerが止まっている・busyのときに拾う
    jobLimits = {
      cpus = 4;
      memory = "6g";
    };
  };
}
```

host実行専用runnerのlabelには標準optionを使います。外部Forgejoは`url` optionで指定します。

```nix
{
  modules.forgejo-actions-runner.docker = false;
  services.forgejo-runner.instances.default.settings = {
    runner.labels = [ "nix:host" ];
  };
}
```

## 設定の注意

- runnerは有効化したOS（物理ホスト・VM guestのどちらでも可）でjobを動かします。信頼の境界はForgejo側のrunner登録範囲です。そのhostを任せられるworkflowのowner（例: 特定ユーザーのrunner）だけに登録してください。
- `services.forgejo-runner` を持つnixpkgsが必要です。持たない古いnixpkgsでもimportはできますが、有効化するとassertionで拒否します。
- 廃止された「登録トークン」による登録（`TOKEN=...` env・`--token-file`）には対応しません。Forgejoの「新しいランナーを作成」で得たUUIDとtokenを使います。既存登録を保つ場合は `.runner` の `uuid` とそのrunner自身のtokenを指定します。
- `tokenFile` はtokenだけを含むfileです（`TOKEN=` 接頭辞なし）。
- unitは `forgejo-runner-default.service`、stateはDynamicUser/StateDirectoryの `/var/lib/forgejo-runner/default` です。
- `tokenFile` がなければunitの `ConditionPathExists` で起動をskipします。
- local Forgejo登録（単独入口を含む）がある場合は`forgejo.service`へのwants/afterを導出します。外部Forgejoではそのlocal依存を作りません。
- `docker = true` ではDockerを通常優先度で必須依存として有効にします。
- `dockerHost = "automount"`では、job containerがDocker socket経由でrunner hostのDockerを操作でき、host上のroot相当の権限を持ちます。必要なworkflowがあるときだけ指定します。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/forgejo-actions-runner/default.nix)
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/forgejo-actions-runner/nixos.nix)
