# open-terminal

Open WebUIから使う隔離workspaceのOCI serviceです。scope: NixOS。依存: [Docker](module-docker)。公開WebUI連携時だけ[Swarm](module-swarm)も使用します。

[共通設定と対象範囲](Home)を参照してください。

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
| `uid` / `gid` | null / 非負整数、null | 有効時必須、workspace所有者とcontainer user対応 |

標準`virtualisation.oci-containers.containers.open-terminal`のimage/environment・environmentFiles・volumes・networks・extraOptions・autoRemoveOnStopはフィールドごとの`mkDefault`で、通常代入でscalar/listを置換できます。必要な依存enable・unit順序/mount要件は保持します。共有既定: execute timeout30秒、max sessions4、memory4GiB、CPU2、pids256。

local [Ollamaの任意WebUI](module-ollama)（公開`ollama.webui=true`）が自動enableし、CORSはその`https://<FQDN>`を既定にします。backend-onlyと単独WebUIでは自動enableしません。単独WebUIと明示的に併用するとCORSは`http://localhost:8080`になります。standaloneでは標準OCI environmentの`OPEN_TERMINAL_CORS_ALLOWED_ORIGINS`を指定し、実効値は非空が必須です。runtime pathは引用符付き絶対文字列とし、store内・Nix path literal・colon・改行を避けます。secret供給・rotation後の再起動は利用側で管理します。

## 設定例

[共通設定](Home)のimport後、NixOS側へ追加します。

```nix
{
  modules.open-terminal = {
    enable = true;
    dataDir = "/srv/open-terminal";
    environmentFile = "/run/secrets/open-terminal.env";
    uid = 1000; # 実imageのuser / user-namespace mappingに合わせる
    gid = 1000;
  };
  virtualisation.oci-containers.containers.open-terminal.environment
    .OPEN_TERMINAL_CORS_ALLOWED_ORIGINS = "https://ai.example.org";
}
```

## 設定の注意

- `${dataDir}/workspace` を `/home/user` へmountします。host filesystem一般やDocker socketはmountしません（localtimeはread-only）。
- root directoryはroot所有0700、workspaceは指定UID/GID所有0700。UID/GIDはworkspace所有者の入力で、container userを自動変更しません。imageのuserまたは標準OCI `user`・user namespaceを含め実環境の所有者を確認してください。
- 公開WebUIでは従来の`traefik` overlay/host portなし。単独時は通常bridgeと`127.0.0.1:8001:8000`で配備します。単独WebUIのhost networkからは`http://127.0.0.1:8001`で接続します。外部公開時は認証・CORSを見直してください。
- CORSは認証の代わりではありません。secretのAPI key等はruntime envで管理し、Nixへ書きません。
- capabilityは原則dropしSETGIDのみ追加、no-new-privilegesを使用します。container内コードも無条件に安全とはみなさず、信頼境界を確認してください。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/open-terminal/default.nix)
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/open-terminal/nixos.nix)
- [public-apps.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/public-apps.nix): WebUI連携・standalone CORS・標準option上書きの評価。

評価成功はimageのbuild・コード実行の安全性・実機起動の保証ではありません。consumer移行・適用は別作業です。
