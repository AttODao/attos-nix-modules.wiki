# pipewire

PipeWireのALSA / PulseAudio互換音声とrtkitを有効化するNixOS専用moduleです。HM設定はありません。[pipeasio](module-pipeasio)から自動有効化されます。

[共通設定](Home)の共有flake importが前提です。

## Packageとバージョン

NixOS標準`services.pipewire`が選ぶpackageを使用します。PipeWire・session manager・rtkitのversionは**利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）**。独自derivationやOCI imageはありません。

利用側flakeで実際のPipeWire package versionを確認します（`HOST`は構成名）。

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.config.services.pipewire.package.version'
```

## 設定項目

| 独自option | 型 | 既定値 | 必須条件 |
| --- | --- | --- | --- |
| `modules.pipewire.enable` | bool | `false` | 使用時に`true` |
| `modules.pipewire.alsaDevices` | attrs of typed submodule | `{}` | keyはWirePlumber設定名（`20-<key>`） |
| `modules.pipewire.loopbacks` | list of typed submodule | `[]` | 指定順に生成 |

`alsaDevices.<key>`のfields（nullのpropertyは生成しません）:

| field | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `deviceName` | non-empty string | 必須。完全一致するWirePlumber `device.name` |
| `disableBatch` | null or bool | `null` |
| `disableMmap` | null or bool | `null` |
| `periodNum` | null or positive int | `null`（指定時は1以上） |
| `periodSize` | null or positive int | `null`（frames、指定時は1以上） |
| `headroom` | null or unsigned int | `null`（frames、指定時は0以上） |

`loopbacks`の各要素:

| field | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `name` | null or non-empty string | `null`。loopbackのtop-level `node.name` |
| `description` | non-empty string | 必須。`node.description` |
| `source` | non-empty string | 必須。captureの`target.object` |
| `target` | null or non-empty string | `null`。playbackの`target.object` |
| `capturePassive` | bool | `false`。true時だけcaptureの`node.passive = true`を生成 |
| `virtualSource` | null or typed submodule | `null`。下表 |

非nullの`virtualSource`のfields:

| field | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `name` | non-empty string | 必須。playbackの`node.name` |
| `channels` | list of non-empty string | `[ "FL" "FR" ]`。空listも型として許可 |

有効時のassertionは各loopbackの`target`と`virtualSource`の同時指定を拒否します。両方nullは許可され、playback propsは空になります。channel名・hardware/nodeの実在やlatency値の適合性は検証しません。

有効時の標準NixOS option:

| option | 共有設定値 |
| --- | --- |
| `security.rtkit.enable` | `true` |
| `services.pipewire.enable` | `true` |
| `services.pipewire.alsa.enable` | `true` |
| `services.pipewire.pulse.enable` | `true` |

通常の機器調整とloopback定義にはpublic `modules.pipewire.alsaDevices` / `loopbacks`を推奨します。hardware識別子・latencyの測定/校正はconsumerが所有し、共有moduleは固定の機器名・調整値を持ちません。package、`alsa.support32Bit`、session managerやAPIにない調整には標準`services.pipewire.*`（`wireplumber.extraConfig` / `extraConfig`等）をescape hatchとして使えます。

### Virtual stereo sinks

`modules.pipewire.virtualSinks`はtyped submoduleのattrset、既定`{}`です。各`<key>`に必須のnon-empty string `name`と`description`を渡します。`pipewire.enable`時だけ`extraConfig.pipewire."99-<key>-sink"."context.objects"`へadapterを生成します。

```nix
modules.pipewire = {
  enable = true;
  virtualSinks.sunshine = {
    name = "sink-sunshine-stereo";
    description = "Sunshine Stereo";
  };
};
```

生成値は`factory = "adapter"`、`factory.name = "support.null-audio-sink"`、指定node.name/description、`media.class = "Audio/Sink"`、`object.linger = true`、`audio.position = [ "FL" "FR" ]`です。既存ALSA/WirePlumber/loopback設定と共存し、hardware/device IDs・`/dev/snd` passthroughは変更しません。無効時にはsinkを作りません。Sunshineの`settings.audio_sink`へ同じnameを渡せます。

### 生成する設定

- `services.pipewire.wireplumber.extraConfig."20-<key>"."monitor.alsa.rules"`に、`matches = [ { "device.name" = deviceName; } ]`と`actions."update-props"`を生成。fieldsは順に`disableBatch` → `api.alsa.disable-batch`、`disableMmap` → `api.alsa.disable-mmap`、`periodNum` → `api.alsa.period-num`、`periodSize` → `api.alsa.period-size`、`headroom` → `api.alsa.headroom`へ対応し、nullは省略します（falseや0は保持）。
- loopbacksが空でない時、`services.pipewire.extraConfig.pipewire."99-loopbacks"."context.modules"`に`name = "libpipewire-module-loopback"`を指定順で生成。`args."node.description"`、`args."capture.props"."target.object"`を設定し、非nullの`name`は`args."node.name"`へ渡します。
- `args."playback.props"`は非nullの`target`から`"target.object"`、または`virtualSource`から`"node.name"`、`"media.class" = "Audio/Source"`、`"audio.position" = channels`を生成します。

## 設定例

共有flakeをimportしたホストの`configuration.nix`:

```nix
{
  modules.pipewire.enable = true;
  # 32-bitアプリを使うホストだけ追加。
  services.pipewire.alsa.support32Bit = true;
}
```

任意の機器調整・ルーティング例です。識別子はgenericなplaceholderで実機の値に置換してください。数値は共有の既定・推奨calibrationではなく例示です。

```nix
{
  modules.pipewire = {
    enable = true;
    alsaDevices.usbAudio = {
      deviceName = "alsa_card.usb-Example_Audio_Interface-00";
      disableBatch = true;
      disableMmap = false;
      periodNum = 3;
      periodSize = 256;
      headroom = 0;
    };
    loopbacks = [
      {
        description = "Microphone to virtual source";
        source = "alsa_input.usb-Example_Audio_Interface-00.analog-stereo";
        capturePassive = true;
        virtualSource = {
          name = "virtual_microphone";
          channels = [ "FL" "FR" ];
        };
        # targetは指定しない（virtualSourceと排他）。
      }
      {
        name = "monitor_to_output";
        description = "Monitor to output";
        source = "example_monitor_source";
        target = "alsa_output.usb-Example_Audio_Interface-00.analog-stereo";
        # virtualSourceは指定しない。capturePassiveは既定false。
      }
    ];
  };
}
```

このmoduleだけならHMユーザー指定は不要です。既存のPulseAudioを別途有効化している場合は、移行時に利用側で無効化し、PipeWireのPulse互換と二重運用しないようにします。

## 設定の注意

- サウンドカードの選択、音量、latency校正、Bluetooth、ルーティング方針は利用側の責務です。ALSA調整・loopbackの定型設定はpublic APIで表現でき、それ以外の機器別WirePlumber設定は標準optionで指定します。JACK互換は明示的には有効化しません。
- rtkitを使いますが、利用ユーザーの作成・権限・hardware設定をこのmoduleでは決めません。
- 上記4個の共有設定は通常優先度です。明示的な`false`との競合を避け、変更が必要なら動作条件を確認して`lib.mkForce`を使います。
- HM activationの評価では実際の音声出力を保証できません。移行後に`systemctl --user status pipewire.service pipewire-pulse.service`等で確認してください。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pipewire/default.nix): enable、型付きalsaDevices/loopbacksと静的import。
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pipewire/nixos.nix): rtkit・ALSA・Pulse、WirePlumber rules、loopback生成と排他assertion。
- [評価テスト](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/pipewire.nix): 未有効時、enableと関連標準option、型を検証。
