# docker

Docker daemonとOCI backendの共通設定です。scope: NixOS。依存なし。他のcontainerサービスから自動有効化されます。

**公開状態:** 作業ツリーの新規module（本体未コミット）。[共通設定と対象範囲](Home)を参照してください。

## Packageとバージョン

| package | バージョン |
| --- | --- |
| Docker / systemd | 利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない） |

```sh
nix eval --no-write-lock-file --raw '/path/to/dotfiles#nixosConfigurations.HOST.config.virtualisation.docker.package.version'
```

## 設定項目

| option | 型・既定値 | 内容 |
| --- | --- | --- |
| `modules.docker.enable` | bool、false | 共通Docker設定を有効化 |
| `virtualisation.docker.autoPrune.enable` | 標準bool、共有既定true | pruneを有効化 |
| `virtualisation.docker.autoPrune.dates` | 標準schedule、共有既定 `"weekly"` | prune周期 |
| `virtualisation.oci-containers.backend` | 標準enum、共有既定 `"docker"` | OCI backend |

保存先・daemon設定・packageは標準 `virtualisation.docker`、container設定は `virtualisation.oci-containers.containers` を使います。

## 設定例

[共通設定](Home)のimport後、NixOS側へ追加します。

```nix
{
  modules.docker.enable = true;
  virtualisation.docker.autoPrune.enable = false;
  # 保存先は利用側が所有する
  virtualisation.docker.daemon.settings."data-root" = "/srv/docker";
}
```

## 設定の注意

- 一般ユーザーのDocker group所属は追加しません。Docker socketへのアクセスはhost root相当の権限です。
- 既定のweekly pruneが運用に合うか確認してください。永続データのバックアップは別に必要です。
- `:latest` imageのcontainerは `pull = "always"` が必須です。activationでは、現在稼働中の該当unitだけ `try-restart` します。停止中のunitをactivationで勝手に起動しません。
- image tag・volume・保存先変更は標準optionで行い、既存stateを自動移行するものではありません。

## 実装

本体未公開のため、実装リンクは本体push後に有効になります。

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/docker/default.nix)
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/docker/nixos.nix)
