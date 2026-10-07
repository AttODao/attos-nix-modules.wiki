# limine

共通のquiet bootとLimine loader設定です。Scope: NixOS。

## Packageと設定項目
kernel/Limine/Plymouthのpackage/versionは利用ホストに従います。独自optionは `modules.limine.enable`（bool、既定false）のみ。
既定はLimine有効・maxGenerations=10、systemd-boot無効、EFI書込可、Plymouth有効、consoleLogLevel=3、initrd.verbose=false。
quiet・udev.log_level=3・rd.systemd.show_status=autoを標準NixOSのkernelParamsへ追加します。

## 設定例
```nix
{ pkgs, ... }:
{
  modules.limine.enable = true;
  boot.kernelPackages = pkgs.linuxPackages_zen; # このホストの選択
  boot.loader.limine.maxGenerations = 5;
}
```

## 注意
XanMod/Zen、GPU initrd、disk/EFI、CPU governor、mitigation/watchdogはconsumer側。mitigations=offは共通化しません。
独自Plymouth素材は標準boot.plymouth.theme/themePackagesへ指定してください。kernelParams全体を置換する場合はlib.mkForceを明示します。
boot・EFI書込・復旧経路は実機未検証。containerの評価成功だけで実機適用を保証しません。

## 実装
[modules/limine](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/limine)。
このページは未公開の追加作業ツリーを記述します。評価成功と実機適用は別です。
