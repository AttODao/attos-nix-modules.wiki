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
