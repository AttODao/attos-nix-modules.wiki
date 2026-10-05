# open-terminal

Open WebUIから使う隔離workspaceのOCI serviceです。scope: NixOS。依存: [Docker](module-docker)、[Swarm](module-swarm)。

**公開状態:** 作業ツリーの新規module（本体未コミット）。[共通設定と対象範囲](Home)を参照してください。

## Packageとバージョン

| image | バージョン |
| --- | --- |
| `ghcr.io/open-webui/open-terminal:0.14.0` | Open Terminal 0.14.0、version tag（digest固定ではない） |

## 設定項目

| `modules.open-terminal` のoption | 型・既定値 | 内容 |
| --- | --- | --- |
| `enable` | bool、false | container |
| `dataDir` | null / runtime絶対path文字列、null | 有効時必須、workspaceを含むroot |
| `environmentFile` | null / runtime絶対path文字列、null | 有効時必須、runtime認証等 |
| `allowedOrigins` | null / 非空文字列、null | 有効時必須、CORS origins文字列 |
| `uid` / `gid` | null / 非負整数、null | 有効時必須、workspace所有者とcontainer user対応 |

標準OCI `containers.open-terminal` のimage/environment等で調整できます。共有既定: execute timeout30秒、max sessions4、memory4GiB、CPU2、pids256。Open WebUIのlocal deploymentからenableとoriginの既定を設定します。

## 設定例

[共通設定](Home)のimport後、NixOS側へ追加します。

```nix
{
  modules.open-terminal = {
    enable = true;
    dataDir = "/srv/open-terminal";
    environmentFile = "/run/secrets/open-terminal.env";
    allowedOrigins = "https://ai.example.org";
    uid = 1000; # 実imageのuser / user-namespace mappingに合わせる
    gid = 1000;
  };
  modules.swarm = {
    role = "manager";
    advertiseAddress = "10.250.0.1";
    networkSubnet = "10.251.0.0/24";
    networkGateway = "10.251.0.1";
  };
}
```

## 設定の注意

- `${dataDir}/workspace` を `/home/user` へmountします。host filesystem一般やDocker socketはmountしません（localtimeはread-only）。
- root directoryはroot所有0700、workspaceは指定UID/GID所有0700。user namespaceを含め実環境の所有者を確認してください。
- `traefik` overlayにのみ接続し、host公開portはありません。外部アクセスを追加する際は認証とCORSを見直してください。
- `allowedOrigins` は認証の代わりではありません。secretのAPI key等はruntime envで管理し、Nixへ書きません。
- capabilityは原則dropしSETGIDのみ追加、no-new-privilegesを使用します。container内コードも無条件に安全とはみなさず、信頼境界を確認してください。

## 実装

本体未公開のため、実装リンクは本体push後に有効になります。

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/open-terminal/default.nix)
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/open-terminal/nixos.nix)
