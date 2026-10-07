# limine

Limineと共通のquiet boot設定を有効にします。**Scope:** NixOS。自動依存なし。現在の追加作業ツリーを記述します。導入は[Home](Home)。

## Packageとバージョン

Limine、kernel、Plymouthは利用ホストのnixpkgsに依存します。共有flakeはnixpkgsを固定しません。loader packageは標準 `boot.loader.limine.package`、kernelは `boot.kernelPackages` で選択します。

## 設定項目

| 独自option | 型 | 既定値・条件 |
| --- | --- | --- |
| `modules.limine.enable` | bool | `false`。追加必須optionなし（実bootのhardware/storage設定はconsumer必須） |

有効時の標準NixOS設定:

| option | 共有設定 |
| --- | --- |
| `boot.loader.limine.enable` | true |
| `boot.loader.limine.maxGenerations` | 既定10 |
| `boot.loader.systemd-boot.enable` | 既定false |
| `boot.loader.efi.canTouchEfiVariables` | 既定true |
| `boot.kernelPackages` | 既定 `pkgs.linuxPackages` |
| `boot.plymouth.enable` | 既定true、upstream theme |
| `boot.consoleLogLevel` / `boot.initrd.verbose` | 既定3 / false |
| `boot.kernelParams` | quiet、udev.log_level=3、rd.systemd.show_status=autoを追加 |

## 設定例

[Home](Home)の共有入口をimport済みの**既存hardware設定への追加**です。disk/mount/EFI・root filesystem・kernel/device・access・stateVersionはconsumerで設定します。

```nix
{
  modules.limine.enable = true;
  boot.loader.limine.maxGenerations = 5;
}
```

kernel選択は標準 `boot.kernelPackages`、独自Plymouth素材は標準 `boot.plymouth.*` へ指定します。EFI書き込みが不要な環境では `boot.loader.efi.canTouchEfiVariables = false;` をconsumerで設定します。

## 設定の注意

- Zen/XanMod、GPU driver、mitigation、watchdog、独自Plymouth素材は選択しません。安全性を下げるkernelParamsも追加しません。
- 既存loaderとの競合、UEFI/BIOS、ESPのmountと空き容量、Secure Boot対応を実機で確認してください。loader変更前に復旧手段を確保します。
- kernelParamsは通常優先度のlistとして追加されます。quiet設定を完全に置換する場合だけ `lib.mkForce` を使い、NixOS/Plymouthが追加する必要な引数も保持してください。
- quiet bootは障害表示を減らします。トラブル時は標準consoleLogLevel/initrd.verbose/Plymouth/kernelParamsで診断します。評価成功はboot成功ではありません。

## 実装・検証

- [module](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/limine/default.nix)、[NixOS設定](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/limine/nixos.nix)。
- [Nix評価](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/limine.nix): quiet既定値と標準上書き。system build・loader install・実機bootは別検証です。
