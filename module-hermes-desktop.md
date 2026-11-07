# hermes-desktop

Hermes Agent公式のデスクトップアプリ（Hermes Desktop）を、local backendを持たないremote専用clientとして全Home Manager（HM）ユーザーへ導入する機能です。接続先は別ホストの[Hermes](module-hermes) dashboard URLまたはSSH接続先です。

**Scope:** HM（enableと接続先はNixOS側）。自動依存なし。

## Packageとバージョン

- `attopkgs.hermes-desktop`。共有flakeの`hermes-agent` input（release tagは`flake.nix`、revisionは`flake.lock`を参照。[Hermes](module-hermes)のupstream NixOS moduleと共用）のupstream `nix/desktop.nix`を利用ホストのpkgsで構築します。ElectronとNodeは利用ホストのpkgs（`electron`・`nodejs_26`）、npmはupstreamのpinを使います。upstreamの`nix/lib.nix`が使う`pmPackages.node`に`nodejs_26`を渡します。pm由来のprebuilt Nodeをpatchelf 0.19.xで加工するとsegfaultするため、`nix/pm-packages.nix`は呼びません。
- install stampは`payload = "light"`（runtimeなし）。agent本体（Python venv）はclosureに含めず、`HERMES_DESKTOP_HERMES`は起動時に外します。
- versionは[Hermes](module-hermes)と同じinputで揃います。更新は共有repoの`flake.nix`でinputのtagを書き換えてから、`nix flake update hermes-agent`でlockを更新します。

## 設定項目

| 独自option | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `modules.hermes-desktop.enable` | bool | `false` |
| `modules.hermes-desktop.url` | null or string（`http(s)://…`） | `null`。有効時はurlとsshのちょうど一方を指定 |
| `modules.hermes-desktop.ssh` | null or string（`user@host[:port]`、空白不可） | `null`。有効時はurlとsshのちょうど一方を指定 |
| `modules.hermes-desktop.plugins` | attrs of path（`<id>` → `plugin.js`） | `{ }`。各fileを`~/.hermes/desktop-plugins/<id>/plugin.js`に置く |

## 設定例

```nix
modules.hermes-desktop = {
  enable = true;
  url = "https://hermes.example.org";
};
```

SSHで接続する場合は`url`の代わりに次を指定します。

```nix
modules.hermes-desktop = {
  enable = true;
  ssh = "hermes@hermes.example.org";
};
```

ユーザーのSSH鍵で接続し、appがremoteで専用dashboard（`hermes serve`）を起動します。接続先のHermes CLIとpython3、SSH認証・権限・state環境はconsumerが用意します。Hermes専用OSでは[Hermes](module-hermes)の`sandbox = false`でCLIとPAM環境を共有できます。

Desktop plugin（sidebarのpage・pane・commandなど）を置く場合は、pluginごとに未compileのESM fileを渡します。

```nix
modules.hermes-desktop.plugins.morning-brief = ./hermes-desktop-plugins/morning-brief.js;
```

## 設定の注意

- 起動wrapperは`$XDG_CONFIG_HOME/Hermes/connection.json`（既定`~/.config/Hermes`）が無い場合だけ、`url`を`mode = "remote"`・`authMode = "oauth"`の初期接続として書きます。appが初回起動でこれを接続registry（`connections.json`）のprimaryへ取り込みます。既存の接続設定は上書きしないため、`url`の変更は既存環境へ反映されません（app内のSettings → Gatewaysで変更するか、両fileを削除して再起動）。
- `ssh`指定時の初期接続はトップレベルの`{ mode = "ssh"; host = cfg.ssh; }`です。upstreamの`normalizeSshConfig`がuser/hostを分解します。既存の接続設定を上書きしない条件はURLと共通です。
- 認証は管理しません。basic（username/password）providerのdashboardでは初回にapp内のlogin画面でsign-inします。refresh tokenは30日で、利用中は延長されます。
- URL接続時のdashboardは`hermes-backend`（`hermes dashboard`）で、非loopback bindと認証providerが必要です（[Hermes](module-hermes)）。
- `HERMES_HOME`（`~/.hermes`）にはapp logと、`plugins`で置くDesktop pluginだけが書かれます。
- remote接続でもappはlocalの`~/.hermes/desktop-plugins`だけからDesktop pluginを読みます（接続先の`~/.hermes/plugins/<id>/desktop/`は読まない）。pluginの`ctx.rest`が呼ぶ`plugin_api.py`（`/api/plugins/<id>/…`）は接続先のHermesに置き、そこで`plugins.enabled`に加えます。fileはHMのsymlinkで、appがfile変更を検知して読み直します。appのCapabilities → Pluginsで無効にした状態はappが保持します。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/hermes-desktop/default.nix): enable・url/ssh・pluginsのoption、url/sshの排他assertion・HM接続。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/hermes-desktop/home.nix): packageと初期接続を書く起動wrapper、Desktop pluginの配置。
- [package.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/he/hermes-desktop/package.nix): remote専用build。
