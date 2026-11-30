# reSpeaker Flex XVF3800 — ESPHome voice satellite (fork)

Fork of [formatBCE/Respeaker-ESPHome-integration](https://github.com/formatBCE/Respeaker-ESPHome-integration)
for the **Seeed reSpeaker Flex XVF3800 Circular-4 with XIAO ESP32S3**. Upstream
supports the reSpeaker XVF3800 USB 4-Mic Array only
([upstream issue #45](https://github.com/formatBCE/Respeaker-XVF3800-ESPHome-integration/issues/45)).

> **Status: first hardware boot OK (2026-11-30).** On a Flex that ran upstream
> (DSP 1.0.9), the factory config flashed Seeed's DSP 1.0.4 over I2C in 43 s;
> the AIC3104 codec answers on the XIAO I2C bus; Wi-Fi and the Home Assistant
> API reconnected with the same entities. Wake word, the voice pipeline and the TTS stream work (2026-11-30); speaker output not heard yet (no speaker connected).

## What is different on the Flex

| | USB 4-Mic Array (upstream) | Flex (this fork) |
| --- | --- | --- |
| XIAO pins (I2S 7/8/43/44, I2C 5/6, XVF3800 at `0x2C`) | same | same |
| XMOS I2S firmware | formatBCE build, I2S master | Seeed Flex build; drives the clocks too (measured), despite the "slave" name |
| ESP32-S3 I2S mode | secondary | secondary |
| DSP firmware update | automatic over I2C (formatBCE 1.0.9) | automatic over I2C (Seeed Flex 1.0.4) |
| LED ring (X0D33 power) | 12 LEDs | none: LED scripts are stubs |
| X0D30 | mic mute | **amplifier SD/FAULT**: never written |
| X0D31 | — | amplifier (PA) control: never written |
| Mic mute | DSP GPO | ESPHome `microphone.mute` |
| Amplifier | ~2.5–3 W clean | TPA3139D2, 10 W at 4 Ω with 12 V |

The component takes `board: flex`. With it, the component never writes X0D30
or X0D33, and drops LED frames.

## Files

- `packages/flex/` — `base.yaml`, `hardware.yaml`, `leds.yaml` (copies of the
  XVF3800 packages, with the changes in each header).
- `config/common/respeaker-flex-satellite-base.yaml` — core plus Flex packages.
- `config/respeaker-flex-satellite-example.yaml` — remote package config for
  the ESPHome dashboard.
- `config/respeaker-flex-satellite-local.yaml` — build from this checkout.
- `respeaker_flex_i2s_c48k2ch_v1.0.4.bin` — Seeed firmware, copied from
  [respeaker/reSpeaker_Flex](https://github.com/respeaker/reSpeaker_Flex/tree/main/xmos_firmwares/i2s/v1.0.4)
  (MD5 `50f5d409d022d2cfc884679599b698d7`): I2S, circular array, 48 kHz, 2 channels.

## Install

1. The component flashes the Seeed DSP firmware over I2C on first boot.
2. Power the board with 12 V on the terminal block for full speaker power.
3. Build and flash the ESP32-S3: `esphome run config/respeaker-flex-satellite-local.yaml`
   (needs `config/secrets.yaml`, see `secrets.yaml.example`).

## First test checklist

- [x] Log shows the XVF3800 version 1.0.4 and `DSP Status: OK`.
- [x] Wake word triggers (ESP32 as I2S secondary; ASR output gain 8).
- [ ] TTS plays on the JST speaker. If silent, check the amplifier lines X0D30/X0D31.
- [x] `aic3104` codec answers on I2C (output gain works).
- [ ] What the mute button GPI reads on the Flex (Improv BLE authorizer).

## Measured on hardware (2026-11-30)

- **DSP route must be "ASR to STT and wake word"** (the Flex default here). With
  "Comms to STT", the wake word fires but STT gets no speech: the comms output
  carries nothing useful on the Seeed Flex firmware.
- **Wake word**: with this route, "Okay Nabu" fired 3 of 3 for a Spanish
  speaker; "Hey Jarvis" fired about 1 in 3 or less.
- Levels: ASR output gain 8 and micro_wake_word gain_factor 4.
- **Reply on another speaker**: the `esphome.tts_uri` file (48 kHz mono FLAC
  stream, no length in the header) is silent on Google Cast. Use the
  `esphome.tts_text` event of this fork and `tts.speak` on that speaker:

```yaml
triggers:
  - trigger: event
    event_type: esphome.tts_text
actions:
  - action: tts.speak
    target:
      entity_id: tts.home_assistant_cloud
    data:
      media_player_entity_id: media_player.your_speaker
      message: "{{ trigger.event.data.text }}"
```

## Open questions

- I2S clocks: measured on hardware. With the ESP32 as primary the samples
  drift (both sides clock the bus); as secondary they are clean. No MCLK pin.
