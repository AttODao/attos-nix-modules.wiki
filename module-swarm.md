# swarm

Docker Swarmのmanager初期化 / worker参加とattachableな `traefik` overlayを準備します。scope: NixOS。依存: [Docker](module-docker)。

**公開状態:** 作業ツリーの新規module（本体未コミット）。[共通設定と対象範囲](Home)を参照してください。

## Packageとバージョン

| package | バージョン |
| --- | --- |
| Docker / curl / coreutils / Python 3（readiness server） | 利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない） |
| `swarm.sh` / `readiness-server.py` | repo内script、独立したrelease versionなし |

## 設定項目

| `modules.swarm` のoption | 型・既定値 | 内容 |
| --- | --- | --- |
| `enable` | bool、false | Swarmとoverlayの準備 |
| `role` | null / enum `manager`・`worker`、null | 有効時必須 |
| `advertiseAddress` | null / 非空文字列、null | manager必須。advertise/data-path address |
| `managerAddress` | null / 非空文字列、null | worker必須。port込みmanager address |
| `joinTokenFile` | null / runtime絶対path文字列、null | worker必須。復号済みtoken |
| `tokenOutputFile` | runtime絶対path文字列、`/run/docker-swarm/worker-token` | managerのworker token出力、0600 |
| `networkSubnet` | null / 非空文字列、null | manager必須。overlay subnet |
| `networkGateway` | null / 非空文字列、null | manager必須。overlay gateway |
| `networkReadyUrl` | null / 非空文字列、null | worker必須。manager readiness URL |
| `readinessAddress` | null / 非空文字列、null | managerの任意readiness bind address |
| `readinessPort` | port、2378 | readiness port |

containerサービスからenableが入る場合もrole等の入力はconsumerが指定します。

## 設定例

[共通設定](Home)のimport後、NixOS側へ追加します。

manager:

```nix
{
  modules.swarm = {
    enable = true; # 依存から有効になる場合は省略可
    role = "manager";
    advertiseAddress = "10.250.0.1";
    networkSubnet = "10.251.0.0/24";
    networkGateway = "10.251.0.1";
    readinessAddress = "10.250.0.1";
  };
  networking.firewall.interfaces."wg0" = {
    allowedTCPPorts = [ 2377 7946 2378 ];
    allowedUDPPorts = [ 7946 4789 ];
  };
}
```

worker（別ホストの設定）:

```nix
{
  modules.swarm = {
    enable = true;
    role = "worker";
    managerAddress = "10.250.0.1:2377";
    joinTokenFile = "/run/secrets/swarm-worker-token";
    networkReadyUrl = "http://10.250.0.1:2378/traefik-network-ready";
  };
  networking.firewall.interfaces."wg0" = {
    allowedTCPPorts = [ 7946 ];
    allowedUDPPorts = [ 7946 4789 ];
  };
}
```

## 設定の注意

- 既存role/clusterを変更しません。既存overlayのsubnet/gatewayも再構成しないため、設定変更でnetworkが移行されると思わないでください。
- worker tokenの配送・secret producer順序・権限はconsumer管理です。managerは0600でatomic交換し、初期tokenをjournalへ流しません。
- worker join時のtokenはDocker CLIのprocess引数に短時間現れます。ローカルユーザーの信頼・`/proc`制限も考慮してください。
- readiness serverはmarker状態のみを返し、token/directoryを公開しません。workerを使う場合はmanager側endpointも設定してください。
- 2377/TCP、7946/TCP+UDP、4789/UDP、任意readiness portをLAN/VPNだけに許可します。interface名/IP/subnetは実機に合わせて変更してください。

## 実装

本体未公開のため、実装リンクは本体push後に有効になります。

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/swarm/default.nix)
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/swarm/nixos.nix)
