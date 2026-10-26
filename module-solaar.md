# solaar

Logitech device管理のSolaar、Kando pie menu、MX Master 4向けbutton ruleを設定します。

MX Master 4 の置き換えには [attos-mouse](module-attos-mouse) を使用できます。同じbuttonをdivertするため `modules.attos-mouse.enable` との同時有効化はassertionで拒否します。

**Scope:** NixOS + Home Manager（HM）。自動依存は[Noctalia](module-noctalia)。KandoをHM側へ同梱します。Hyprland向けKando window ruleも追加し、共有fullscreen idle inhibit・consumer ruleと結合しますが、[Hyprland](module-hyprland)そのものは自動有効化しません。導入基盤は[共通設定](Home)を参照してください。

## Packageとバージョン

- SolaarはNixOS標準の`programs.solaar.package`をsystem packageとuser serviceの実行先に使用します。Kandoは`pkgs.kando`です。Noctalia commandはHMの`programs.noctalia.package`を参照します。
- すべて利用ホストのnixpkgsに依存。
- 同梱`config.yaml`先頭の`1.1.19`はSolaarが設定ファイルに書く記録値です。実行packageのversion固定ではありません。

## 設定項目

| 独自option | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `modules.solaar.enable` | bool | `false`。追加必須独自値なし。対応deviceと実行環境は別途必要 |

関連する標準option:

- NixOS: `programs.solaar.enable = true`、`programs.solaar.userService.enable = true`。標準moduleが`hardware.logitech.wireless.enable`を有効化し、`graphical-session.target`で`solaar --window hide`を起動するuser serviceを全ユーザー向けに定義します。window・battery icon・追加引数は標準`programs.solaar.userService.*`で調整できます。
- HM: `home.packages`へKando追加。
- HM: `systemd.user.services.kando`はKando本体を起動。`After`・`WantedBy`は`graphical-session.target`、`Restart = "on-failure"`。
- HM: `xdg.configFile."solaar/config.yaml".source`と`"solaar/rules.yaml".text`は`mkDefault`で、`enable = false`によりsymlinkとしては配置しません。HM activationでその内容を`~/.config/solaar/`へ通常ファイル（`0600`、directoryは`0700`）としてコピーします。標準HMのsource/textで通常置換できます。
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

Hyprlandを明示的に選択することでNoctaliaの起動hookとKando window ruleを利用します。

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

## 設定の注意

- 同梱設定は固定device向けで全HMユーザーへ配布されます。複数ログインユーザーから同じdeviceを操作する構成は競合し得ます。
- Solaarのconfig/rulesは書き込み可能な実ファイルのため、GUIでの変更は保存できます。ただし次回のHM activationで宣言内容に上書きされます。変更を残す場合は利用側の`xdg.configFile` source/textへ反映してください。
- Noctaliaの依存は設定を有効化するだけです。Hyprlandを使わない場合は別途Noctalia起動を設定し、Kando window ruleも使用compositor向けに調整してください。
- `modules.noctalia.enable = false;`という通常代入は依存と競合します。標準HMでNoctaliaを強制無効化してもassertionが失敗します。
- Haptic release ruleは実際に左clickを送ります。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/solaar/default.nix): enable、Noctalia依存、HM接続。
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/solaar/nixos.nix): 標準Solaar有効化。
- [home.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/solaar/home.nix): Kando unit、絶対command pathの生成、書き込み可能な設定ファイルの配置、Kando window rule。
- [config.yaml](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/solaar/config.yaml)、[rules.yaml](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/solaar/rules.yaml): 固定device設定・button rule。
