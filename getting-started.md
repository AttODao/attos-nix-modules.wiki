# 新しい環境の作成手順

共有側は機能設定・依存・Home Manager（HM）の組み込み・package引数を担当し、利用側はhardware・ユーザー・秘密・永続データを所有します。

## 1. flakeと入口

```nix
# flake.nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    shared = {
      url = "git+https://git.attodao.cc/AttODao/attos-nix-modules.git?ref=main";
      inputs.nixpkgs.follows = "nixpkgs";
    };
  };

  outputs = { nixpkgs, shared, ... }: {
    nixosConfigurations.node-a = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [
        shared.nixosModules.default
        ./hardware/node-a.nix
        ./common.nix
        ./node-a.nix
      ];
    };
  };
}
```

- 入口は各NixOS構成で一度だけimportします（`nixos.default` は別名）。個別module import・HM module import・standalone HM出力は不要です。
- URLの `?ref=main` は省略しません。初回に `nix flake lock` し、共有側の更新は `nix flake update shared` だけで行います。共有側のinput・package・imageは週次の自動PR（手動merge）で更新されるため、利用側はmerge後に自身の更新（任意で週次の自動PR）でpinを上げます。CIはbuildしないため、各ホストは `sudo nixos-rebuild switch --refresh --flake git+https://<forge>/<owner>/<repo>` のように自身でbuild・適用します。利用側のホストを共有側のCI（PRごとの `pr-check.yml` と週次の更新PR）で評価させるには、attos-nix-modulesの `.forgejo/consumers` に `owner/repo:host,host` の行を足します。利用側repoにも同じ形の `pr-check.yml`（全ホストの `toplevel.drvPath` 評価と `nix flake check --no-build`）を置くと、利用側のPRも評価されます。週次の更新jobでは `nix run --inputs-from . attos-nix-modules#attos-ci` で、lockが固定するrevisionの `attos-ci` を使います。
- 共有flakeのnixpkgsは `packages` / `legacyPackages` 出力専用です。moduleの通常package・`attopkgs`・HMは各ホストの `pkgs` で構築されます（`useGlobalPkgs` / `useUserPackages`）。`follows` はlockのnixpkgs重複を避けるためです。
- HMは共有flakeが固定したraw source（`640725978b99076e18e069f6e7d2959124584f8f`）を使います。別のHM inputは追加しません。

## 2. ホスト・ユーザー

```nix
# common.nix
{ lib, pkgs, ... }:
{
  system.stateVersion = "26.05";
  users.users.alice = {
    isNormalUser = true;
    shell = pkgs.zsh;
  };
  modules.home-manager = {
    users = [ "alice" ];
    backupFileExtension = "backup";
  };
  home-manager.users.alice.home.stateVersion = "26.05";
  nixpkgs.config.allowUnfreePredicate =
    pkg: builtins.elem (lib.getName pkg) [ "claude-code" "context-mode" ];
  modules.zsh.enable = true;
}
```

- `networking.hostName` は公開サービスの `host` 照合に使うため、各ホストで明示します。
- ユーザー作成・group/sudo・shell・lingerは利用側で宣言します。`modules.home-manager.users` は宣言済みのユーザーだけを受け付けます。
- HM設定は全HMユーザーへ適用されます。固定port（Paseo 6767等）や固定account/deviceを使うmoduleは、ユーザーが複数のホストで競合しないようにします。
- unfreeは使うmoduleが必要とするlicenseだけ許可します（例: Pi・Claude Codeの `context-mode`、`claude-code`）。

## 3. 機能と公開サービスの配置

- 一般機能は `modules.<name>.enable`。依存は自動で有効になり、依存先へ通常代入で `false` を書くと競合します。
- 公開サービスは全ホスト共通の `common.nix` に `modules.public-services."<FQDN>".<service>` として書き、`host` に所有OSの `networking.hostName` を指定します。各ホストは同じ一覧を読み、`host` が一致するOSだけが実体を起動します。
- HTTPサービスは `backendUrl` が必須です。所有OSはこの `http://<address>:<port>` でnative serviceをlisten（Dockerサービスではcontainerをpublish）し、gatewayのTraefikがそこへ転送します。
- 管理外のendpointだけを登録する場合は `deploy = false`。別ホストのrecordを `false` にはしません。
- localhostだけで使う場合は対応serviceの `modules.<service>` を使います。詳細は[公開サービスAPI](module-public-services)。

## 4. 秘密と永続データ

- 秘密は復号後のruntime絶対パス文字列（例: `"/run/secrets/..."`）で渡します。復号・owner/mode・読取権限・rotation時の再起動は利用側で用意します。
- SOPSの既定はactivation時の復号です。`sops-install-secrets.service` は `sops.useSystemdActivation = true` のときだけ存在するため、それ以外で依存unitに指定しません。
- `ConditionPathExists` / `LoadCredential` を使うunitは、ファイルが揃うまでskipされるだけで復号はしません。Hermes・Paseo・code-server等は初回に手動でruntime fileを置きます。
- Pi・Claude Code・Paseoの認証と履歴、各サービスの `dataDir` は利用側でbackupします。Incusのguest・storageも利用側でbackupします。

## 5. サービス固有の前提

- Groupwareは同じホストのMailserverを有効にします。受信accountにはruntime bcryptの `hashedPasswordFile` が必要です。
- MailserverのRspamdは `127.0.0.1:53` の `kresd@1.service` を前提にします。`modules.dns` はdnsmasqでkresdを作らないため、Knot Resolverを別に用意するか、Rspamdのresolverを合わせます。
- Incusの `launchConfig` とimageはstoreへ入るため秘密を含めません。preseedは指定poolが既にあると全体をskipし、guest（VM・container）の作成・起動・停止・OS更新は `guest` CLIで行います（[Incus](module-incus)）。
- Paseoは毎起動 `~/paseo/config.json` を置換し、env fileとlingerは利用側で用意します。
- SSH clientの生成configはactivationで置換されます。追加設定は標準HMへ書きます。

- [Strata](module-strata)はboot時には起動せず、greeterの`Strata (API only)`か、デスクトップのターミナルの`strata-headless start`から起動します。GPU・VT・既存account、power button用の`input` group、root:root 0400の`apiKeyFile`、`/data`へmountする保存先をconsumerが用意します。Dockerのport publishはhost firewallを迂回するため、backendへの到達性も別途制限します。
- greeterでのHyprlandは共有既定packageでは`Hyprland (uwsm-managed)`のみです。通常の`Hyprland` entryは出しません。
- private HTTPをサービス別に広げるときは公開recordの`privateExtraNetworks`を使います（`private = true`必須）。global baselineを維持し、TCP/UDPには適用しません。詳細は[公開サービスAPI](module-public-services)。

## 6. 評価

```sh
nix flake check --no-build --no-write-lock-file .
nix eval --no-write-lock-file --raw '.#nixosConfigurations.HOST.config.system.build.toplevel.drvPath'
nix eval --no-write-lock-file --raw '.#nixosConfigurations.HOST.config.home-manager.users.USER.home.activationPackage.drvPath'
```

未commitの共有repoを使う場合は `--override-input shared "path:$(realpath ../attos-nix-modules)"` を付けます。共有repoにテストはありません。
