# home-manager

全ホストへNixOS組み込みHome Managerを読み込み、共通設定・ユーザー一覧を管理し、`attopkgs` 引数をHMへ渡します。scope: NixOS + HM。機能ごとのHM設定は `sharedModules` で接続します。

## Packageとバージョン

| 対象 | バージョン・供給元 |
| --- | --- |
| Home Manager | raw source input（revisionは `flake.nix` の `home-manager` input） |
| custom package set | `flake.nix` の `nixosModules.default` が `packages/default.nix`（by-name自動登録）を利用ホストの `pkgs` で構築し、`attopkgs` として渡す。詳細は各機能ページ |

`home.stateVersion = "26.05"` は互換性の既定値で、HMのpackage versionではありません。

## 設定項目

| option | 型・既定値 | 説明 |
| --- | --- | --- |
| `modules.home-manager.users` | 非空文字列のlist、`[]` | HM管理対象の既存NixOSユーザー。重複不可 |
| `modules.home-manager.backupFileExtension` | null または非空文字列、`null` | 既存ファイルbackup suffix。標準 `home-manager.backupFileExtension` へmkDefaultで転送。nullはbackup無効 |
| `home-manager.users.<name>` | 標準HM user設定 | ユーザーごとの調整 |
| `home-manager.users.<name>.home.stateVersion` | 標準文字列、共有既定 `mkDefault "26.05"` | 既存ホストは移行前の値を保持 |

独自enableはありません。常時HMを組み込みます。`useGlobalPkgs` / `useUserPackages` はtrue、`attopkgs` は`nixosModules.default`がNixOSへ、このmoduleがHMへ自動供給します。

## 設定例

```nix
{
  users.users.alice.isNormalUser = true;
  users.users.bob.isNormalUser = true;
  modules.home-manager = {
    users = [ "alice" "bob" ];
    backupFileExtension = "backup"; # 必要な場合のみ
  };
  modules.foot.enable = true;
  home-manager.users.alice.home.stateVersion = "25.11";
  home-manager.users.bob.home.stateVersion = "25.11";
  home-manager.users.bob.programs.foot.settings.main.font = "monospace:size=14";
}
```

## 設定の注意

- 一般ユーザーは利用側で作成します。ホームとユーザー名はNixOS定義から導出します。
- HM機能にはNixOS側の `modules.<name>.enable` を使い、HM側に別のenableはありません。NixOSを使わない環境はstandalone HM用の `homeManager.<name>` で同じ `modules.*` を書きます（[導入手順の7](getting-started#7-standalone-home-manager)）。standaloneでは `modules/home-manager/standalone.nix` がNixOS側のmoduleを単独で評価して `osConfig` を作り、全機能の `home.nix` と共通helper（`home.nix`）を読みます。このmoduleのNixOS側の設定（ユーザー一覧・`home.stateVersion` の既定値・`useGlobalPkgs`）はstandaloneでは使いません。
- 全ユーザーへ同じ設定が配布されるため、Thunderbirdの固定account、Solaarのdevice、Paseoの固定portなどを確認してください。credentialは配布しません。
- HM revision変更とstateVersion変更は別作業です。

## 実装

- [modules/home-manager/default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/home-manager/default.nix)
- [modules/home-manager/standalone.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/home-manager/standalone.nix)（standalone HMの入口）
- [flake.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/flake.nix)
- [packages/default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/default.nix)
