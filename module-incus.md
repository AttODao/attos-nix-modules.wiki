# incus

Incus hostを用意し、宣言済みKVM VMの作成・起動・停止・削除・OS更新を `vm` CLIで明示的に行います。host activationはimage build・VM作成・起動・停止をしません。scope: NixOS。native Incus / nftablesを使い、別のhost/guest台帳は持ちません。

## Package

既定はnative Incus LTS。新しいGPU機能が必要なら `modules.incus.package = pkgs.incus;` を選び、同じpackageのclientをcredential配送・CLIに使います。guestのversionは `rebuild.flakeFile` のguest設定から決まり、自動更新しません。

## 設定項目

| `modules.incus` | 型・既定値 | 内容 |
| --- | --- | --- |
| `enable` | bool、false | Incus有効化 |
| `package` | native package型・native既定 | daemon/clientの供給元 |
| `preseed` | native preseed型、null | storage/network/profileのcreate-only bootstrap |
| `initrdKernelModules` | kernel module名list、`[]` | initrd preload |
| `preseedKernelModules` | 非空文字列list、`[]` | preseed直前のmodprobe |
| `rebuild.flakeFile` | null / runtime絶対path文字列、null | VM宣言時に必須（宣言なしでは指定不可）。`vm` CLIがimageとguest systemをbuildする `flake.nix` |
| `virtualMachines` | instance名をキーにしたattrs、`{}` | `vm` CLIで管理するVM定義。非空なら`vm`をinstall |
| `virtualMachines.<name>.launchConfig` | JSON値のattrs、必須 | native launch設定。profiles/config/devices等。秘密を含めない |
| `virtualMachines.<name>.managedDeviceNames` | 非空文字列list、`[]` | `vm boot`・適用する`vm rebuild`のたびにlaunchConfig.devicesからupsertするdevice名 |
| `virtualMachines.<name>.credentialFiles` | guest絶対path → host runtime絶対path文字列のattrs、`{}` | root-owned credential配送 |
| `virtualMachines.<name>.credentialRestartUnits` | `.service`名list、`[]` | credential配送後に再起動。credentialFilesが必要 |

```nix
modules.incus = {
  enable = true;
  rebuild.flakeFile = "/home/admin/dotfiles/flake.nix";
  virtualMachines.worker = {
    launchConfig = { profiles = [ "default" ]; };
    credentialFiles."/var/lib/worker/token.env" = "/run/secrets/worker.env";
    credentialRestartUnits = [ "worker.service" ];
  };
};
```

consumerは `nixosConfigurations.<name>` にnative `maintainers/scripts/incus/incus-virtual-machine-image.nix` を含め、account・root初期password lock・SSH公開鍵・hardware/storage/network・secret供給/権限/rotationを所有します。guest名と `nixosConfigurations.<name>` を一致させます。launchConfigに `boot.autostart` を書かなければ、host起動時はIncusが前回の起動/停止状態を復元します。

## 初期化とcredential配送

- preseed指定時は名前付きstorage poolが正確に1件必要（`incus-preseed`のExecConditionで`vm preseed-condition <pool>`が判定）。指定poolが既存なら全preseedをskipし、欠けたprofile/networkは修復しません。別poolだけが存在する場合はfail closed。preseed=nullではguardを作りません。
- 同名containerは拒否し、変換/削除しません。既存VMのlaunch設定は保持し、宣言を消してもVMは削除しません。
- `managedDeviceNames`だけは供給された非type propertyをupsertします。type・省略property・削除したdevice名は変更しません。
- `incus-vm-credentials-<name>.service`（`vm <name> deliver-credentials`）は対象VMが無い・Stoppedなら何もせず終了し、同名containerはerrorにし、Runningならagentが利用可能になるまで再試行して、credentialをroot:root 0600でatomic配置します。専用parentは新規root:root 0700、既存parentは同じowner/modeが必要で変更しません。共有system directory・dot path segmentsは拒否します。
- rotation時はconsumerがhostのcredential供給を更新し、配送unitを明示的に再起動します。
- pool/VG/diskのresetは通常activationにもCLIにも含めません。VMの削除は `vm <name> delete` の明示的な確認だけで行います。

## 人が供給する初期認証

```sh
vm worker passwd developer
vm worker push-file developer /private/server.env code-server/server.env --system-unit code-server.service
vm worker push-file developer /private/paseo.env paseo/daemon.env --user-unit paseo-daemon.service
vm worker push-file developer /private/pi-auth.json .pi/agent/auth.json
```

- 宣言済み・RunningのVMだけ、local/default限定。Incus管理権限があればhost sudo不要です。VM/image作成・起動・停止・profile更新はしません（`vm <name> boot` で起動します）。
- `passwd`はTTYで初期passwordを設定します。既存passwordは保持し、lock済みの既存hashも上書きしません。passwordを引数やpipeに入れません。標準login UID範囲（1000以上）かつlogin shellを持つaccount向けで、root/system accountは対象外です。
- `push-file`は0600以下のprivate regular fileだけを読み、guest userのUID/GIDでhome内へ0600でatomic配置します。source symlink、絶対/ドットdestination、home外へのsymlinkは拒否。新規parentは0700、既存directoryのowner/modeは変更しません。
- 既存fileは上書きせず、serviceも変更しません。新規配送時だけ、明示指定したsystem/user unitを`start`します。認証rotation用のcommandではありません。
- 初回OAuth、SunshineのUI初期認証、Moonlight pairingなど本人確認はアプリのCLI/UIで行います。復元する既存auth fileはprivate file配送を使えます。host Age identityはVMへ渡しません。

## VMの操作（`vm` CLI）

```sh
vm worker boot
vm worker stop
vm worker delete
vm worker rebuild
vm worker rebuild build --max-jobs 1 --cores 1
vm worker rebuild dry-activate
vm worker rebuild boot
vm worker rebuild list-generations
vm worker rebuild switch --rollback
vm worker rebuild build --override-input MODULE path:/path/to/checkout
```

- `boot`: VMが無ければ `rebuild.flakeFile` の `nixosConfigurations.<name>.config.system.build.{metadata,qemuImage}` をbuildしてimportし、`launchConfig` で作成・起動します。作成に使ったIncus imageはその場で削除し、build結果はGC rootに残しません。既存VMは `managedDeviceNames` をupsertしてから、Stoppedなら起動します。agentの応答を待ち、新たに起動した場合は `incus-vm-credentials-<name>.service` を再起動してcredentialを配送します（rootでない場合はpolkit認証が必要）。
- `stop`: VMをshutdownします。
- `delete`: StoppedのVMだけを対象に、TTYでVM名を入力して確認した後、VMとdiskを削除します。
- `rebuild [action]`: actionの既定は`switch`。`build`、`dry-build`（`dry-run`も同義）、`dry-activate`、`test`、`switch`、`boot`、`list-generations`を選べます。適用するaction（`dry-activate/test/switch/boot`）では先に`boot`と同じ処理でVMを用意・起動します。`--rollback`はbuildせずguestの前世代を使い、VMが無い場合は拒否します。`list-generations`はRunningのVMだけが対象です。
- buildは呼出userで実行し、lockを更新しません。`build/dry-build`はguestへimport/適用しません。操作にはlocal Incus管理権限が必要で、root SSH・host trusted-users等は変更しません。
- 選択flakeにVM/agent設定を要求し、未知名、container、host用flakeは拒否します。guest execはNixOSのPATHを明示します。
- missing closureだけrootへstream importし、guest標準 `nixos-rebuild <action> --store-path` を使います。import/build失敗時は適用せず、host profileは変更しません。HMはOS適用に含みます。
- 自動rollback/自動停止はありません。launchConfigの変更は既存VMへ反映しないため、`incus config set` で別途更新します。

## 実装

- [module](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/incus): option、`vm`のwrapper（`--config`とPATH）、preseed guard・credential配送unit。
- [vm package](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/vm/vm): 標準libraryだけのGo実装（`go vet`・`go test`をbuild時に実行）。VM操作、`passwd`・`push-file`、`deliver-credentials`、`preseed-condition`。
