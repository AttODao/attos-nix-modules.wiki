# ollama

標準Ollama serviceの共通runtime既定を設定します。scope: NixOS。追加の独自依存なし。[Open WebUI](module-open-webui)から自動有効化されます。

**公開状態:** 作業ツリーの新規module（本体未コミット）。[共通設定と対象範囲](Home)を参照してください。

## Packageとバージョン

| package | バージョン |
| --- | --- |
| `services.ollama.package` | 利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）。GPU/backendによるpackage選択は利用側 |

```sh
nix eval --no-write-lock-file --raw '/path/to/dotfiles#nixosConfigurations.HOST.config.services.ollama.package.version'
```

## 設定項目

| option | 型・既定値 | 内容 |
| --- | --- | --- |
| `modules.ollama.enable` | bool、false | serviceを有効化 |
| `services.ollama.openFirewall` | 標準bool、共有既定true | listener用firewall |
| `services.ollama.syncModels` | 標準bool、共有既定false | model同期 |
| `services.ollama.environmentVariables.OLLAMA_NO_CLOUD` | 標準文字列、共有既定 `"1"` | cloud無効 |
| `...OLLAMA_CONTEXT_LENGTH` | 標準文字列、共有既定 `"32768"` | context |
| `...OLLAMA_NUM_PARALLEL` | 標準文字列、共有既定 `"1"` | parallel数 |
| `...OLLAMA_KEEP_ALIVE` | 標準文字列、共有既定 `"10m"` | keepalive |

保存先は標準 `services.ollama.{home,modelsDir}`、listenerはhost/port、モデルはloadModels等、GPU/packageは利用ホストの標準optionを使います。独自モデル一覧はありません。

## 設定例

[共通設定](Home)のimport後、NixOS側へ追加します。

```nix
{
  modules.ollama.enable = true;
  services.ollama = {
    home = "/srv/ollama";
    modelsDir = "/srv/ollama/models";
    host = "127.0.0.1";
    openFirewall = false;
    environmentVariables.OLLAMA_CONTEXT_LENGTH = "16384";
  };
}
```

## 設定の注意

- cloud無効・context・parallelの設定はmkDefaultなので通常代入で上書きできます。
- 既定でfirewallを開きます。APIを外部へ無認証公開しないでください。loopback/VPN bindやinterface制限はconsumerで設定します。
- containerのOpen WebUIから利用する場合、hostのloopbackには届きません。到達可能なprivate listenerと `open-webui.ollamaUrl` を指定し、アクセスを制限してください。
- serviceはhome/modelsDirのmountを待ち、異常終了時5秒後に再起動します。モデル取得・GPU driver・unfree許可・VRAM調整はconsumerの責務です。
- `syncModels = false` は既存model stateを共有設定で同期・削除しないための既定です。

## 実装

本体未公開のため、実装リンクは本体push後に有効になります。

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ollama/default.nix)
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/ollama/nixos.nix)
