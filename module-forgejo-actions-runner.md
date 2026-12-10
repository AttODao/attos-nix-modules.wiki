# forgejo-actions-runner

nixpkgs標準 `services.forgejo-runner.instances.default` で、Forgejoに作成済みのrunner（UUID + token）を起動します。scope: NixOS。依存: [Docker](module-docker)（`docker = true` の場合）。外部Forgejoも利用できます。

## Packageとバージョン

| package / image | バージョン |
| --- | --- |
| `pkgs.forgejo-runner` | 利用ホストのnixpkgsに依存 |
| `ubuntu-latest` image `ghcr.io/catthehacker/ubuntu:act-24.04` | Ubuntu 24.04、docker CLI / buildx入り、digest `sha256:62d572b92f9f32d3427b6d220ad1f9dca9c7b6ffad37d295425037dbff78abaf` 固定 |
| `docker` image `node:24.22.0-bookworm` | Node.js 24.22.0、digest `sha256:14078204b6bb268c107ceff6d3c43f45a888105e5c2b18b14c32b3409d93a1b0` 固定 |

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.forgejo-actions-runner.docker` | boolean | `true` | Run jobs in Docker containers (the default ubuntu-latest/docker labels). False leaves Docker off for host-only runners whose labels are set through the standard services.forgejo-runner option. |
| `modules.forgejo-actions-runner.dockerHost` | null or non-empty string | `null` | container.docker_host for the runner. Null keeps the host Docker socket out of job containers ("-"); "automount" mounts it into every job and gives workflows root on the runner host. |
| `modules.forgejo-actions-runner.enable` | boolean | `false` | Whether to enable shared Forgejo Actions runner on this host (jobs in Docker containers). |
| `modules.forgejo-actions-runner.extraDockerLabels` | list of non-empty string | `[ ]` | Additional label names appended to runner.labels when docker = true, each mapped to the same pinned Node Docker image as the docker label, so workflows that need a larger runner (e.g. cache-closure) can target only hosts carrying that label. |
| `modules.forgejo-actions-runner.fetchInterval` | null or string matching the pattern [0-9]+(ms\|s\|m) | `null` | runner.fetch_interval. Null keeps the runner default (2s). A longer interval lets another runner with the same labels that polls faster take queued jobs first, so this runner mainly picks up jobs while that one is offline or busy. |
| `modules.forgejo-actions-runner.jobLimits.cpus` | null or (positive integer, meaning &gt;0) | `null` | Docker --cpus for every job container; null leaves it unlimited. |
| `modules.forgejo-actions-runner.jobLimits.memory` | null or string matching the pattern [0-9]+[kmg] | `null` | Docker --memory (and the same --memory-swap, so jobs do not swap) for every job container; null leaves it unlimited. |
| `modules.forgejo-actions-runner.tokenFile` | null or string | `null` | Absolute runtime path to a file containing only the runner token paired with uuid; required when enabled. |
| `modules.forgejo-actions-runner.url` | null or non-empty string | `null` | Forgejo base URL the runner connects to. Null derives it from the public-services forgejo registry (the standalone instance or the single registered hostname). |
| `modules.forgejo-actions-runner.uuid` | null or non-empty string | `null` | Runner UUID shown by Forgejo's "Create new runner"; required when enabled. Not a secret. |

<!-- attos-options:end -->

標準 `services.forgejo-runner.instances.default.settings` の `server.connections.default.url` と `runner.name` は`mkDefault`。`runner.name`は`networking.hostName`です。`url`は、`url` optionを指定すればその値、なければ同じOSで単独入口`modules.forgejo`が有効なら`http://<modules.forgejo.hostname>:3000`、それ以外は有効なForgejo registryがちょうど1件なら`https://<FQDN>`を導出します（local配備でなくても可）。0件・複数件なら`url` optionを指定してください。

`docker = true` の既定labelは `ubuntu-latest`（上記Ubuntu act image）と `docker`（上記Node image）です。`extraDockerLabels`（例: `[ "docker-large" ]`）を指定すると、同じ固定Node imageへ紐づくlabelを追加でき、大容量メモリが必要なworkflow（`cache-closure` 等）を対応runnerだけへ向けられます。`docker_host`の既定は`"-"`です。`dockerHost = "automount"`にするとrunner hostのDocker socketをjob containerの`/var/run/docker.sock`へmountし、`docker login` / `docker buildx`を使うworkflowを実行できます。`jobLimits`を指定すると`container.options`にDockerの`--cpus`・`--memory`・`--memory-swap`を`mkDefault`で入れます。`docker = false` ではDocker・label・`docker_host`を設定しないため、`settings.runner.labels`（例: `[ "nix:host" ]`）を利用側で指定します。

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
