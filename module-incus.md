# incus

Incusを有効化し、consumer定義から不足するinstanceだけを作成します。scope: NixOS。標準Incus / nftablesを使用し、独自のguest/host台帳は持ちません。

**公開状態:** 作業ツリーの新規module（本体未コミット）。[共通設定と対象範囲](Home)を参照してください。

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
| `stateDir` | null / runtime絶対path文字列、null | containersが非空なら必須。image source stamp保存先 |
| `initializePool` | null / 非空文字列、null | preseed指定時必須。preseedのstorage_poolsにあるpool名 |
| `containers` | instance名をキーにしたattrs、`{}` | create-only instance定義 |
| `containers.<name>.alias` | 非空文字列、既定なし | local image alias、remote参照ではない |
| `containers.<name>.metadata` | Nix path、既定なし | metadata archive、または `tarball/*.tar.xz` を含むimage output |
| `containers.<name>.rootfs` | Nix path、既定なし | rootfs archive、または1つの `*.squashfs` を含むimage output |
| `containers.<name>.launchConfig` | JSON値のattrs、既定なし | native Incus launch stdin設定。profiles/config/devices等 |
| `containers.<name>.managedDeviceNames` | 非空文字列のlist、`[]` | launchConfig.devices内のdeviceを継続upsertするopt-in list |

bootstrapは標準 `virtualisation.incus.preseed`。権限・pool/device・network等はconsumerの設定です。`networking.nftables.enable` は共有既定true。

## 設定例

空の環境でdefault poolだけを初期化する例です。guest定義がなければstateDirは不要です。

```nix
{
  modules.incus = {
    enable = true;
    initializePool = "default";
  };
  virtualisation.incus.preseed = {
    storage_pools = [ { name = "default"; driver = "dir"; } ];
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
      alias = "devcon-image";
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
- Incusの管理権限は強いhost権限です。一般ユーザーのgroup・管理API公開は利用側で安全に設定してください。

## 実装

本体未公開のため、実装リンクは本体push後に有効になります。

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/incus/default.nix)
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/incus/nixos.nix)
- [provision.py](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/incus/provision.py)
