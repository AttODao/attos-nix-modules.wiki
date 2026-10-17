# home-manager

全ホストへNixOS組み込みHome Managerを読み込み、共通設定・ユーザー一覧を管理し、`attopkgs` 引数をHMへ渡します。scope: NixOS + HM。機能ごとのHM設定は `sharedModules` で接続します。

## Packageとバージョン

| 対象 | バージョン・供給元 |
| --- | --- |
| Home Manager | source revision `acd21c5a3420a9d5fd0ed06299b10828267ef9ba` 固定、raw source input |
| HMで使う通常package | 利用ホストのnixpkgsに依存 |
| custom package set | `flake.nix` の `nixosModules.default` が `packages/default.nix`（by-name自動登録）を利用ホストの `pkgs` で構築し、`attopkgs` として渡す。詳細は各機能ページ |

`home.stateVersion = "26.05"` は互換性の既定値で、HMのpackage versionではありません。

## 設定項目

| option | 型・既定値 | 説明 |
| --- | --- | --- |
| `modules.home-manager.users` | 非空文字列のlist、`[]` | HM管理対象の既存NixOSユーザー。重複不可 |
| `modules.home-manager.backupFileExtension` | null または非空文字列、`null` | 既存ファイルbackup suffix。標準 `home-manager.backupFileExtension` へmkDefaultで転送。nullはbackup無効 |
| `home-manager.users.<name>` | 標準HM user設定 | ユーザーごとの調整。直接宣言したユーザーにも共通設定が適用される |
| `home-manager.users.<name>.home.stateVersion` | 標準文字列、共有既定 `mkDefault "26.05"` | 既存ホストは移行前の値を保持 |

独自enableはありません。常時HMを組み込みます。`useGlobalPkgs` / `useUserPackages` はtrue、`attopkgs` は`nixosModules.default`がNixOSへ、このmoduleがHMへ自動供給します。

## 設定例

[共通設定](Home)のflake importに加えて、NixOS側へ書きます。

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

- 一般ユーザーは利用側で作成します。root以外は `isNormalUser` / `isSystemUser` を明示する必要があります。ホームとユーザー名はNixOS定義から導出します。
- HM機能にはNixOS側のenableを使い、HM側に別enableやstandalone exportはありません。
- 全ユーザーへ同じ設定が配布されるため、Thunderbirdの固定account、Solaarのdevice、Paseoの固定portなどを確認してください。credentialは配布しません。
- backup suffixは標準HMで上書き可能です。既存backupとの衝突・データ保護はconsumerで確認します。backup設定は可変データの全面バックアップやrollbackの代わりではありません。
- HM revision変更とstateVersion変更は別作業です。ホストのlock更新・rebuildもWiki公開では実行されません。

## 実装

- [modules/home-manager/default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/home-manager/default.nix)
- [flake.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/flake.nix)
- [packages/default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/default.nix)
