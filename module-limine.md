# limine

Limineと任意のquiet boot設定を有効にします。**Scope:** NixOS。自動依存なし。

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
| `boot.plymouth.enable` | 既定true。splashImageがnullならupstream themeを維持 |
| `boot.plymouth.theme` / `themePackages` | splashImage指定時のみ既定 `centered-logo` / 画像から構築したtheme package |
| `boot.consoleLogLevel` | 既定3 |
| `boot.kernelParams` | quiet、udev.log_level=3、rd.systemd.show_status=autoを追加 |

## 設定例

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

## 設定の注意

- `boot.kernelPackages`（Zen/XanMod等）、GPU driver、mitigation、watchdog、consumer画像・ブランドは選択しません。安全性を下げるkernelParamsも追加しません。
- kernelParamsは通常優先度のlistとして追加されます。systemd initrdの状態表示は既存の `quiet` と `rd.systemd.show_status=auto` で制御し、udevのログは `udev.log_level=3` で抑制します。`auto` は通常時の表示を抑え、失敗時の診断表示を維持します。静音設定を使わない場合は `modules.limine.quietBoot = false;` を選びます。native kernelParamsを強制的に消す必要はありません。
- quietBoot=falseでもLimine/EFI設定は維持します。splashImageはこの場合使いません。別moduleがPlymouth等を有効にしている場合は無効化しません。

## 実装

- [module](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/limine/default.nix)、[NixOS設定](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/limine/nixos.nix)。
