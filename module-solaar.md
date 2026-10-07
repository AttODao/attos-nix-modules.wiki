# solaar

Logitech device管理のSolaar、Kando pie menu、MX Master 4向けbutton ruleを設定します。現在の作業ツリーを記述しています（moduleはgit HEADにも存在）。

**Scope:** NixOS + Home Manager（HM）。自動依存は[Noctalia](module-noctalia)。KandoをHM側へ同梱します。Hyprland向けwindow ruleも追加しますが、[Hyprland](module-hyprland)そのものは自動有効化しません。導入基盤は[共通設定](Home)を参照してください。

## Packageとバージョン

- NixOS標準の`programs.solaar.package`をHMへの導入とserviceの実行先にも使用します。Kandoは`pkgs.kando`です。Noctalia commandはHMの`programs.noctalia.package`を参照します。
- すべて利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）。
- 同梱`config.yaml`先頭の`1.1.19`は移行元の設定ファイルに記録された値です。実行packageのversion固定ではありません。

利用ホストのflakeで`HOST`・`USER`を置換します。

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.config.programs.solaar.package.version'
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.pkgs.kando.version'
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.config.home-manager.users.USER.programs.noctalia.package.version'
```

## 設定項目

| 独自option | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `modules.solaar.enable` | bool | `false`。追加必須独自値なし。対応deviceと実行環境は別途必要 |

関連する標準option:

- NixOS: `programs.solaar.enable = true`。標準moduleが`hardware.logitech.wireless.enable`を有効化。NixOS標準の`programs.solaar.userService.enable`は共有設定で有効化しません。
- HM: `home.packages`へSolaar/Kando追加。
- HM: `systemd.user.services.solaar`は`solaar -w hide`、`kando`はKando本体を起動。両方`After`・`WantedBy`は`graphical-session.target`、`Restart = "on-failure"`。
- HM: `xdg.configFile."solaar/config.yaml".source`と`"solaar/rules.yaml".text`は`mkDefault`。標準HMのsource/textで通常置換できます（rulesの生成sourceもHM側の既定値）。
- HM: `wayland.windowManager.hyprland.settings.window_rule`へKando Menuをfloat/pin、位置0 0・サイズ100% 100%、border/roundingなし、animation/blurなし、opaqueのruleを追加。
- HM: `programs.noctalia.enable`がtrueであることをassertします。

### 同梱device設定・rule

`config.yaml`には特定のMX Master 4のmodel/serial/unit識別情報、DPI 1000、haptic level 45、scroll/ratchet設定などを含みます。汎用の自動device設定ではありません。

| Button | 動作 |
| --- | --- |
| Mouse Gesture Button pressed | Noctaliaのlauncherを`panel-toggle` |
| Haptic pressed | `kando --menu default` |
| Haptic released | 左clickを送信し、`kando --close-menu` |

対応buttonをSolaarのKey/Button DiversionでDivertedにする前提です。Kandoの`default` menuの内容自体はこのmoduleでは定義しません。

## 設定例

[共通設定](Home)の共有moduleをimportしたNixOS設定です。Hyprlandを明示的に選択することでNoctaliaの起動hookとKando window ruleを利用します。

```nix
{
  users.users.alice.isNormalUser = true;
  modules.home-manager.users = [ "alice" ];
  home-manager.users.alice.home.stateVersion = "25.11"; # 既存値を保持
  modules.hyprland.enable = true;
  modules.solaar.enable = true;
}
```

自分のdevice設定へ置換する場合は、利用側に用意した非秘密の設定ファイルを標準HM optionで指定します。

```nix
{
  home-manager.users.alice.xdg.configFile = {
    "solaar/config.yaml".source = ./my-solaar-config.yaml;
    "solaar/rules.yaml".source = ./my-solaar-rules.yaml;
  };
}
```

確認した移行元（`.dotfiles` `68c1ab04de84`）ではSolaarはattodeskのみです。attolapの依存ではありません。Kando menuはアプリ側で準備してください。`systemctl --user status solaar.service kando.service`で起動を確認します。

## 設定の注意

- 同梱設定は固定device向けで全HMユーザーへ配布されます。複数ログインユーザーから同じdeviceを操作する構成は競合し得ます。対象機器、serial識別、権限を必ず確認してください。
- Solaarのconfig/rulesはstore-backedな宣言ファイルになります。既存のGUI設定をバックアップし、GUIが書き換える可変設定と宣言設定の責任を整理してください。このmoduleはFcitx5のような実ファイルへのコピーを行いません。
- Noctaliaの依存は設定を有効化するだけです。Hyprlandを使わない場合は別途Noctalia起動を設定し、Kando window ruleも使用compositor向けに調整してください。
- NixOSのSolaar userServiceを別途有効化するとHM serviceと二重起動し得ます。
- `modules.noctalia.enable = false;`という通常代入は依存と競合します。標準HMでNoctaliaを強制無効化してもassertionが失敗します。
- Haptic release ruleは実際に左clickを送ります。誤操作・upstream/deviceの対応差を実機で確認し、必要ならrulesを置換してください。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/solaar/default.nix): enable、Noctalia依存、HM接続。
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/solaar/nixos.nix): 標準Solaar有効化。
- [home.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/solaar/home.nix): unit、絶対command pathの生成、Kando window rule。
- [config.yaml](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/solaar/config.yaml)、[rules.yaml](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/solaar/rules.yaml): 固定device設定・button rule。
- [tests/solaar.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/solaar.nix): 選択packageのHM導入・service実行先、設定source/textの通常置換、Noctalia/Kando command、Logitech有効化を評価。deviceの実動作は未検証です。
