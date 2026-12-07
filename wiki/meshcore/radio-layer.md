---
title: radio-layer
description: MeshCore LoRa radio layer — supported chips, LoRa parameters, regional presets, airtime, and CAD
published: true
date: 2026-12-07T00:00:00.000Z
tags: meshcore, radio, lora, rf, technical
---

# Radio Layer

MeshCore's radio layer sits between the routing core and physical hardware. This page covers supported radio chips, LoRa parameter configuration, regional frequency presets, airtime calculation, and Channel Activity Detection.

---

## Supported Radio Chips

MeshCore (v1.19.0) includes RadioLib wrapper classes for these radio chipsets:

| Chip | Max TX Power (chip) | Notes |
|------|-------------|-------|
| SX1262 | 22 dBm | Most common in current boards |
| SX1268 | 22 dBm | Variant of SX1262 (410–810 MHz) |
| LLCC68 | 22 dBm | Budget variant of SX1262 (SF limited) |
| SX1276 | 20 dBm | Older LoRa chip, still widely used |
| LR1110 | 22 dBm | Sub-GHz + integrated GNSS scanning |
| LR1121 | 22 dBm | Multi-band (sub-GHz and 2.4 GHz) |
| LR2021 | — | Newer Semtech multi-band transceiver |
| STM32WL | 22 dBm | Integrated SoC (MCU + radio in one chip) |

Some boards add an external power amplifier or front-end module, so their output can exceed the chip maximum — check the board's documentation and your local power limits before raising `set tx`.

All chips connect to the MCU via SPI. Each chip has a corresponding wrapper in `src/helpers/radiolib/` that adapts the RadioLib API to the MeshCore hardware abstraction.

The **SX1262** is the safe choice for new hardware: good sensitivity, widely available, and most boards pair it with a TCXO reference oscillator.

---

## LoRa Parameters

MeshCore uses four LoRa parameters to define the radio channel. All nodes on the same network must use **identical parameters** or they cannot decode each other's packets.

| Parameter | Field | Typical Range | Notes |
|-----------|-------|--------------|-------|
| Frequency | `freq` | 868–928 MHz | Region-dependent |
| Bandwidth | `bw` | 62.5 / 125 / 250 kHz | Network-wide setting |
| Spreading Factor | `sf` | SF7–SF12 (firmware accepts SF5–SF12) | Affects range, data rate, airtime |
| Coding Rate | `cr` | 4/5 to 4/8 | Error correction overhead |
| TX Power | `tx_power_dbm` | −9 to +22 dBm | Per-node, does not need to match |

Configure via CLI:
```
set radio <freq_MHz>,<bw_kHz>,<sf>,<cr>
set tx <dBm>
```

---

## Regional Frequency Presets

MeshCore maintains suggested regional presets through its app API rather than a fixed firmware table. Check the current [upstream preset documentation](https://github.com/meshcore-dev/MeshCore/blob/main/docs/radio_presets.md) and the MeshCore app before configuring a new node; comply with the applicable local spectrum rules.

As of December 2026 the app's Australian suggestions include:

| Preset | Frequency | SF | BW | CR |
|--------|-----------|----|----|----|
| Australia | 915.800 MHz | 10 | 250 kHz | 4/5 |
| Australia (Narrow) | 916.575 MHz | 7 | 62.5 kHz | 4/7 |
| Australia (Mid) | 915.075 MHz | 9 | 125 kHz | 4/5 |
| Australia: SA, WA | 923.125 MHz | 8 | 62.5 kHz | 4/8 |
| Australia: QLD | 923.125 MHz | 8 | 62.5 kHz | 4/5 |

These are suggestions and can change; always confirm with your local mesh.

For an existing local mesh, its chosen profile takes precedence over a generic regional suggestion. Match that profile exactly and confirm it with other participants before changing an infrastructure node. The Victoria onboarding example, `916.575 MHz`, `62.5 kHz`, `SF7`, `CR 4/7`, matches the app's "Australia (Narrow)" preset; it is one local configuration example, not a universal Australian default.

### 62.5 kHz Bandwidth and LoRaWAN Incompatibility

Many current presets use **62.5 kHz bandwidth**. This is narrower than LoRaWAN gateway concentrators, which require ≥ 125 kHz. As a result, **MeshCore networks are entirely independent of LoRaWAN infrastructure** — they cannot share concentrators, gateways, or network servers with LoRaWAN devices.

This is not a bug: it is a deliberate choice to use the narrowest practical bandwidth, which provides:
- Higher effective sensitivity (narrower noise bandwidth)
- More frequency diversity (more channels fit in the same spectrum)
- Independence from LoRaWAN congestion

---

## Spreading Factor Trade-offs

Spreading Factor controls the balance between range, data rate, and airtime:

| SF | Data Rate | Airtime | Sensitivity | Max Range |
|----|-----------|---------|-------------|-----------|
| SF7 | Fastest | Shortest | −123 dBm | Shortest |
| SF8 | | | −126 dBm | |
| SF9 | | | −129 dBm | |
| SF10 | | | −132 dBm | |
| SF11 | | | −134.5 dBm | |
| SF12 | Slowest | Longest | −137 dBm | Longest |

**Minimum decodable SNR** (from RadioLib calibration):

| SF | Min SNR |
|----|---------|
| SF7 | −7.5 dB |
| SF8 | −10.0 dB |
| SF9 | −12.5 dB |
| SF10 | −15.0 dB |
| SF11 | −17.5 dB |
| SF12 | −20.0 dB |

Most current narrow-band presets use **SF7 or SF8 at 62.5 kHz**, trading a little sensitivity for much shorter airtime and higher network capacity. Higher SFs give more range per link but cost airtime on every hop.

**Important**: Changing SF changes airtime significantly. Each step up in SF roughly doubles airtime: a message that takes 200 ms at SF7 takes roughly 800 ms at SF9 on the same bandwidth. This directly affects duty cycle limits and network throughput.

---

## Airtime Estimation

The firmware uses RadioLib's built-in time-on-air calculator:

```
airtime_ms = radio.getTimeOnAir(packet_length_bytes) / 1000
```

The `Dispatcher` queries this before queuing transmissions to enforce the airtime budget.

### Example Airtimes (approximate, 62.5 kHz BW)

| SF | 50-byte packet | 100-byte packet | 200-byte packet |
|----|---------------|----------------|----------------|
| SF7 | ~85 ms | ~155 ms | ~290 ms |
| SF9 | ~340 ms | ~625 ms | ~1150 ms |
| SF12 | ~2700 ms | ~5000 ms | ~9200 ms |

These are rough estimates; actual values depend on coding rate, preamble length, and header mode.

---

## Duty Cycle and Airtime Budget

The `Dispatcher` enforces an airtime budget to stay within duty cycle limits:

```
duty_cycle = 1 / (1 + airtime_factor)
default airtime_factor = 1.0  →  50% duty cycle
```

Transmit time is drawn from a budget that refills at the duty-cycle rate over a rolling window; when the budget runs low, queued transmissions wait.

For a 10% limit, current firmware uses the direct duty-cycle control:

```
set dutycycle 10
```

`get/set af` remains available for compatibility but is deprecated from firmware v1.15.0 onward. Prefer `get/set dutycycle` and choose a value permitted by the relevant regional rules.

---

## Channel Activity Detection (CAD)

LoRa **Channel Activity Detection** lets a node check whether the channel is in use before transmitting. On current repeater firmware, hardware CAD is **off by default** (`set cad on` to enable). An RSSI-based busy check, the interference threshold (`set int.thresh`), is also available and also off by default. Either, both, or neither may be active.

Timing constants:

| Item | Value | Description |
|------|-------|-------------|
| CAD fail max duration | 4000 ms | If channel stays busy this long, flag a CAD timeout error |
| Stuck-radio watchdog | 8000 ms | Flags an error if the radio has not returned to receive mode |
| `NOISE_FLOOR_CALIB_INTERVAL` | 2000 ms | Interval between noise floor calibrations |

### Noise Floor Calibration

The firmware recalibrates its noise floor estimate from RSSI samples every 2 seconds. The current value is reported in repeater stats and the companion radio stats (in dBm).

Elevated noise floor readings indicate:
- Local RF interference (WiFi on 900 MHz where applicable, industrial equipment)
- Other LoRa networks on the same or adjacent frequency
- Hardware issues (faulty antenna, damaged RF path)

---

## SNR Storage Format

In packets and most stats, SNR is stored as `int8_t` in **quarter-dB units**:

```
stored_value = SNR_float * 4
SNR_float    = stored_value / 4.0
```

This allows −32.0 dB to +31.75 dB range in a single signed byte. Divide by 4 when reading raw SNR values. (RSSI and noise floor are reported directly in dBm.)

---

## Receive Sensitivity and Link Budget

Approximate receive sensitivity (SX1262, BW 62.5 kHz):

| SF | Sensitivity |
|----|------------|
| SF7 | −123 dBm |
| SF9 | −129 dBm |
| SF12 | −137 dBm |

Example link budget (SX1262, SF9, 62.5 kHz):
```
TX power:          +22 dBm  (SX1262 max)
TX antenna gain:    +3 dBi  (simple vertical)
Cable/connector:    −1 dB
Free space path:  −140 dB   (≈30 km at 915 MHz, with terrain loss)
RX antenna gain:   +3 dBi
RX sensitivity:  −129 dBm

Available margin:  22 + 3 - 1 - 140 + 3 - (-129) = +16 dB
```

A 16 dB margin is comfortable. Real-world performance depends heavily on terrain, obstructions, and antenna installation quality.

---

## Related Pages

- [RF & Propagation](../radio/overview)
- [Hardware Recommendations](../hardware/recommended)
- [Routing Algorithm](./routing)
- [Firmware Internals](./firmware/overview)
- [Community Rules & Safety](../community/rules-and-safety)
