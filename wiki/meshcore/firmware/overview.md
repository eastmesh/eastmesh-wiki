---
title: firmware-internals
description: MeshCore firmware architecture — layers, components, MCU support, and storage
published: true
date: 2026-12-07T00:00:00.000Z
tags: meshcore, firmware, architecture, technical
---

# Firmware Internals

Internal architecture of the MeshCore firmware. Covers the layered design, major source components, supported hardware, storage, and debugging. Checked against the upstream source at **v1.19.0** (December 2026); the [MeshCore repository](https://github.com/meshcore-dev/MeshCore) is authoritative.

---

## Layered Architecture

MeshCore is structured as a clean stack of layers:

```
┌──────────────────────────────────────────────────┐
│  User Interface Layer                            │
│  Mobile app (iOS/Android), web app, CLI terminal │
└───────────────────┬──────────────────────────────┘
                    │ BLE / USB Serial / WiFi TCP
┌───────────────────▼──────────────────────────────┐
│  Application Firmware                            │
│  companion_radio | simple_repeater               │
│  room_server | sensor | kiss_modem               │
└───────────────────┬──────────────────────────────┘
                    │ Virtual callbacks (onPeerDataRecv, onAdvertRecv, etc.)
┌───────────────────▼──────────────────────────────┐
│  Mesh Networking Core                            │
│  Mesh.cpp — routing, duplicate suppression       │
│  Dispatcher.cpp — MAC layer, CAD, queuing        │
└───────────────────┬──────────────────────────────┘
                    │ Radio hardware abstraction
┌───────────────────▼──────────────────────────────┐
│  Hardware Abstraction                            │
│  RadioLib wrappers (SX126x, SX1276, LR11xx, etc.)│
└───────────────────┬──────────────────────────────┘
                    │ SPI
┌───────────────────▼──────────────────────────────┐
│  Physical Radio                                  │
│  SX1262/8 / SX1276 / LR11xx / LLCC68 / STM32WL  │
└──────────────────────────────────────────────────┘
```

---

## Source Tree

```
src/
├── MeshCore.h              All global constants (key sizes, packet limits)
├── Packet.h / .cpp         Packet class — header, path, payload, serialization
├── Mesh.h / .cpp           Core routing — onRecvPacket, flood, direct, ACK handling
├── Dispatcher.h / .cpp     Radio MAC layer — CAD, queuing, airtime budget
├── Identity.h / .cpp       Ed25519 identity, ECDH key exchange
├── Utils.h / .cpp          AES-128-ECB, HMAC-SHA256, SHA256, hex utilities
└── helpers/
    ├── BaseChatMesh.h/.cpp         Companion radio base (sendMessage, path caching)
    ├── ContactInfo.h               Contact struct (path, keys, GPS, timestamps)
    ├── ChannelDetails.h            Channel wrapper (GroupChannel + name)
    ├── AdvertDataHelpers.h/.cpp    Advertisement builder/parser
    ├── TxtDataHelpers.h            Text message type constants
    ├── ArduinoSerialInterface.h    USB/UART serial bridge to app
    ├── BaseSerialInterface.h       Abstract interface (MAX_FRAME_SIZE=176)
    ├── CommonCLI.h/.cpp            Text CLI commands, NodePrefs struct
    ├── ClientACL.h/.cpp            Room server access control (4 permission levels)
    ├── IdentityStore.h/.cpp        Key storage abstraction across filesystems
    ├── SimpleMeshTables.h          Duplicate suppression (160 seen-packet hashes)
    ├── StaticPoolPacketManager.h   Pre-allocated packet pool (no malloc at runtime)
    ├── TransportKeyStore.h/.cpp    16-entry transport key cache
    ├── RegionMap.h/.cpp            Region tree and per-region flood permissions
    ├── SensorManager.h             Sensor abstraction layer
    ├── AbstractBridge.h            Bridge interface
    ├── bridges/                    Concrete bridge implementations
    ├── radiolib/                   RadioLib wrappers per chip (SX1262, SX1276, etc.)
    ├── esp32/                      ESP32-specific board support
    ├── nrf52/                      nRF52-specific board support
    ├── rp2040/                     RP2040-specific board support
    ├── stm32/                      STM32-specific board support
    ├── sensors/                    Sensor drivers
    └── ui/                         Display UI helpers

examples/
├── companion_radio/        BLE/USB companion firmware (MyMesh.h/.cpp)
├── simple_repeater/        Repeater firmware
├── simple_room_server/     Room server firmware
├── simple_secure_chat/     Terminal chat firmware
├── simple_sensor/          Sensor node firmware
└── kiss_modem/             KISS TNC firmware

variants/
    ~100 hardware-specific platformio.ini + target.cpp configurations
```

---

## Core Components

### Mesh.cpp — Routing Core

The heart of MeshCore. Handles all received packets via `onRecvPacket()`:
- Validates header and packet bounds
- Queries `SimpleMeshTables` for duplicates — drops seen packets
- Dispatches to handlers: `onFloodRecv()`, `onDirectRecv()`, `onAdvertRecv()`, etc.
- Implements `sendFlood()` and `sendDirect()` for outgoing messages
- Manages path caching: `onContactPathRecv()` stores returned routes
- Handles path resets (`resetPathTo()` in the chat helpers) when ACKs are not received

### Dispatcher.cpp — MAC Layer

Manages radio access between the core and physical hardware:
- Maintains a priority queue of outgoing packets
- Optional busy-channel checks before transmitting (hardware CAD and/or RSSI interference threshold; both off by default on repeaters)
- Enforces airtime budget (50% duty cycle by default)
- Tracks noise floor via periodic calibration
- Watchdog timers for stuck-radio and CAD-timeout conditions
- Optional SNR-score receive delay for flood packets (off by default on repeaters)

### SimpleMeshTables.h — Duplicate Suppression

One cyclic ring-buffer table of 160 × 8-byte packet hashes. Uses a linear scan for `wasSeen()` and wrap-around overwrite for new entries. Zero dynamic allocation.

### Identity.cpp — Cryptographic Identity

- Ed25519 keypair generation from hardware RNG seed
- `calcSharedSecret()`: converts Ed25519 keys to X25519 curve for ECDH
- Caches shared secrets in `ContactInfo.shared_secret[]` to avoid repeated computation
- Advertisement signing and verification

### Utils.cpp — Crypto Primitives

Low-level cryptographic building blocks:
- AES-128-ECB encrypt/decrypt (16-byte blocks, zero-padded)
- HMAC-SHA256 (used for MAC generation and verification)
- SHA256 (used for ACK CRC and packet hashing)
- `encryptThenMAC()`: combined AES-ECB + 2-byte HMAC
- Hex encoding/decoding utilities

---

## Application Firmware Types

### companion_radio

- Based on `BaseChatMesh`
- **Does not forward packets** unless client repeat is enabled on a permitted frequency (`allowPacketForward()` returns the repeat setting)
- Stores a board-dependent number of contacts (350 on most builds; 100–300 on some)
- Maintains offline message queue (256 on most builds)
- Maintains a board/build-dependent number of group channels; retrieve the device's advertised capacity rather than assuming 40
- Exposes BLE, USB serial, or WiFi TCP interface to the companion app (depending on build)

### simple_repeater

- `MyMesh : mesh::Mesh`
- **Forwards eligible packets** (unless disabled with `set repeat off`)
- No contact storage, no message queue
- Maintains neighbour table (up to 50 entries on most builds)
- Managed entirely via USB serial CLI or remote mesh CLI commands
- Configurable flood limits, regions, loop detection, power-save mode, and duty-cycle controls

### simple_room_server

- `MyMesh : mesh::Mesh`
- Store-and-forward message board
- Up to 32 unsynced posts per board, max 151 characters each
- 4-level role-based access control (Guest / Read-only / Read-write / Admin)
- Client login via `ANON_REQ` (password encrypted; client public key visible)
- 300 ms server response delay

### simple_sensor

- `SensorMesh : mesh::Mesh`; does not forward
- Answers telemetry requests from logged-in clients (CayenneLPP format), keeps time-series min/max/average data, supports push subscriptions
- Can advertise a location via `ADV_LATLON_MASK`

### kiss_modem

- KISS TNC interface over serial (115200 baud 8N1) carrying raw MeshCore packets (not AX.25)
- Maximum unescaped frame: 512 bytes; data payload: 255 bytes
- `SetHardware` extensions expose MeshCore-specific features:
  - Ed25519 signing (start/data/finish flow)
  - MeshCore packet encryption (AES-128 + truncated HMAC)
  - SHA-256 hashing
  - Radio configuration
  - Telemetry (RSSI, SNR, airtime, noise floor)

---

## Supported MCUs

| MCU | Flash | RAM | Primary Use |
|-----|-------|-----|-------------|
| ESP32-S3 | 4–16 MB (board) | 512 KB | Companion, repeater |
| ESP32 | 4 MB+ (board) | 520 KB | Companion, repeater |
| nRF52840 | 1 MB | 256 KB | Companion and solar repeater (low power, BLE-native) |
| RP2040 | 2 MB+ (board) | 264 KB | Repeater, companion |
| STM32WL | 256 KB | 64 KB | Repeater (integrated LoRa) |

Contact and channel limits are set per board build, not per MCU — query the device rather than assuming.

**No dynamic allocation at runtime**: all buffers are compile-time fixed via `StaticPoolPacketManager` and fixed-size arrays. No `malloc()` calls during operation.

---

## Persistent Storage

Key and configuration files are stored on the device filesystem:

| Platform | Filesystem | Key Files |
|----------|-----------|-----------|
| ESP32 | SPIFFS / LittleFS (board-dependent) | `/_main.id`, `/new_prefs`, `/contacts3`, `/channels2` |
| nRF52 | InternalFS | Same naming |
| RP2040 | LittleFS | Same naming |
| STM32 | InternalFS | Same naming |

**`/_main.id`**: the node's Ed25519 identity (private and public key).

**`/new_prefs`**: NodePrefs struct (radio frequency, BW, SF, CR, TX power, flood_max, etc.). Repeaters also store region definitions separately (saved with `region save`).

**`/contacts3`**: Serialized contact database (keys, cached paths, timestamps, names).

**`/channels2`**: Group channel definitions (hash + secret + name).

**Lazy write**: Contact changes are batched by a 5-second dirty timer to minimize flash wear cycles.

The `IdentityStore` class provides an abstraction layer so the same code path works across all filesystem types.

---

## NodePrefs — Configuration Structure

The `NodePrefs` struct contains all persistent node configuration:

| Field | Type | Description |
|-------|------|-------------|
| `freq` | `float` | Radio frequency in MHz |
| `bw` | `float` | LoRa bandwidth in kHz |
| `sf` | `uint8_t` | Spreading factor (7–12) |
| `cr` | `uint8_t` | Coding rate (5–8 = 4/5 to 4/8) |
| `tx_power_dbm` | `int8_t` | Transmit power in dBm |
| `flood_max` | `uint8_t` | Maximum hops for flood forwarding (0–64, default 64) |
| `flood_max_unscoped` / `flood_max_advert` | `uint8_t` | Hop limits for unscoped floods (default 64) and adverts (default 8) |
| `airtime_factor` | `float` | Duty-cycle control (default 1.0 = 50%; set via `set dutycycle`) |
| `tx_delay_factor` / `direct_tx_delay_factor` | `float` | Random retransmit delay factors (defaults 0.5 / 0.3) |
| `loop_detect` | `uint8_t` | Flood loop detection: off / minimal (default) / moderate / strict |
| `path_hash_mode` | `uint8_t` | Own path hash size (0 = 1 byte, 1 = 2 bytes, 2 = 3 bytes) |
| `disable_fwd` | `bool` | Disable all packet forwarding |
| `powersaving_enabled` | `bool` | Enable sleep mode between transmissions |
| `agc_reset_interval` | `uint8_t` | AGC reset interval (stored as seconds/4) |
| `bridge_*` | various | Bridge configuration (type, delay, secret) |
| `advert_loc_policy` | `uint8_t` | GPS in adverts: none / current / stored |

Configure via CLI: `set radio <freq>,<bw>,<sf>,<cr>`, `set flood.max <n>`, `set dutycycle <1-100>`, etc. Refer to the [upstream CLI reference](https://github.com/meshcore-dev/MeshCore/blob/main/docs/cli_commands.md) for firmware-specific availability.

---

## Bridge Architecture

`AbstractBridge` allows MeshCore to interconnect with external networks:

| Bridge Type | Description |
|-------------|-------------|
| MQTT | Forward mesh messages to/from an MQTT broker (meshcore-mqtt project) |
| Serial | Raw serial bridge for integration with other systems |
| ESP-NOW | Wi-Fi inter-mesh links between ESP32 nodes without infrastructure |

Bridges are compiled into specific repeater builds. Bridge configuration in NodePrefs includes: enable, 500 ms default delay, packet source selection, baud rate, ESP-NOW channel number, and a bridge secret. Change the default bridge secret if you use ESP-NOW bridging.

---

## Debugging

### Serial Console

Repeater, room server, and sensor firmware expose a serial CLI at 115200 baud 8N1. Connect via USB and use any terminal emulator (or the web flasher's console). Companion firmware uses the binary companion protocol over USB instead.

Useful repeater commands (see the [upstream CLI reference](https://github.com/meshcore-dev/MeshCore/blob/main/docs/cli_commands.md)):
```
ver               — firmware version
stats-core        — battery, uptime, error flags, queue length
stats-radio       — noise floor, last RSSI/SNR, airtime
stats-packets     — packet counts
neighbors         — neighbour table (repeater only)
get <name>        — read a setting, e.g. get flood.max
set <name> <val>  — change a setting
region            — show region tree and flood permissions
reboot            — restart firmware
```

### Stats and Error Flags

`RepeaterStats` tracks:
- Battery voltage
- Queue length
- Noise floor (dBm)
- Last RSSI/SNR
- Flood/direct send and receive counts
- TX/RX airtime (ms)
- Uptime (seconds)
- Duplicate packet count
- Error event flags

The error flags field in stats frames is a bitmask: bit 0 = packet queue full, bit 1 = CAD timeout, bit 2 = radio stuck out of receive mode, bit 8 = role-specific.

### Common Issues

| Symptom | Likely Cause |
|---------|-------------|
| No packets received | Frequency or BW mismatch with network |
| High duplicate count | Overlapping repeater coverage, flood_max too high |
| ACK timeouts, path resets | Marginal links, node moved, topology changed |
| CAD timeout errors | RF interference, radio chip lockup (fixed by reboot or AGC reset) |
| Queue overflow | Burst traffic exceeding airtime budget |
| High noise floor | Near interference source (WiFi, other LoRa deployments) |

### SNR Interpretation

SNR is stored as `int8_t` in quarter-dB units in packets and stats. Divide by 4.0 to get dB.

Minimum decodable SNR per spreading factor:

| SF | Min SNR |
|----|---------|
| SF7 | −7.5 dB |
| SF8 | −10.0 dB |
| SF9 | −12.5 dB |
| SF10 | −15.0 dB |
| SF11 | −17.5 dB |
| SF12 | −20.0 dB |

---

## Related Pages

- [Packet Structure](../packet-structure)
- [Routing Algorithm](../routing)
- [Encryption & Authentication](../encryption)
- [Node Roles](../node-roles)
- [Radio Layer](../radio-layer)
- [Companion Protocol](../companion-protocol)
