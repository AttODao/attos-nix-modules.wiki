# swarm

Docker Swarmのmanager初期化 / worker参加とattachableな `traefik` overlayを準備します。scope: NixOS。依存: [Docker](module-docker)。

[共通設定と対象範囲](Home)を参照してください。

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
| `managerAddress` | null / 非空文字列、null | worker必須。IPv4・hostname・角括弧付きIPv6、任意のport（1–65535） |
| `joinTokenFile` | null / runtime絶対path文字列、null | worker必須。復号済みtoken |
| `tokenOutputFile` | runtime絶対path文字列、`/run/docker-swarm/worker-token` | managerのworker token出力、0600 |
| `networkSubnet` | null / 非空文字列、null | manager必須。overlay subnet |
| `networkGateway` | null / 非空文字列、null | manager必須。overlay gateway |
| `readinessAddress` | null / 非空文字列、null | managerの任意readiness bind address。指定時は固定2378/TCPでmarkerのみ公開 |

containerサービスからenableが入る場合もrole等の入力はconsumerが指定します。Dockerのenableは必須依存です。runtime token pathには引用符付きの絶対文字列を使い、Nix path・store内・colon・改行は渡しません。

workerのreadiness URLは検証済み`managerAddress`のhost部分から`http://<host>:2378/traefik-network-ready`へ導出します。join用の任意portはreadinessへ引き継ぎません。例: `10.250.0.1:2377`、`manager.example.org`、`[2001:db8::1]:2377`。IPv6はzone IDなしの16進group形式のみ。scheme・userinfo・path・query・fragment・裸のIPv6・不正IP/port・曖昧な入力は評価時に拒否します。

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
  };
  networking.firewall.interfaces."wg0" = {
    allowedTCPPorts = [ 7946 ];
    allowedUDPPorts = [ 7946 4789 ];
  };
}
```

## 設定の注意

- 既存role/clusterを変更しません。既存overlayのsubnet/gatewayも再構成しないため、設定変更でnetworkが移行されると思わないでください。
- worker tokenの配送・secret producer順序・権限はconsumer管理です。managerは`tokenOutputFile`へ0600でatomic交換し、初期tokenをjournalへ流しません。workerはruntime `joinTokenFile`をsystemd `LoadCredential`の`join-token`として読み、`%d/join-token`をscriptへ渡します。Nix式・storeへtokenを埋め込みません。
- worker join時のtokenはDocker CLIのprocess引数に短時間現れます。ローカルユーザーの信頼・`/proc`制限も考慮してください。
- readiness serverは非秘密の`/traefik-network-ready`の状態だけを返し、token/directoryを公開しません。HTTPでjoin tokenを配信・取得する経路はありません。workerを使う場合はmanagerの`readinessAddress`も指定し、同じhostの2378/TCPへ到達できるようにします。
- 2377/TCP、7946/TCP+UDP、4789/UDP、readinessの2378/TCPをLAN/VPNだけに許可します。interface名/IP/subnetは実機に合わせて変更してください。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/swarm/default.nix)
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/swarm/nixos.nix)
- [swarm.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/swarm.nix): IPv4/hostname/IPv6のURL導出・不正address拒否・LoadCredentialの評価テスト。
- [test-swarm.py](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/swarm/test-swarm.py): mock Dockerによるscript・token保護・readinessのテスト。

この文書更新では評価・テスト実行・実clusterの起動や移行は行っていません。
