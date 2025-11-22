# ESPHome Mitsubishi AC control with remote sync

Bidirectional integration for Mitsubishi Heavy Industries (MHI) air conditioners using ESPHome and Home Assistant.

This setup:

- Uses [`heatpumpir`](https://esphome.io/components/climate/heatpumpir.html) to **control** the unit via IR.
- Uses ESPHome’s `remote_receiver` to **decode the physical remote’s AEHA frames**.
- Decodes mode, temperature, fan speed, swing, and power from the MHI AEHA payload.
- Pushes the decoded values into the existing `heatpumpir` climate via `make_call()` so Home Assistant always reflects the actual state of the AC.

Tested with:

- Remote: **Mitsubishi Heavy RKX502A007P**
- AEHA address: `0x4A75`
- MCU: ESP8266 and ESP32-C3 (ESP32-C3 recommended)

The approach should work with other MHI remotes that:

- Use AEHA framing.
- Use the same payload structure (no guarantees).

---

## ESPHome/HomeAssistant Integration

There are 2 ways to include this 

### 1. Add `mhi_aeha_decoder.yaml` to `/config/esphome/includes/mhi_aeha_decoder.yaml`

This file contains the `remote_receiver` and the AEHA decoder lambda. It assumes:

- `remote_receiver_pin` is defined as a substitution for the receiver GPIO.
- `ac_climate_id` is the `id:` of your existing `heatpumpir` climate.

Alternatively, you can include the file directly from this repository on GitHub:

```yaml
packages:
  remote_package_files:
    url: https://github.com/poolski/esphome-mitsubishi-with-remote
    files: 
      # - mhi_aeha_debug.yaml # uncomment for debugging
      - mhi_aeha_decoder.yaml
```

### 2. Example ESPHome node using ESP32-C3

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
  remote_receiver_pin: GPIO3         # adjust to your wiring
  ac_climate_id: office_aircon_hp    # must match the climate id below

packages:
  remote_package_files:
    url: https://github.com/poolski/esphome-mitsubishi-with-remote
    files: 
      # - mhi_aeha_debug.yaml # uncomment for debugging
      - mhi_aeha_decoder.yaml

climate:
  - platform: heatpumpir
    id: office_aircon_hp
    # Set `name` to something short to avoid entities like `climate.aircon-office_aircon_office_controls`
    name: "Controls"
    protocol: mitsubishi_heavy_zmp
    max_temperature: 30
    min_temperature: 18
    horizontal_default: auto
    vertical_default: auto
    # Required to map Home Assistant's `HEAT_COOL` to the AC's `AUTO` mode.
    # Without these, `HEAT_COOL` will be interpreted as `OFF` by the unit.
    supports_heat: true 
    supports_cool: true
```

For ESP8266, replace the `esp32:` block with `esp8266:` and adjust pins.

---

## How It Works

MHI remotes like the RKX502A007P send **full-state IR frames**:

- Every press sends: power, mode, target temperature, fan speed, swing.
- The signal is decoded by ESPHome as **AEHA**.

ESPHome’s `heatpumpir`:

- Already knows how to send valid IR commands using `protocol: mitsubishi_heavy_zmp`.
- Maintains an internal climate state that is exposed to Home Assistant.

This project adds:

- A `remote_receiver` with an `on_aeha` lambda.
- The lambda decodes the frame and calls `id(<heatpumpir_id>).make_call()` with:
  - `set_mode()`
  - `set_target_temperature()`
  - `set_fan_mode()`
  - `set_swing_mode()`

This makes the `heatpumpir` climate entity track the **physical remote**.

Important:

- This does **not** update the remote itself (it’s standalone).
- If state diverges, the **next command from the remote** will reset the heatpumpir/HA climate state to the remote’s setting.

---

## AEHA Frame Format

All frames from RKX502A007P were:

```text
address = 0x4A75
data[0] = 0xC3
data[1] = 0x64
data[2] = 0x9B
data[3] = 0xFF
data[4] = 0x00
data[5] = FAN / SWING (part A)
data[6] = FAN / SWING (part B)
data[7] = MODE + TEMP + POWER
data[8] = CHECKSUM
```

Only `data[5]`, `data[6]`, `data[7]` vary under normal use.

---

## Temperature Encoding (Low Nibble of `data[7]`)

The **low nibble** (`data[7] & 0x0F`) encodes target temperature in °C using a non-linear mapping:

| Temp (°C) | Low nibble |
| --------- | ---------: |
| 18        |        0x7 |
| 19        |        0xB |
| 20        |        0x3 |
| 21        |        0xD |
| 22        |        0x5 |
| 23        |        0x9 |
| 24        |        0x1 |
| 25        |        0xE |
| 26        |        0x6 |
| 27        |        0xA |
| 28        |        0x2 |

A lookup table is used in the lambda. Unsupported values are ignored (the existing climate state is left unchanged).

---

## Mode + Power Encoding (High Nibble of `data[7]`)

The **high nibble** (`data[7] >> 4`) encodes both HVAC mode and power:

- LSB of the high nibble = power bit:
  - Even ⇒ ON
  - Odd  ⇒ OFF
- Remaining bits (`hi & 0xE`) = **mode code**

For “ON” frames:

| Remote Mode      | High Nibble | Mode Code (`hi & 0xE`) | ESPHome ClimateMode      |
| ---------------- | ----------- | ---------------------- | ------------------------ |
| COOL             | 0x6         | 0x6                    | `CLIMATE_MODE_COOL`      |
| HEAT             | 0xC         | 0xC                    | `CLIMATE_MODE_HEAT`      |
| DRY              | 0xA         | 0xA                    | `CLIMATE_MODE_DRY`       |
| FAN              | 0x2         | 0x2                    | `CLIMATE_MODE_FAN_ONLY`  |
| AUTO (temp mode) | 0xE         | 0xE                    | `CLIMATE_MODE_HEAT_COOL` |

When power is OFF, the high nibble becomes odd (e.g. COOL 0x6 → 0x7) and the decoder maps this to `CLIMATE_MODE_OFF`.

Note: **remote “AUTO”** (automatic heating/cooling with a reference temperature) is mapped to **`HEAT_COOL`** in ESPHome/HA, which is HA’s “Auto” HVAC mode.

---

## Fan Speed Encoding (`data[5]` and `data[6]`)

With swing OFF, captured fan codes:

| Fan Speed | `data[5]` | `data[6]` |
| --------- | --------: | --------: |
| AUTO      |      0xFF |      0x00 |
| LOW       |      0xFD |      0x02 |
| MEDIUM    |      0xF9 |      0x06 |
| HIGH      |      0xFE |      0x01 |

Mapped to:

- `CLIMATE_FAN_AUTO`
- `CLIMATE_FAN_LOW`
- `CLIMATE_FAN_MEDIUM`
- `CLIMATE_FAN_HIGH`

---

## Swing Encoding (`data[5]` and `data[6]`)

Vertical swing ON (with fan AUTO) uses:

| Swing | `data[5]` | `data[6]` |
| ----- | --------: | --------: |
| ON    |      0xF7 |      0x08 |

Mapped to:

- Swing ON ⇒ `CLIMATE_SWING_BOTH` + `CLIMATE_FAN_AUTO`
- Swing OFF ⇒ `CLIMATE_SWING_OFF` + fan decoded as above.

Other combinations are treated as “no swing, fan AUTO” by default.

---

# License

GNU GENERAL PUBLIC LICENSE

