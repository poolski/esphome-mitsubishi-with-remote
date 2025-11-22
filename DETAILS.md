# Mitsubishi Heavy Industries AEHA Remote Decoder for ESPHome + HeatpumpIR  
**Model range:** RKX502A00xx and similar MHI “full-state” remotes  
**Platform:** ESPHome + heatpumpir  
**Goal:** When the physical remote is used, Home Assistant’s climate entity updates automatically.

---

## Overview

Mitsubishi Heavy Industries (MHI) remotes for many wall-mounted units (including models using the RKX502A00xx remote family) send **full-state IR frames** rather than relative commands (“temp up”, “fan down”, etc.). This means:

- Every remote press transmits the *entire* desired state: mode, power, temperature, fan, swing.
- The protocol is *not* NEC, Panasonic, or any typical variant — MHI uses **AEHA** framing with manufacturer-specific payload encoding.

**ESPHome already supports controlling these units** via `heatpumpir`, using the `mitsubishi_heavy_zmp` protocol.

However:

- ESPHome does **not** decode the remote natively.
- IRremoteESP8266 conflicts with heatpumpir (heatpumpir explicitly `lib_ignore`s it).
- We need to decode AEHA manually and feed the values into heatpumpir so that **Home Assistant always reflects the real state of the AC**.

This document describes:

1. Capturing the AEHA frames.
2. Decoding:
   - Power
   - Mode
   - Heat/Cool Auto Mode
   - Temperature (bit-scrambled nibble)
   - Fan speed
   - Swing
3. Injecting the decoded state into the ESPHome `heatpumpir` entity using `make_call()`.
4. Packaging everything via `packages:` so the main YAML stays clean.
5. A complete working example.

---

## AEHA Frame Structure

An example frame might look like this:
```
address=0x4A75, data=[0xC3,0x64,0x9B,0xFF,0x00,0xF7,0x08,0x65,0x9A]
```

All captured frames from the MHI remote used this form:
```
address = 0x4A75
data[0] = 0xC3
data[1] = 0x64
data[2] = 0x9B
data[3] = 0xFF
data[4] = 0x00
data[5] = FAN/SWING (part A)
data[6] = FAN/SWING (part B)
data[7] = MODE + TEMP + POWER
data[8] = CHECKSUM
```

Only `data[5]`, `data[6]`, and `data[7]` vary for normal operation.

---

# Temperature Mapping (Byte 7 – Low Nibble)

The low nibble of `data[7]` encodes the temperature using a non-linear mapping:

| Temp | Low Nibble |
| ---- | ---------- |
| 18   | 0x7        |
| 19   | 0xB        |
| 20   | 0x3        |
| 21   | 0xD        |
| 22   | 0x5        |
| 23   | 0x9        |
| 24   | 0x1        |
| 25   | 0xE        |
| 26   | 0x6        |
| 27   | 0xA        |
| 28   | 0x2        |

A direct lookup table is required.

---

# Mode + Power Mapping (Byte 7 – High Nibble)

High nibble encodes both **mode** and **power**:

- **LSB of high nibble = power bit**  
  - Even ⇒ ON  
  - Odd ⇒ OFF  
- Remaining bits = mode code

| Mode             | High Nibble (ON)    | Mode Code (`hi & 0xE`) |
| ---------------- | ------------------- | ---------------------- |
| COOL             | 0x6                 | 0x6                    |
| HEAT             | 0xC                 | 0xC                    |
| DRY              | 0xA                 | 0xA                    |
| FAN              | 0x2                 | 0x2                    |
| AUTO (heat/cool) | 0xE                 | 0xE                    |
| OFF              | any odd high nibble | N/A                    |

When OFF, the AC sends a frame identical to the current state but with the high nibble incremented by +1.

---

# Fan Speed + Swing Mapping (Bytes 5 and 6)

All captures:

### Swing OFF (Fan AUTO/MED/LOW/HIGH)
```
AUTO: FF 00
LOW : FD 02
MED : F9 06
HIGH: FE 01
```

### Swing ON (vertical swing)
```
F7 08   (fan AUTO)
```

---

# Auto Temperature Mode (Unit’s “AUTO”)

Captured AUTO mode temperature increments:

| Position | Reference Temp | data[7] |
| -------- | -------------- | ------- |
| -6       | 18             | 0xE7    |
| -5       | 19             | 0xEB    |
| -4       | 20             | 0xE3    |
| -3       | 21             | 0xED    |
| -2       | 22             | 0xE5    |
| -1       | 23             | 0xE9    |
| 0        | 24             | 0xE1    |
| 1        | 25             | 0xEE    |
| 2        | 26             | 0xE6    |
| 3        | 27             | 0xEA    |
| 4        | 28             | 0xE2    |
| 5        | 29             | 0xEC    |
| 6        | 30             | 0xE4    |

The **low nibble** is still the same temperature lookup table.  
The **high nibble = 0xE (power dependent)**.

**In ESPHome**, `CLIMATE_MODE_AUTO` is incorrect.  
For HA’s “Auto (heat/cool)”, the correct mode is:

```
CLIMATE_MODE_HEAT_COOL
```

So `"remote mode AUTO"` ⇒ `HEAT_COOL`.

---

# Integration Strategy

Use:

- `remote_receiver:` to decode AEHA frames.
- A small C++ lambda to:
  - Decode bits
  - Build a `ClimateCall`
- `call.perform()` on the existing `heatpumpir` climate.

This gives:

- Full two-way sync
- Home Assistant always sees the real state
- No IRremoteESP8266 needed
- ESP32-C3 fully supported (with Arduino framework)

---

# `includes/mhi_aeha_decoder.yaml`

```yaml
# AEHA decoder for Mitsubishi Heavy remote → heatpumpir climate

remote_receiver:
  pin: ${ac_aeha_pin}
  dump: aeha
  on_aeha:
    then:
      - lambda: |-
          using namespace esphome;
          using namespace esphome::climate;

          if (x.address != 0x4A75) return;
          const auto &data = x.data;
          if (data.size() < 9) return;

          uint8_t b5 = data[5];
          uint8_t b6 = data[6];
          uint8_t b7 = data[7];

          // ----- Mode + Power + Temp -----
          uint8_t hi = b7 >> 4;
          uint8_t lo = b7 & 0x0F;

          bool power_on = ((hi & 0x1) == 0);
          uint8_t mode_code = hi & 0xE;

          ClimateMode mode;
          switch (mode_code) {
            case 0x6: mode = CLIMATE_MODE_COOL; break;
            case 0xC: mode = CLIMATE_MODE_HEAT; break;
            case 0xA: mode = CLIMATE_MODE_DRY; break;
            case 0x2: mode = CLIMATE_MODE_FAN_ONLY; break;
            case 0xE: mode = CLIMATE_MODE_HEAT_COOL; break; // Remote AUTO
            default:  mode = CLIMATE_MODE_COOL; break;
          }
          if (!power_on) mode = CLIMATE_MODE_OFF;

          int temp = -1;
          switch (lo) {
            case 0x7: temp = 18; break;
            case 0xB: temp = 19; break;
            case 0x3: temp = 20; break;
            case 0xD: temp = 21; break;
            case 0x5: temp = 22; break;
            case 0x9: temp = 23; break;
            case 0x1: temp = 24; break;
            case 0xE: temp = 25; break;
            case 0x6: temp = 26; break;
            case 0xA: temp = 27; break;
            case 0x2: temp = 28; break;
            default: break;
          }

          // ----- Fan + Swing -----
          ClimateFanMode fan_mode;
          ClimateSwingMode swing_mode;

          if (b5 == 0xF7 && b6 == 0x08) {
            swing_mode = CLIMATE_SWING_BOTH;
            fan_mode = CLIMATE_FAN_AUTO;
          } else {
            swing_mode = CLIMATE_SWING_OFF;
            if      (b5 == 0xFF && b6 == 0x00) fan_mode = CLIMATE_FAN_AUTO;
            else if (b5 == 0xFD && b6 == 0x02) fan_mode = CLIMATE_FAN_LOW;
            else if (b5 == 0xF9 && b6 == 0x06) fan_mode = CLIMATE_FAN_MEDIUM;
            else if (b5 == 0xFE && b6 == 0x01) fan_mode = CLIMATE_FAN_HIGH;
            else                               fan_mode = CLIMATE_FAN_AUTO;
          }

          ESP_LOGI("mhi_aeha",
                   "Decoded: power=%s mode=%d temp=%d fan=%d swing=%d",
                   power_on ? "on" : "off",
                   (int)mode, temp, (int)fan_mode, (int)swing_mode);

          auto call = id(${ac_climate_id}).make_call();
          call.set_mode(mode);
          if (temp > 0) call.set_target_temperature(temp);
          call.set_fan_mode(fan_mode);
          call.set_swing_mode(swing_mode);
          call.perform();
```

---

# Main YAML Example (ESP32-C3)

```yaml
esphome:
  name: aircon-office

esp32:
  board: seeed_xiao_esp32c3
  framework:
    type: arduino

logger:
  level: VERBOSE

substitutions:
  ac_aeha_pin: GPIO3
  ac_climate_id: office_aircon_control

packages:
  board: !include .xiao-c3-arduino.yaml
  common: !include .common.yaml
  mhi_aeha_decoder: !include includes/mhi_aeha_decoder.yaml

climate:
  - platform: heatpumpir
    id: office_aircon_control
    name: "Office Air Con"
    protocol: mitsubishi_heavy_zmp
    max_temperature: 28
    min_temperature: 18
    horizontal_default: auto
    vertical_default: auto
    supports_heat: true
    supports_cool: true
```

---

# Results

- Pressing the **physical remote** updates:
  - Mode
  - Power
  - Temperature
  - Fan
  - Swing
- HeatpumpIR’s climate entity in Home Assistant stays in perfect sync.
- ESP32-C3 works reliably.
- No IRremoteESP8266 required.
- No custom C++ components needed; only an include file with a lambda.

This setup is suitable for:

- Mitsubishi Heavy wall units using RKX502A00xx remotes
- Any AEHA-framed MHI full-state remote
- Fully bidirectional Home Assistant / remote usage

---

# Reuse Notes (for publishing)

- Completely ESPHome-native.
- No fork or patching needed.
- All decoding logic in one reusable include.
- Verified with real hardware captures.