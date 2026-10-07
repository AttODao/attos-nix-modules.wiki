# limine

Limineと任意のquiet boot設定を有効にします。**Scope:** NixOS。自動依存なし。導入は[Home](Home)。

## Packageとバージョン

Limine、kernel、Plymouthは利用ホストのnixpkgsに依存します。共有flakeはnixpkgsを固定しません。loader packageは標準 `boot.loader.limine.package`、kernelは `boot.kernelPackages` で選択します。

## 設定項目

| 独自option | 型 | 既定値・条件 |
| --- | --- | --- |
| `modules.limine.enable` | bool | `false`（実bootのhardware/storage設定はconsumer必須） |
| `modules.limine.quietBoot` | bool | `true`。falseではPlymouth・静音console/initrd・quiet kernel引数を追加せずnative既定を維持 |
| `modules.limine.splashImage` | null または path | `null`。consumer所有の公開可能な画像。指定時は汎用centered-logo theme |

有効時の標準NixOS設定（Plymouth・console/initrd・quiet引数はquietBoot=true時のみ）:

| option | 共有設定 |
| --- | --- |
| `boot.loader.limine.enable` | true |
| `boot.loader.limine.maxGenerations` | 既定10 |
| `boot.loader.systemd-boot.enable` | 既定false |
| `boot.loader.efi.canTouchEfiVariables` | 既定true |
| `boot.kernelPackages` | 既定 `pkgs.linuxPackages` |
| `boot.plymouth.enable` | 既定true。splashImageがnullならupstream themeを維持 |
| `boot.plymouth.theme` / `themePackages` | splashImage指定時のみ既定 `centered-logo` / 画像から構築したtheme package |
| `boot.consoleLogLevel` / `boot.initrd.verbose` | 既定3 / false |
| `boot.kernelParams` | quiet、udev.log_level=3、rd.systemd.show_status=autoを追加 |

## 設定例

[Home](Home)の共有入口をimport済みの**既存hardware設定への追加**です。disk/mount/EFI・root filesystem・kernel/device・access・stateVersionはconsumerで設定します。

```nix
{
  modules.limine = {
    enable = true;
    splashImage = ./assets/boot-logo.png; # consumer画像。使わない場合は省略
    # quietBoot = false; # server等で診断表示を維持する場合
  };
  boot.loader.limine.maxGenerations = 5;
}
```

通常のlogo選択は `splashImage` で指定します。共有 `attopkgs.centered-plymouth-theme { image = ...; }` が同じ画像を縦横比を維持して最大960x360へ縮小し、黒背景の中央に表示します（小さい画像は拡大しない）。consumerには画像だけを残し、descriptor/script・変換処理は共有側が所有します。
別themeへの上書きは標準 `boot.plymouth.*`、kernel選択は標準 `boot.kernelPackages` を使います。EFI書き込みが不要な環境では `boot.loader.efi.canTouchEfiVariables = false;` をconsumerで設定します。

## 設定の注意

- Zen/XanMod、GPU driver、mitigation、watchdog、consumer画像・ブランドは選択しません。画像はbuild入力としてstoreに入るため秘密や可変データを渡さないでください。安全性を下げるkernelParamsも追加しません。
- 既存loaderとの競合、UEFI/BIOS、ESPのmountと空き容量、Secure Boot対応を実機で確認してください。loader変更前に復旧手段を確保します。
- kernelParamsは通常優先度のlistとして追加されます。静音設定を使わない場合は `modules.limine.quietBoot = false;` を選びます。native kernelParamsを強制的に消す必要はありません。
- quietBoot=falseでもLimine/EFI設定は維持します。splashImageはこの場合使いません。別moduleがPlymouth等を有効にしている場合は無効化しません。
- quiet bootは障害表示を減らします。トラブル時はquietBootを無効にし、必要な追加診断設定を選びます。評価成功はboot成功ではありません。

## 実装・検証

- [module](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/limine/default.nix)、[NixOS設定](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/limine/nixos.nix)。
- [Nix評価](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/limine.nix): quiet既定値と標準上書き。[consumer入力テスト](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/common-consumer-options.nix)はquietBoot=falseとnative kernel引数の保持も検証。system build・loader install・実機bootは別検証です。
