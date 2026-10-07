# ollama

標準Ollama serviceの共通runtime既定を設定します。scope: NixOS。追加の独自依存なし。[Open WebUI](module-open-webui)から自動有効化されます。

[共通設定と対象範囲](Home)を参照してください。

## Packageとバージョン

| package | バージョン |
| --- | --- |
| `modules.ollama.package` | 利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）。GPU/backendによるpackage選択は利用側 |

```sh
nix eval --no-write-lock-file --raw '/path/to/dotfiles#nixosConfigurations.HOST.config.services.ollama.package.version'
```

## 設定項目

| option | 型・既定値 | 内容 |
| --- | --- | --- |
| `modules.ollama.enable` | bool、false | serviceを有効化 |
| `modules.ollama.package` | package、native Ollama既定 | GPU/backendを含むpackage選択 |
| `modules.ollama.home` | string、`"/var/lib/ollama"` | service home |
| `modules.ollama.modelsDir` | string、`${home}/models` | 既存model保存先 |
| `modules.ollama.host` | string、`"127.0.0.1"` | bind address |
| `modules.ollama.port` | port、11434 | listener port |
| `modules.ollama.loadModels` | string list、`[]` | 起動後に取得するmodel |
| `modules.ollama.environmentVariables` | stringのattrs、`{}` | 共通環境変数既定へkeyごとにmerge。秘密を入れない |
| `services.ollama.openFirewall` | 標準bool、共有既定true | listener用firewall |
| `services.ollama.syncModels` | 標準bool、共有既定false | model同期 |
| `services.ollama.environmentVariables.OLLAMA_NO_CLOUD` | 標準文字列、共有既定 `"1"` | cloud無効 |
| `...OLLAMA_CONTEXT_LENGTH` | 標準文字列、共有既定 `"32768"` | context |
| `...OLLAMA_NUM_PARALLEL` | 標準文字列、共有既定 `"1"` | parallel数 |
| `...OLLAMA_KEEP_ALIVE` | 標準文字列、共有既定 `"10m"` | keepalive |

保存先・listener・model・package・環境変数は `modules.ollama` の公開入力を使います。型と既定値は利用ホストのnative Ollama optionを再利用し、保存先やモデルを共有側で固定しません。

## 設定例

[共通設定](Home)のimport後、NixOS側へ追加します。

```nix
{
  modules.ollama = {
    enable = true;
    home = "/srv/ollama";
    modelsDir = "/srv/ollama/models";
    host = "127.0.0.1";
    loadModels = [ "embeddinggemma" ];
    environmentVariables.OLLAMA_CONTEXT_LENGTH = "16384";
  };
}
```

## 設定の注意

- cloud無効・context・parallelの共通既定へ `modules.ollama.environmentVariables` をkeyごとにmergeします。例のcontext指定は共有既定を置換します。
- 既定でfirewallを開きます。APIを外部へ無認証公開しないでください。loopback/VPN bindやinterface制限はconsumerで設定します。
- containerのOpen WebUIから利用する場合、hostのloopbackには届きません。到達可能なprivate listenerと `open-webui.ollamaUrl` を指定し、アクセスを制限してください。
- serviceはhome/modelsDirのmountを待ち、異常終了時5秒後に再起動します。モデル取得・GPU driver・unfree許可・VRAM調整はconsumerの責務です。
- `syncModels = false` は既存model stateを共有設定で同期・削除しないための既定です。

## 検証

`tests/server-infra-options.nix` は公開入力・保存先のmount条件・homeに追従するmodelsDir・model/environmentの保持・未有効時の非干渉を評価します。評価はmodel取得・GPU実機動作を保証しません。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ollama/default.nix)
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ollama/nixos.nix)
