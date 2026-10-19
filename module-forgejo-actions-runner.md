# forgejo-actions-runner

標準Gitea Actions runner moduleをForgejo Runnerで利用し、既存登録stateを指定directoryからbindします。scope: NixOS。依存: [Docker](module-docker)。外部Forgejoも利用できます。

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
| `dataDir` | null / runtime絶対path文字列、null | 有効時必須。専用の登録state directory |
| `tokenFile` | null / runtime絶対path文字列、null | 有効時必須。`TOKEN=...` を含むnative登録env |
| `dynamicUser` | bool、false | trueはnative DynamicUser/StateDirectoryを維持。dataDirは`/var/lib/gitea-runner/forgejo`に限定し、static user・tmpfiles・bindを作らない |
| `requiresMountsFor` | runtime絶対path文字列のlist、[] | 登録・起動前に待つ追加mount |

標準 `services.gitea-actions-runner.package` と `instances.forgejo` の`name` / `url` / `tokenFile` / `labels` / `settings.container.docker_host`は`mkDefault`。`name`は`networking.hostName`、`url`は同じOSで単独入口`modules.forgejo`が有効なら`http://<modules.forgejo.hostname>:3000`、それ以外は有効なForgejo registryがちょうど1件なら`https://<FQDN>`を導出します（local配備でなくても可）。0件・複数件なら標準`services.gitea-actions-runner.instances.forgejo.url`を明示してください。標準`name` / `url`は通常代入で上書きでき、外部URLも使えます。既定labelは `ubuntu-latest`（上記Ubuntu act image）と `docker`（上記Node image）です。`docker_host`の既定は`automount`で、VMのDocker socketをjob containerの`/var/run/docker.sock`へmountし、`docker login` / `docker buildx`を使うworkflowを実行できます。

runtime pathには引用符付きの絶対文字列を使い、Nix path・store内・colon・改行は渡しません。

## 設定例

```nix
{
  networking.hostName = "builder-01";
  virtualisation.incus.agent.enable = true; # Incus VM guestであること
  # 公開登録だけ。Forgejoのlocal secretや保存先は不要。
  modules.public-services."git.example.org".forgejo = {
    enable = true;
    host = "forgehost"; # Forgejo所有OSのnetworking.hostName
    deploy = false;
    backendUrl = "http://10.0.0.3:3000"; # deploy=falseでは必須
  };
  modules.forgejo-actions-runner = {
    enable = true;
    dataDir = "/srv/forgejo-runner";
    tokenFile = "/run/secrets/forgejo-runner.env";
  };
}
```

registryを使わず外部Forgejoへ接続する場合や、導出値を変更する場合は標準optionを指定します（`enable`・`dataDir`・`tokenFile`は引き続き必要）。

```nix
services.gitea-actions-runner.instances.forgejo = {
  name = "external-builder";
  url = "https://external-forge.example.org";
};
```

## 設定の注意

- Incus VM guest専用です。`boot.isContainer = false` かつ `virtualisation.incus.agent.enable = true` でなければassertionで拒否します（物理ホスト・containerでは不可）。
- `tokenFile` は裸のtokenではなく、標準moduleが読む `TOKEN=...` 形式です。
- 既存 `.runner` / `.labels` / `.token-hash` とその所有権を保持します。共有moduleはデータを移動しません。
- 既定はstatic system user `gitea-runner` とdataDirからnative保存先へのbind。既存native登録を保つ場合は`dynamicUser=true; dataDir="/var/lib/gitea-runner/forgejo";`を選び、推測UIDへのchown・static-user移行をしません。
- local Forgejo登録（単独入口を含む）がある場合は`forgejo.service`へのwants/afterを導出します。外部Forgejoではそのlocal依存を作りません。
- registration envがなければunitの `ConditionPathExists` で起動をskipします。
- Dockerは通常優先度で必須依存として有効になります。
- job containerはDocker socket経由でVMのDockerを操作でき、VM内のroot相当の権限を持ちます。socketを渡さない場合は`services.gitea-actions-runner.instances.forgejo.settings.container.docker_host = "-";`を指定します。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/forgejo-actions-runner/default.nix)
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/forgejo-actions-runner/nixos.nix)
