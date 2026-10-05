# pipewire

PipeWireのALSA / PulseAudio互換音声とrtkitを有効化するNixOS専用moduleです。HM設定はありません。[pipeasio](module-pipeasio)から自動有効化されます。

[共通設定](Home)の共有flake importが前提です。現在の作業ツリーを記載しています。

## Packageとバージョン

NixOS標準`services.pipewire`が選ぶpackageを使用します。PipeWire・session manager・rtkitのversionは**利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）**。独自derivationやOCI imageはありません。

利用側flakeで実際のPipeWire package versionを確認します（`HOST`は構成名）。

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.config.services.pipewire.package.version'
```

## 設定項目

| 独自option | 型 | 既定値 | 必須条件 |
| --- | --- | --- | --- |
| `modules.pipewire.enable` | boolean | `false` | 使用時に`true` |

有効時の標準NixOS option:

| option | 共有設定値 |
| --- | --- |
| `security.rtkit.enable` | `true` |
| `services.pipewire.enable` | `true` |
| `services.pipewire.alsa.enable` | `true` |
| `services.pipewire.pulse.enable` | `true` |

`services.pipewire.package`・`alsa.support32Bit`・`wireplumber`・`extraConfig`等の標準optionでホスト固有の調整をします。共有moduleはそれらに独自の既定値を設定しません。

## 設定例

共有flakeをimportしたホストの`configuration.nix`:

```nix
{
  modules.pipewire.enable = true;
  # 32-bitアプリを使うホストだけ追加。
  services.pipewire.alsa.support32Bit = true;
}
```

このmoduleだけならHMユーザー指定は不要です。既存のPulseAudioを別途有効化している場合は、移行時に利用側で無効化し、PipeWireのPulse互換と二重運用しないようにします。

## 設定の注意

- サウンドカード、音量、latency、Bluetooth、ルーティング、機器別WirePlumber設定は利用側の責務です。JACK互換も明示的には有効化しません。
- rtkitを使いますが、利用ユーザーの作成・権限・hardware設定をこのmoduleでは決めません。
- 上記4個の共有設定は通常優先度です。明示的な`false`との競合を避け、変更が必要なら動作条件を確認して`lib.mkForce`を使います。
- HM activationの評価では実際の音声出力を保証できません。移行後に`systemctl --user status pipewire.service pipewire-pulse.service`等で確認してください。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pipewire/default.nix): enableと静的import。
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pipewire/nixos.nix): rtkit・ALSA・Pulse設定。
- [評価テスト](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/pipewire.nix): 未有効時、enableと関連標準option、型を検証。
