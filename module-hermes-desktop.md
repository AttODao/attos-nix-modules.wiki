# hermes-desktop

Hermes Agent公式のデスクトップアプリ（Hermes Desktop）を、local backendを持たないremote専用clientとして全Home Manager（HM）ユーザーへ導入する機能です。接続先は別ホストの[Hermes](module-hermes) dashboardです。

**Scope:** HM（enableと接続先はNixOS側）。自動依存なし。

## Packageとバージョン

- `attopkgs.hermes-desktop`。共有flakeの`hermes-agent` input（release tagは`flake.nix`、revisionは`flake.lock`を参照。[Hermes](module-hermes)のupstream NixOS moduleと共用）のupstream `nix/desktop.nix`を利用ホストのpkgsで構築します。Electronはホストのpkgs、Node/npmはupstreamの`pm/lock.json`に従います。upstreamと同じく`nix/pm-packages.nix`のderivationを`pmPackages`として`nix/lib.nix`へ渡します。NodeのNix向けELF加工では`--no-sort`でheader順を保持し、glibc loaderのsegfaultを避けます。install checkで加工後の`node --version`を実行します。
- install stampは`payload = "light"`（runtimeなし）。agent本体（Python venv）はclosureに含めず、`HERMES_DESKTOP_HERMES`は起動時に外します。
- versionは[Hermes](module-hermes)と同じinputで揃います。更新は共有repoの`flake.nix`でinputのtagを書き換えてから、`nix flake update hermes-agent`でlockを更新します。

## 設定項目

| 独自option | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `modules.hermes-desktop.enable` | bool | `false` |
| `modules.hermes-desktop.url` | null or string（`http(s)://…`） | `null`。有効時は必須 |

## 設定例

```nix
modules.hermes-desktop = {
  enable = true;
  url = "https://hermes.example.org";
};
```

## 設定の注意

- 起動wrapperは`$XDG_CONFIG_HOME/Hermes/connection.json`（既定`~/.config/Hermes`）が無い場合だけ、`url`を`mode = "remote"`・`authMode = "oauth"`の初期接続として書きます。appが初回起動でこれを接続registry（`connections.json`）のprimaryへ取り込みます。既存の接続設定は上書きしないため、`url`の変更は既存環境へ反映されません（app内のSettings → Gatewaysで変更するか、両fileを削除して再起動）。
- 認証は管理しません。basic（username/password）providerのdashboardでは初回にapp内のlogin画面でsign-inします。refresh tokenは30日で、利用中は延長されます。
- 接続先dashboardは`hermes-backend`（`hermes dashboard`）で、非loopback bindと認証providerが必要です（[Hermes](module-hermes)）。
- `HERMES_HOME`（`~/.hermes`）にはapp logだけが書かれます。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/hermes-desktop/default.nix): enable・url・HM接続。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/hermes-desktop/home.nix): packageと初期接続を書く起動wrapper。
- [package.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/he/hermes-desktop/package.nix): remote専用build。
