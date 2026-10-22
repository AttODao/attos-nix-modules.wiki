# strata-desktop

StrataのRX 7000向けAppImageをNix packageとして全Home Manager（HM）ユーザーへ導入します。**Scope:** HM。自動依存moduleはなく、[API専用Strata](module-strata)も有効にしません。

## Packageとバージョン

`attopkgs.strata-desktop`は`appimageTools.wrapType2`でupstreamのAppImageを包装します。取得URL・version・hashは[package.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/st/strata-desktop/package.nix)を参照してください。対応platformは`x86_64-linux`のみです。

packageの`flavor`引数は既定`amd-rx7900`で、release表も現状この1種類（RX 7000向け）のみです。未対応flavorは評価時にエラーになります。API専用moduleのROCm image選択とは別で、Desktop用の他GPU flavorをmodule optionには公開しません。

AppImage同梱のdesktop entryをNixの`strata-desktop` wrapperへ向け、同梱iconを導入します。WebKitGTK・GTK・Node・Python・HIP engineはbundleを使い、AppImage FHSから除外されたsystem libraryは`appimageTools`に任せます。共有packageで別のWebKitGTKやROCmを追加しません。同梱PythonのOpenSSLはNixOSにない`/etc/ssl/cert.pem`とhash付き`/etc/ssl/certs`だけを見るため、FHS環境の`profile`で`SSL_CERT_FILE`を設定します（未設定時はhostの`/etc/ssl/certs/ca-certificates.crt`）。無いとmodel・engineの取得が`CERTIFICATE_VERIFY_FAILED`で失敗します。

## 設定項目

| option | 型・既定値 | 内容 |
| --- | --- | --- |
| `modules.strata-desktop.enable` | bool、false | 全HMユーザーの`home.packages`へ導入 |
| `modules.strata-desktop.sharePort` | null / port、null | アプリのLAN共有（`0.0.0.0`、アプリ内で起動ごとに有効化）が優先して使うport。packageの`sharePort`引数経由でFHS環境の`STRATA_SHARE_PORT`に設定する。nullはupstreamの選択（アプリのhost port + 1）。使用中なら次の空きportになる |

flavor・account・保存先・認証・updaterに関する独自optionはありません。`sharePort`はfirewallを開けません。到達させる送信元だけを利用側で許可し、共有の前にアプリでAPI keyを設定します。ユーザーごとのpackage調整には標準HM optionを使います。standalone HM exportはありません。

## 設定例

```nix
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  modules.strata-desktop.enable = true;
}
```

共有入口をimportし、HMのstateVersion等を既存環境に合わせて設定します。アプリケーションメニューまたは`strata-desktop`から起動します。AppImage binfmtの有効化は不要です。HMユーザーが空ならユーザー向けpackageは入りません。

## 更新・保存先・利用側の前提

- **管理するアプリ本体の更新はNix経由だけで行います。** 週次の`update/packages`がpackageの固定を更新し（API専用imageも同じ版へ揃える）、利用側inputを採用・適用します。Nix storeのインストールは不変で、アプリ内updaterで置換する運用はしません。
- このwrapperはupstreamの更新UIやcomponent/engine/model取得を無効化するpatch・設定を追加していません。アプリ内更新を試した際の具体的なUI挙動・download有無・エラーは未検証です。updaterが起動時に動くか、無効化switchがあるかもこの共有実装だけでは保証しません。
- model・認証・可変stateの保存先を共有moduleで指定・配置・移行しません。これらはアプリと利用者がruntimeで管理し、Nix側で宣言的に上書きしません。API専用moduleの`dataDir`を自動共有しません。API専用moduleとmodelを共有するには、アプリのmodels folderに`<dataDir>/Strata-data`を選びます（[Strata](module-strata)）。
- GPU driver・render/KFD deviceへの権限、対応GPUと十分なRAM/VRAM・保存容量はconsumerの責任です。packageがRX 7000向けであることは、対象ホストでのGUI描画・GPU推論の実証ではありません。
- API専用Strataや他の推論processとの同時起動ではVRAM等を競合させないよう運用してください。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/strata-desktop/default.nix): enable・HM接続。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/strata-desktop/home.nix): package導入。
- [package.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/st/strata-desktop/package.nix): flavor表・AppImage包装。
