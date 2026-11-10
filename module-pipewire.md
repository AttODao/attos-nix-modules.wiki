# pipewire

PipeWireのALSA / PulseAudio互換音声とrtkitを有効化するNixOS専用moduleです。HM設定はありません。[pipeasio](module-pipeasio)から自動有効化されます。

## Packageとバージョン

NixOS標準`services.pipewire`が選ぶpackageを使用します。PipeWire・session manager・rtkitのversionは**利用ホストのnixpkgsに依存**。独自derivationやOCI imageはありません。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.pipewire.alsaDevices.<name>.deviceName` | non-empty string | — | Exact WirePlumber device.name to match. |
| `modules.pipewire.alsaDevices.<name>.disableBatch` | null or boolean | `null` | Whether to disable ALSA batch mode. |
| `modules.pipewire.alsaDevices.<name>.disableMmap` | null or boolean | `null` | Whether to disable ALSA memory-mapped access. |
| `modules.pipewire.alsaDevices.<name>.headroom` | null or (unsigned integer, meaning &gt;=0) | `null` | ALSA headroom in frames. |
| `modules.pipewire.alsaDevices.<name>.periodNum` | null or (positive integer, meaning &gt;0) | `null` | ALSA period count. |
| `modules.pipewire.alsaDevices.<name>.periodSize` | null or (positive integer, meaning &gt;0) | `null` | ALSA period size in frames. |
| `modules.pipewire.enable` | boolean | `false` | Whether to enable shared PipeWire audio support. |
| `modules.pipewire.loopbacks.*.capturePassive` | boolean | `false` | Set capture node.passive to true; false leaves the property unset. |
| `modules.pipewire.loopbacks.*.description` | non-empty string | — | Loopback node.description. |
| `modules.pipewire.loopbacks.*.name` | null or non-empty string | `null` | Optional top-level loopback node.name. |
| `modules.pipewire.loopbacks.*.source` | non-empty string | — | Capture target.object (source node identity). |
| `modules.pipewire.loopbacks.*.target` | null or non-empty string | `null` | Playback target.object; mutually exclusive with virtualSource. |
| `modules.pipewire.loopbacks.*.virtualSource.channels` | list of non-empty string | `[ "FL" "FR" ]` | Virtual source audio.position channel names. |
| `modules.pipewire.loopbacks.*.virtualSource.name` | non-empty string | — | Playback node.name for the virtual Audio/Source. |

<!-- attos-options:end -->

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

任意の機器調整・ルーティング例です。数値は共有の既定・推奨calibrationではなく例示です。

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

このmoduleだけならHMユーザー指定は不要です。既存のPulseAudioを別途有効化している場合は、利用側で無効化し、PipeWireのPulse互換と二重運用しないようにします。

## 設定の注意

- ALSA調整・loopbackの定型設定はpublic APIで表現でき、それ以外の機器別WirePlumber設定は標準optionで指定します。JACK互換は明示的には有効化しません。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pipewire/default.nix): enable、型付きalsaDevices/loopbacksと静的import。
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/pipewire/nixos.nix): rtkit・ALSA・Pulse、WirePlumber rules、loopback生成と排他assertion。
