# incus

Incusを有効化し、consumer定義から不足するinstanceだけを作成します。scope: NixOS。標準Incus / nftablesを使用し、独自のguest/host台帳は持ちません。

[共通設定と対象範囲](Home)を参照してください。

## Packageとバージョン

| package | バージョン |
| --- | --- |
| Incus server / client、Python 3 | 利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない） |
| guest image | consumerから受け取るmetadata/rootfsに依存。共有moduleはversionや取得元を固定しない |
| `provision.py` | repo内script。独立したrelease versionなし |

```sh
nix eval --no-write-lock-file --raw '/path/to/dotfiles#nixosConfigurations.HOST.config.virtualisation.incus.package.version'
```

## 設定項目

| `modules.incus` のoption | 型・既定値 | 内容 |
| --- | --- | --- |
| `enable` | bool、false | Incus有効化 |
| `preseed` | native Incus preseed型、null | network/storage/profileの初回bootstrap入力 |
| `initrdKernelModules` | kernel module名のlist、`[]` | enable時のinitrd preload |
| `preseedKernelModules` | 非空文字列のlist、`[]` | pool guardがskipしないpreseed直前のmodprobe |
| `provisionKernelModules` | 非空文字列のlist、`[]` | container provision直前のmodprobe |
| `stateDir` | null / runtime絶対path文字列、null | containersが非空なら必須。image source stamp保存先 |
| `rebuild.flakeFile` | null / runtime絶対path文字列、null | 指定時だけ`container-rebuild` packageをinstall。既存checkoutの`flake.nix`を指定、containers宣言が必要 |
| `containers` | instance名をキーにしたattrs、`{}` | create-only instance定義 |
| `containers.<name>.metadata` | Nix path、既定なし | metadata archive、または `tarball/*.tar.xz` を含むimage output |
| `containers.<name>.rootfs` | Nix path、既定なし | rootfs archive、または1つの `*.squashfs` を含むimage output |
| `containers.<name>.launchConfig` | JSON値のattrs、既定なし | native Incus launch stdin設定。profiles/config/devices等 |
| `containers.<name>.managedDeviceNames` | 非空文字列のlist、`[]` | launchConfig.devices内のdeviceを継続upsertするopt-in list |

bootstrap入力は公開 `modules.incus.preseed` です。native preseed型を再利用してbootstrap処理へ接続します。指定時は`storage_pools`に名前付きpoolが正確に1件必要で、存在判定にその名前を使います。空・複数・名前のないpoolはfail closed、preseed=nullならguardを作りません。image aliasは現行sourceと同じ`server-dotfiles-${name}`へ固定します。権限・pool/device・network等はconsumerの設定です。`networking.nftables.enable` は共有既定true。

## 設定例

空の環境でdefault poolだけを初期化する例です。guest定義がなければstateDirは不要です。

```nix
{
  modules.incus = {
    enable = true;
    preseed.storage_pools = [ { name = "default"; driver = "dir"; } ];
  };
}
```

既存pool/profileを使い、imageから不足guestを作成する例です。archiveを実際の取得済みimageへ置換し、default profileにroot disk/network等を用意してください。

```nix
{
  modules.incus = {
    enable = true;
    stateDir = "/srv/incus-provision";
    containers.devcon = {
      metadata = ./images/devcon-metadata.tar.xz;
      rootfs = ./images/devcon-rootfs.squashfs;
      launchConfig = {
        profiles = [ "default" ];
        config = { "limits.memory" = "4GiB"; };
        devices = {
          work = {
            type = "disk";
            source = "/srv/work";
            path = "/work";
          };
        };
      };
      managedDeviceNames = [ "work" ];
    };
  };
}
```

## 既存guestの明示的rebuild

```nix
modules.incus.rebuild.flakeFile = "/home/admin/server-dotfiles/flake.nix";
```

`flake.nix`とlockを含むcheckoutはconsumerが用意します。runtime pathを参照し、checkout自体をpackageへコピーしません。`containers.<name>`と`nixosConfigurations.<name>`の名前を一致させます。

```sh
container-rebuild build desktop --max-jobs 2 --cores 2
container-rebuild dry-activate desktop
container-rebuild switch desktop
container-rebuild test development
container-rebuild boot development
container-rebuild list-generations desktop
container-rebuild switch desktop --rollback
```

- actionは`build`、`dry-build`（`dry-run`も同義）、`dry-activate`、`test`、`switch`、`boot`、`list-generations`。rollbackは`dry-activate/test/switch/boot`で指定可能です。
- buildは呼出ユーザーで実行し、lockは更新しません。`build/dry-build`はguestへimport/適用しません。通常はsudo不要で、適用にはlocal Incus管理権限が必要です。権限追加・root SSH・Nix trusted-users変更は行いません。
- local daemon/default projectの宣言済みRunning containerだけへ適用します。選択したflake構成も`boot.isContainer = true`を要求します。作成・起動・停止・device/image/alias同期はしません。未知名、Stopped、VM、host用flake構成は拒否します。
- 適用時はmissing closureだけをguest rootへstream importし、guestの標準`nixos-rebuild <action> --store-path`でprofile/generationを管理します。export/import/build失敗時は適用しません。ホストのsystem profileは変更しません。
- `test`は一時適用、`switch`はprofile更新＋即時適用、`boot`はprofile更新のみ。`dry-activate`はstore importと変更予告までです。HMはguestのOS適用に含まれます。新規作成用image更新とは別操作です。
- wrapperに自動dry-activate確認や自動rollbackはありません。`switch`前に`dry-activate`と復旧経路を確認してください。世代rollbackで可変DB/stateは戻りません。
- package関数は`attopkgs.container-rebuild { flakeFile = ".../flake.nix"; containers = [ "desktop" ]; }`。Incus clientはmoduleがnative `virtualisation.incus.clientPackage`を渡します。

## 設定の注意

- preseedはpoolの存在でskipするcreate-only guardです。poolがあることはnetwork/profile等のbootstrap完了の証明ではなく、部分初期化を修復しません。
- daemon/parser errorでは初期化しません。失敗原因を確認してから再実行します。
- 既存instanceのlaunch設定は変更せず、定義から消したguestも削除しません。guest更新/rebuild/削除はconsumerで明示的に行います。
- `managedDeviceNames` だけは毎回upsertします。既存deviceでは指定された非type propertyだけ更新し、type・省略property・listから消えたdeviceは再構成/削除しません。
- image cacheはsource path基準です。同じpathのfile内容変更は検出せず、image更新で既存guestをrebuildしたり旧imageを削除したりしません。
- privileged、root disk容量、physical storage、WireGuard、image供給元はconsumerの責務です。image pathには秘密を含めません。
- LVMの既存構成では必要に応じて `initrdKernelModules = [ "dm_thin_pool" ]; preseedKernelModules = [ "dm_thin_pool" ]; provisionKernelModules = [ "dm_snapshot" "dm_thin_pool" ];` を指定します。共有側がpreload処理を所有し、consumerは必要なmodule名だけを渡します。既存pool/VG/diskを再初期化する機能ではありません。
- `stateDir` は永続stamp保存先でbackupではありません。保存先の変更で既存cacheの記録を失わないよう、現行pathを保持します。
- Incusの管理権限は強いhost権限です。一般ユーザーのgroup・管理API公開は利用側で安全に設定してください。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/incus/default.nix)
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/incus/nixos.nix)
- [provision.py](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/incus/provision.py)
- [rebuild.py](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/incus/rebuild.py)、[package](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/container-rebuild.nix)
- [module fixture](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/container-rebuild.nix)、[rootless CLI sandbox](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/incus/test-rebuild.py)
