# docker

Docker daemonとOCI backendの共通設定です。scope: NixOS。依存なし。他のcontainerサービスから自動有効化されます。

## Packageとバージョン

| package | バージョン |
| --- | --- |
| Docker / systemd | 利用ホストのnixpkgsに依存 |
| `attopkgs.attos-docker` | repo内Go program（標準libraryのみ）。共有bridge networkの作成・検査（`network ensure`） |

## 設定項目

| option | 型・既定値 | 内容 |
| --- | --- | --- |
| `modules.docker.enable` | bool、false | 共通Docker設定を有効化 |
| `virtualisation.docker.autoPrune.enable` | 標準bool、共有既定true | pruneを有効化 |
| `virtualisation.docker.autoPrune.dates` | 標準schedule、nixpkgs既定 `"weekly"` | prune周期 |
| `virtualisation.oci-containers.backend` | 標準enum、共有既定 `"docker"` | OCI backend |

保存先・daemon設定・packageは標準 `virtualisation.docker`、container設定は `virtualisation.oci-containers.containers` を使います。

## 設定例

```nix
{
  modules.docker.enable = true;
  virtualisation.docker.autoPrune.enable = false;
  # 保存先は利用側が所有する
  virtualisation.docker.daemon.settings."data-root" = "/srv/docker";
}
```

## 設定の注意

- 一般ユーザーのDocker group所属は追加しません。
- 共有serviceが所有するlocal bridge（Karakeep・AttOsHoYoDashboard・単独利用の`local-services`、Open WebUI・Open Terminalが共有する`backend-<service>`）は内部option `modules.docker.networks.<name>`（`subnet`・`gateway`・`options`）で宣言され、`docker-network-<name>.service`が作成・検査します。consumer向けAPIではありません。既存networkはlocal scopeのbridgeであること、指定した`options`、`subnet`指定時はIPAMが`subnet`・`gateway`だけの1件であることを検査し、不一致は**再作成せず失敗**します（移行は手動）。作成が競合した場合は作成後に再inspectします。`backend-`で始まるcontainer networkは自動でこのoptionへ宣言されます。
- そのnetworkへ名前（`name=<net>,ip=...`形式を含む）で接続するcontainer unitは`docker-network-<name>.service`をrequires/afterし、prune後もunitがactiveのまま残るため起動前に毎回同じ検査を再実行します。
- `:latest` imageのcontainerは `pull = "always"` が必須です。activationでは、現在稼働中の該当unitだけ `try-restart` します。停止中のunitをactivationで勝手に起動しません。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/docker/default.nix)
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/docker/nixos.nix)
- [attos-docker](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/at/attos-docker): bridge network作成・検査のGo program
