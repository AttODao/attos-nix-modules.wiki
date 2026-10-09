# incus

宣言済みimageから不足するKVM VMだけを作成します。scope: NixOS。native Incus / nftablesを使い、別のhost/guest台帳は持ちません。[共通設定と対象範囲](Home)も参照してください。

## Package

Incus server/client、QEMU、Pythonはconsumerのnixpkgsに依存します。既定はnative Incus LTS。新しいGPU機能が必要なら `modules.incus.package = pkgs.incus;` を選び、同じpackageのclientをprovisioning・credential配送・CLIに使います。guestのversionはconsumerのmetadata/qcow2から決まり、自動更新しません。

## 設定項目

| `modules.incus` | 型・既定値 | 内容 |
| --- | --- | --- |
| `enable` | bool、false | Incus有効化 |
| `package` | native package型・native既定 | daemon/clientの供給元 |
| `preseed` | native preseed型、null | storage/network/profileのcreate-only bootstrap |
| `initrdKernelModules` | kernel module名list、`[]` | initrd preload |
| `preseedKernelModules` | 非空文字列list、`[]` | preseed直前のmodprobe |
| `provisionKernelModules` | 非空文字列list、`[]` | VM provision直前のmodprobe |
| `stateDir` | null / runtime絶対path文字列、null | VM宣言時に必須。image stamp保存先で、backupではない |
| `rebuild.flakeFile` | null / runtime絶対path文字列、null | `flake.nix`を指定すると`vm-rebuild`をinstall。VM宣言が必要 |
| `virtualMachines` | instance名をキーにしたattrs、`{}` | create-only VM定義。非空なら`vm-bootstrap`もinstall |
| `virtualMachines.<name>.metadata` | Nix path、必須 | metadata archive、または`tarball/*.tar.xz`を含むimage output |
| `virtualMachines.<name>.disk` | Nix path、必須 | qcow2、または1つの`*.qcow2`を含むimage output |
| `virtualMachines.<name>.launchConfig` | JSON値のattrs、必須 | native launch設定。profiles/config/devices等。秘密を含めない |
| `virtualMachines.<name>.managedDeviceNames` | 非空文字列list、`[]` | launchConfig.devicesから継続upsertするdevice名 |
| `virtualMachines.<name>.credentialFiles` | guest絶対path → host runtime絶対path文字列のattrs、`{}` | root-owned credential配送 |
| `virtualMachines.<name>.credentialRestartUnits` | `.service`名list、`[]` | credential配送後に再起動。credentialFilesが必要 |

```nix
modules.incus = {
  enable = true;
  stateDir = "/srv/incus-stamps";
  rebuild.flakeFile = "/home/admin/dotfiles/flake.nix";
  virtualMachines.worker = {
    metadata = ./images/worker-metadata.tar.xz;
    disk = ./images/worker.qcow2;
    launchConfig = { profiles = [ "default" ]; };
    credentialFiles."/var/lib/worker/token.env" = "/run/secrets/worker.env";
    credentialRestartUnits = [ "worker.service" ];
  };
};
```

consumerはnative `virtualisation/incus-virtual-machine.nix` によるimageを用意し、account・root初期password lock・SSH公開鍵・hardware/storage/network・secret供給/権限/rotationを所有します。guest名と `nixosConfigurations.<name>` を一致させます。

## 初期化とcredential配送

- preseed指定時は名前付きstorage poolが正確に1件必要。指定poolが既存なら全preseedをskipし、欠けたprofile/networkは修復しません。別poolだけが存在する場合はfail closed。preseed=nullではguardを作りません。
- imageはlocal daemon/default projectへmetadata + qcow2でimportし、`--vm`で作成。同名containerは拒否し、変換/削除しません。既存VMのlaunch設定は保持し、宣言を消しても削除しません。
- image aliasは `server-dotfiles-<name>`。source pathとalias fingerprint/typeをstampし、partial import後のretryは既存fingerprintを再利用します。同一pathのmutable file内容変更はcache検出対象外なのでimmutable image pathを使用してください。
- `managedDeviceNames`だけは供給された非type propertyをupsertします。type・省略property・削除したdevice名は変更しません。実機device更新は影響を確認して明示的に行います。
- `incus-vm-credentials-<name>.service` はagentが利用可能になるまで再試行し、credentialをroot:root 0600でatomic配置します。専用parentは新規root:root 0700、既存parentは同じowner/modeが必要で変更しません。共有system directory・dot path segmentsは拒否します。
- rotation時はconsumerがhostのcredential供給を更新し、配送unitを明示的に再起動します。hostのAge identityやsecret内容をimage/Nix式/store/logへ入れません。
- pool/VG/diskのreset・VM停止/再作成は通常activationにも下記CLIにも含めません。破壊的移行はconsumerが別途許可・手順を用意します。

## 人が供給する初期認証

```sh
vm-bootstrap worker passwd developer
vm-bootstrap worker file developer /private/server.env code-server/server.env --system-unit code-server.service
vm-bootstrap worker file developer /private/paseo.env paseo/daemon.env --user-unit paseo-daemon.service
vm-bootstrap worker file developer /private/pi-auth.json .pi/agent/auth.json
```

- 宣言済み・RunningのVMだけ、local/default限定。Incus管理権限があればhost sudo不要です。VM/image作成・起動・停止・profile更新はしません。
- `passwd`はTTYで初期passwordを設定します。既存passwordは保持し、lock済みの既存hashも上書きしません。passwordを引数やpipeに入れません。標準login UID範囲（1000以上）かつlogin shellを持つaccount向けで、root/system accountは対象外です。
- `file`は0600以下のprivate regular fileだけを読み、guest userのUID/GIDでhome内へ0600でatomic配置します。source symlink、絶対/ドットdestination、home外へのsymlinkは拒否。新規parentは0700、既存directoryのowner/modeは変更しません。
- 既存fileは上書きせず、serviceも変更しません。新規配送時だけ、明示指定したsystem/user unitを`start`します。認証rotation用のcommandではありません。
- 初回OAuth、SunshineのUI初期認証、Moonlight pairingなど本人確認はアプリのCLI/UIで行います。復元する既存auth fileはprivate file配送を使えます。host Age identityはVMへ渡しません。

## 既存VMの明示的rebuild

```sh
vm-rebuild build worker --max-jobs 1 --cores 1
vm-rebuild dry-activate worker
vm-rebuild switch worker
vm-rebuild boot worker
vm-rebuild list-generations worker
vm-rebuild switch worker --rollback
vm-rebuild build worker --override-input MODULE path:/path/to/checkout
```

- actionは`build`、`dry-build`（`dry-run`も同義）、`dry-activate`、`test`、`switch`、`boot`、`list-generations`。rollbackは`dry-activate/test/switch/boot`で指定可能です。
- buildは呼出userで実行し、lockを更新しません。`build/dry-build`はguestへimport/適用しません。適用にはlocal Incus管理権限が必要で、root SSH・host trusted-users等は変更しません。
- 宣言済みRunning KVM VMとagentを検査し、選択flakeもVM/agent設定を要求します。未知名、Stopped、container、host用flakeは拒否。guest execはNixOSのPATHを明示します。
- missing closureだけrootへstream importし、guest標準 `nixos-rebuild <action> --store-path` を使います。import/build失敗時は適用せず、host profileは変更しません。
- `switch`はprofile更新＋即時適用、`boot`は次回起動用profileだけ。`test`は一時適用、`dry-activate`はimport＋変更予告。HMはOS適用に含み、image更新とは別です。
- 自動rollback/自動停止はありません。`switch`前にdry-activateとconsole等の復旧経路を確認します。rollbackはDB・認証・可変stateを戻しません。

## 実装と検査

- [module](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/incus)
- [vm-rebuild package](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/vm-rebuild.nix)
- [vm-bootstrap package](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/vm-bootstrap.nix)
- [module fixture](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/server-shared-inputs.nix)

```sh
python3 modules/incus/test-provision.py
python3 modules/incus/test-rebuild.py
python3 modules/incus/test-bootstrap.py
```

テストはmock/temp-onlyで、実際のVM・認証・unitを変更しません。build成功はagent/SSH/GPU/encoding/streamingの実機検証ではありません。Incus管理権限は強いhost権限なので、group/API公開とconsole経路をconsumerで安全に管理してください。
