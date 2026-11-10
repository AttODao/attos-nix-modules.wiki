# open-terminal

Open WebUIから使う隔離workspaceのOCI serviceです。scope: NixOS。依存: [Docker](module-docker)。

## Packageとバージョン

| image | バージョン |
| --- | --- |
| `ghcr.io/open-webui/open-terminal` | tag・digest固定。値は[nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/open-terminal/nixos.nix)を参照 |

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.open-terminal.dataDir` | null or string | `null` | Runtime absolute path to the service root containing the workspace directory; required when enabled. |
| `modules.open-terminal.enable` | boolean | `false` | Whether to enable shared Open Terminal container configuration. |
| `modules.open-terminal.environmentFile` | null or string | `null` | Runtime absolute path to the Open Terminal environment file; required when enabled. Secrets and file permissions are consumer-owned. |
| `modules.open-terminal.gid` | null or (unsigned integer, meaning &gt;=0) | `null` | Numeric host GID owning the workspace, matching the container group or consumer's user-namespace mapping; required when enabled. |
| `modules.open-terminal.uid` | null or (unsigned integer, meaning &gt;=0) | `null` | Numeric host UID owning the workspace, matching the container user or consumer's user-namespace mapping; required when enabled. |

<!-- attos-options:end -->

標準`virtualisation.oci-containers.containers.open-terminal`のimage/environment・environmentFiles・volumes・networks・extraOptions・autoRemoveOnStopはフィールドごとの`mkDefault`です。必要な依存enable・unit順序/mount要件は保持します。共有既定: execute timeout30秒、max sessions4、memory4GiB、CPU2、pids256。

local [Ollamaの任意WebUI](module-ollama)（公開`ollama.webui=true`）が自動enableし、CORSはその`https://<FQDN>`を既定にします。backend-onlyと単独WebUIでは自動enableしません。単独WebUIと明示的に併用するとCORSは`http://localhost:8080`になります。standaloneでは標準OCI environmentの`OPEN_TERMINAL_CORS_ALLOWED_ORIGINS`を指定し、実効値は非空が必須です。runtime pathは引用符付き絶対文字列とし、store内・Nix path literal・colon・改行を避けます。

## 設定例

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
- root directoryはroot所有0700、workspaceは指定UID/GID所有0700。UID/GIDはworkspace所有者の入力で、container userを自動変更しません。両directoryは`open-terminal-prepare`がdataDirのmount後に`install -d`で作成・修正します。dataDirがuser所有のhome配下にあることを想定し、systemd-tmpfilesは使いません（root所有directoryへの遷移をunsafe path transitionとして拒否するため）。
- 公開WebUIではlocal bridge `backend-open-terminal`だけでhost portなし。単独時は`local-services` bridgeと`127.0.0.1:8001:8000`で配備します。単独WebUIのhost networkからは`http://127.0.0.1:8001`で接続します。
- capabilityは原則dropしSETGIDのみ追加、no-new-privilegesを使用します。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/open-terminal/default.nix)
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/open-terminal/nixos.nix)
