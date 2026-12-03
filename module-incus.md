# incus

Incus hostを用意し、宣言済みguest（KVM VM・system container）の作成・起動・停止・削除・OS更新を `guest` CLIで明示的に行います。host activationはimage build・guest作成・起動・停止をしません。scope: NixOS。native Incus / nftablesを使い、別のhost/guest台帳は持ちません。

## Package

既定はnative Incus LTS。新しいGPU機能が必要なら `modules.incus.package = pkgs.incus;` を選び、同じpackageのclientをcredential配送・CLIに使います。guestのversionは `rebuild.flake` のguest設定から決まり、自動更新しません。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.incus.enable` | boolean | `false` | Whether to enable shared Incus host and guest CLI. |
| `modules.incus.guests.<name>.credentialFiles.<name>.group` | string matching the pattern [a-z_][a-z0-9_-]*[$]? | `"root"` | Guest group of the delivered file and its dedicated parent directory. |
| `modules.incus.guests.<name>.credentialFiles.<name>.mode` | string matching the pattern 0[0-7]{3} | `"0600"` | Delivered file mode. |
| `modules.incus.guests.<name>.credentialFiles.<name>.owner` | string matching the pattern [a-z_][a-z0-9_-]*[$]? | `"root"` | Guest user owning the delivered file and its dedicated parent directory. |
| `modules.incus.guests.<name>.credentialFiles.<name>.source` | string | — | Host runtime path of the credential. |
| `modules.incus.guests.<name>.credentialRestartUnits` | list of string matching the pattern [^[:space:]/]+\.service | `[ ]` | Guest service units restarted after all credentialFiles are delivered. Rotation must restart incus-guest-credentials-&lt;name&gt;.service on the host. |
| `modules.incus.guests.<name>.launchConfig` | attribute set of (JSON value) | `{ }` | Native Incus launch stdin configuration, including any profiles, config and devices. No privilege, disk or network defaults are added. This is used only when guest boot creates a missing instance.  |
| `modules.incus.guests.<name>.managedDeviceNames` | list of non-empty string | `[ ]` | Opt-in devices from launchConfig.devices to upsert on every guest boot and applying guest rebuild. Existing devices receive only the supplied non-type properties: their type and omitted properties are not reconciled. Devices outside this list, including removed entries, are left alone.  |
| `modules.incus.guests.<name>.type` | one of "virtual-machine", "container" | — | Incus instance type. The flake configuration must match: containers set boot.isContainer, VMs enable the Incus agent. |
| `modules.incus.initrdKernelModules` | (attribute set of boolean) or (list of string) convertible to it | `[ ]` | Kernel modules loaded in initrd when Incus is enabled. |
| `modules.incus.package` | package | `<derivation incus-lts-7.0.2-unstable-2026-11-27>` | Incus daemon package, using the native default (incus-lts). Select pkgs.incus for newer features such as native-context GPUs. The native client default follows this package. |
| `modules.incus.preseed` | null or (open submodule of (YAML 1.1 value)) | `null` | Native Incus bootstrap configuration. Exactly one named storage pool is required; the existing target pool skips all bootstrap, without reconciliation. Other pools without the target fail closed until explicitly migrated. |
| `modules.incus.preseedKernelModules` | list of non-empty string | `[ ]` | Kernel modules loaded with modprobe before a non-skipped Incus preseed run. |
| `modules.incus.rebuild.flake` | null or string matching the pattern [^#[:space:]]+ | `null` | Flake reference without an attribute (a registry alias, git+https URL or path:) whose nixosConfigurations of the same names the guest CLI builds creation images and guest systems from; required when guests are declared. The latest revision is fetched on every build; `guest NAME rebuild ACTION FLAKE` or `--flake` overrides it. |

<!-- attos-options:end -->

```nix
modules.incus = {
  enable = true;
  rebuild.flake = "git+https://git.example.com/admin/dotfiles";
  guests.worker = {
    type = "virtual-machine";
    launchConfig = { profiles = [ "default" ]; };
    credentialFiles."/var/lib/worker/token.env" = "/run/secrets/worker.env";
    credentialRestartUnits = [ "worker.service" ];
  };
  guests.box = {
    type = "container";
    launchConfig = {
      profiles = [ "default" ];
      config."security.nesting" = "true";
    };
  };
};
```

consumerは `nixosConfigurations.<name>` にnative `maintainers/scripts/incus/incus-virtual-machine-image.nix`（VM）または `incus-container-image.nix`（container）を含め、account・root初期password lock・SSH公開鍵・hardware/storage/network・secret供給/権限/rotationを所有します。guest名と `nixosConfigurations.<name>` を一致させます。launchConfigに `boot.autostart` を書かなければ、host起動時はIncusが前回の起動/停止状態を復元します。

VMはguest RAMをhostに確保し、guestが解放したページは既定ではhostへ返りません。必要なら `raw.qemu.conf` で `[device "qemu_balloon"]` に `free-page-reporting = "on"` を加えます。containerはhost kernelを共有し、使用分だけRAMを消費します（`limits.memory` は上限）。containerでNix sandboxを使う場合は `security.nesting=true` を指定します。privileged containerはmoduleでは強制も禁止もしません。

## 初期化とcredential配送

- preseed指定時は名前付きstorage poolが正確に1件必要（`incus-preseed`のExecConditionで`guest preseed-condition <pool>`が判定）。指定poolが既存なら全preseedをskipし、欠けたprofile/networkは修復しません。別poolだけが存在する場合はfail closed。preseed=nullではguardを作りません。
- 宣言と異なるtypeの同名instanceは拒否し、変換/削除しません。既存guestのlaunch設定は保持し、宣言を消してもguestは削除しません。
- `managedDeviceNames`だけは供給された非type propertyをupsertします。type・省略property・削除したdevice名は変更しません。
- `incus-guest-credentials-<name>.service`（`guest <name> deliver-credentials`）は対象guestが無い・Stoppedなら何もせず終了し、別typeの同名instanceはerrorにし、Runningなら`incus exec`が利用可能になるまで再試行して、credentialをroot:root 0600でatomic配置します。専用parentは新規root:root 0700、既存parentは同じowner/modeが必要で変更しません。共有system directory・dot path segmentsは拒否します。
- rotation時はconsumerがhostのcredential供給を更新し、配送unitを明示的に再起動します。
- pool/VG/diskのresetは通常activationにもCLIにも含めません。guestの削除は `guest <name> delete` の明示的な確認だけで行います。

## 人が供給する初期認証

```sh
guest worker passwd developer
guest worker push-file developer /private/server.env code-server/server.env --system-unit code-server.service
guest worker push-file developer /private/paseo.env paseo/daemon.env --user-unit paseo-daemon.service
guest worker push-file developer /private/pi-auth.json .pi/agent/auth.json
```

- 宣言済み・Runningのguestだけ、local/default限定。Incus管理権限があればhost sudo不要です。guest/image作成・起動・停止・profile更新はしません（`guest <name> boot` で起動します）。
- `passwd`はTTYで初期passwordを設定します。既存passwordは保持し、lock済みの既存hashも上書きしません。passwordを引数やpipeに入れません。標準login UID範囲（1000以上）かつlogin shellを持つaccount向けで、root/system accountは対象外です。
- `push-file`は0600以下のprivate regular fileだけを読み、guest userのUID/GIDでhome内へ0600でatomic配置します。source symlink、絶対/ドットdestination、home外へのsymlinkは拒否。新規parentは0700、既存directoryのowner/modeは変更しません。
- 既存fileは上書きせず、serviceも変更しません。新規配送時だけ、明示指定したsystem/user unitを`start`します。認証rotation用のcommandではありません。
- 初回OAuthなど本人確認はアプリのCLI/UIで行います。復元する既存auth fileはprivate file配送を使えます。host Age identityはguestへ渡しません。

## guestの操作（`guest` CLI）

```sh
guest worker boot
guest worker stop
guest worker delete
guest worker rebuild
guest worker rebuild build --max-jobs 1 --cores 1
guest worker rebuild dry-activate
guest worker rebuild boot
guest worker rebuild list-generations
guest worker rebuild switch --rollback
guest worker rebuild switch path:/path/to/checkout   # 別のflake（FLAKE、--flakeでも可）
guest worker rebuild build --override-input MODULE path:/path/to/checkout
```

- `boot`: guestが無ければ `rebuild.flake`（`--flake` で上書き可）の `nixosConfigurations.<name>.config.system.build.metadata` と、VMなら `qemuImage`、containerなら `squashfs` をbuildしてimportし、`launchConfig` で作成・起動します。作成に使ったIncus imageはその場で削除し、build結果はGC rootに残しません。既存guestは `managedDeviceNames` をupsertしてから、Stoppedなら起動します。`incus exec` の応答を待ち、新たに起動した場合は `incus-guest-credentials-<name>.service` を再起動してcredentialを配送します（rootでない場合はsudoで再起動する）。
- `stop`: guestをshutdownします。
- `delete`: Stoppedのguestだけを対象に、TTYでguest名を入力して確認した後、guestとvolumeを削除します。
- `rebuild [action]`: actionの既定は`switch`。`build`、`dry-build`（`dry-run`も同義）、`dry-activate`、`test`、`switch`、`boot`、`list-generations`を選べます。適用するaction（`dry-activate/test/switch/boot`）では先に`boot`と同じ処理でguestを用意・起動します。`--rollback`はbuildせずguestの前世代を使い、guestが無い場合は拒否します。`list-generations`はRunningのguestだけが対象です。
- buildは呼出userで実行し、lockを更新しません。`build/dry-build`はguestへimport/適用しません。操作にはlocal Incus管理権限が必要で、root SSH・host trusted-users等は変更しません。
- 選択flakeが宣言typeと一致すること（containerは `boot.isContainer`、VMは非containerかつIncus agent）を要求し、未知名やhost用flakeは拒否します。guest execはNixOSのPATHを明示します。
- missing closureだけrootへstream importし、guest標準 `nixos-rebuild <action> --store-path` を使います。import/build失敗時は適用せず、host profileは変更しません。HMはOS適用に含みます。
- 自動rollback/自動停止はありません。launchConfigの変更は既存guestへ反映しないため、`incus config set` で別途更新します。typeを変える場合は、既存instanceを改名・退避してから新しいguestを作り、可変データを移します。

## 実装

- [module](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/incus): option、`guest`のwrapper（`--config`とPATH）、preseed guard・credential配送unit。
- [guest package](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/gu/guest): 標準libraryだけのGo実装（`go vet`・`go test`をbuild時に実行）。guest操作、`passwd`・`push-file`、`deliver-credentials`、`preseed-condition`。
