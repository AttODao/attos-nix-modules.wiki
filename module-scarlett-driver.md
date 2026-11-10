# scarlett-driver

Focusrite Scarlett Solo 4th Gen（USB `1235:8218`）のユーザー空間ドライバ。カーネルの scarlett2 mixer driver（`snd-usb-audio`）が出す ALSA control・hwdep を操作する CLI `scarlett-driver`、gpui の GUI「Scarlett Solo Control」（`scarlett-driver-gui`）、状態を保存・復元する daemon をまとめて入れます。upstream は [AttODao/scaelett-driver](https://git.attodao.cc/AttODao/scaelett-driver)。

**Scope:** NixOS + Home Manager。有効にすると `modules.pipewire` を有効にし、全HMユーザーへ package・検証済み `config.toml`・graphical-session の user service を配布します。

## Package

`flake.nix` の `scarlett-driver` input（release tag、`flake = false`）の root 直下 `package.nix` を `attopkgs.scarlett-driver` として利用ホストの pkgs で build します（gpui GUI を含むため source build）。version は `flake.nix` の tag と `flake.lock` を参照してください。更新は tag を上げて `nix flake update scarlett-driver` します。wrapper が PipeWire のコマンド・RNNoise / swh の LADSPA plugin path・GUI の Wayland / Vulkan library を渡します。desktop entry `cc.attodao.scarlett-driver` と icon も入ります。

firmware file（Focusrite の再配布 licence）は同梱しません。

## 公開option

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.scarlett-driver.enable` | boolean | `false` | Whether to enable shared Focusrite Scarlett Solo 4th Gen control daemon, CLI and GUI. |
| `modules.scarlett-driver.settings` | TOML value | `{ }` | scarlett-driver daemon config.toml contents (apply_on_connect, apply_phantom, autosave, card, [pipewire], [filter]). Empty uses the daemon defaults. |

<!-- attos-options:end -->

`settings` の主な key（daemon 既定値）: `apply_on_connect = true`、`apply_phantom = true`、`autosave = true`、`autosave_delay_ms = 1000`、`card`（`カード番号|ALSA id|serial`、未指定なら最初の Focusrite）、`[pipewire] force_quantum`、`[filter]`（マイク用 filter-chain。`enable`・`source`・`highpass`・`rnnoise`・`compressor`）。生成した設定は build 時に `scarlett-driver check-config` で検証し、失敗時は build を止めます。`xdg.configFile."scarlett-driver/config.toml".source` は `mkDefault`。設定が変わると user service を再起動します。

## user service

`scarlett-driver.service`（`graphicalAppService`、`After=pipewire.service wireplumber.service`）が `scarlett-driver daemon` を動かします。control device は active seat に ACL で渡されるため、graphical session に従います。daemon は `/dev/snd` を inotify で見て機器の接続を待ち、接続時に `~/.local/state/scarlett-driver/state-<serial>.toml` を適用し（`apply_phantom = false` なら 48V は戻さない）、GUI・CLI・本体での変更を debounce して保存します。filter を有効にすると `pipewire -c` の子 process を管理します。

## 設定例

```nix
{
  modules.scarlett-driver = {
    enable = true;
    settings = {
      apply_phantom = false;
      filter = {
        enable = true;
        source = "alsa_input.usb-Focusrite_Scarlett_Solo_4th_Gen_<serial>-00.HiFi__Mic2__source";
        rnnoise.vad_threshold = 60;
      };
    };
  };
}
```

## 運用

- `scarlett-driver status`・`meter --watch`・`state save|apply`・`preset ...`・`pw status` で確認・操作できます。GUI は全ページ（入力・Direct Monitor・ルーティング・PipeWire・preset・firmware・全control）を持ちます。
- firmware 更新は手動です。`scarlett2-1235-8218-<version>.bin` を `--firmware-dir` で渡し、`scarlett-driver firmware update --yes` を実行します。更新は機器の設定を初期化するので、先に `state save --file ...` で保存し、後で `state apply --file ...` で戻します（daemon が動いていれば自動で戻ります）。
- PipeWire の card profile を `pro-audio` に変えると node 名が変わり、HiFi の node を指す `modules.pipewire.loopbacks` が切れます。
