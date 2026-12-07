---
title: node-roles
description: MeshCore node roles — Companion, Repeater, Room Server, Sensor, and Terminal
published: true
date: 2026-12-07T00:00:00.000Z
tags: meshcore, nodes, roles, hardware
---

# Node Roles

MeshCore firmware ships in five distinct roles, plus a KISS modem firmware. Each role serves a specific function in the network and has different capabilities, storage constraints, and management interfaces. Figures on this page were checked against firmware **v1.19.0** (December 2026); many limits are set per board, so treat them as typical values.

---

## Role Comparison

| Feature | Companion | Repeater | Room Server | Sensor | Terminal |
|---------|-----------|----------|-------------|--------|---------|
| Forwards packets | No (optional client repeat, see below) | Yes | No | No | No |
| Stores contacts | Yes (typically 350; 100–300 on some boards) | No (access list only) | Access list | Access list | Yes (100) |
| Offline message queue | Yes | No | No | No | No |
| Group channels | Yes (board-dependent: 1, 8 or 40) | No | No | No | No |
| Store & forward | No | No | Yes | No | No |
| User interface | Mobile/web app | CLI | CLI | CLI | CLI terminal |
| GPS location in adverts | Optional | Optional | Optional | Optional | Optional |
| Management | App over BLE/USB/WiFi | Serial or remote CLI | Serial or remote CLI | Serial or remote CLI | Serial |

---

## Companion Radio

**Firmware**: `companion_radio`
**Base class**: `MyMesh : BaseChatMesh`
**Advert type byte**: `1` (Chat/Companion)

The Companion is the endpoint most users carry. It sends and receives messages and by default does not forward packets from other nodes.

**Client repeat**: since companion protocol v9, the app can enable a "repeat" mode, but firmware only allows it on a few specific off-grid frequencies (by default 433.000, 869.495 and 918.000 MHz). It is not a substitute for a proper repeater on your local mesh's normal frequency.

### What it does

- Sends messages to specific contacts (peer-to-peer) and group channels
- Receives incoming messages and buffers them while the app is disconnected
- Periodically broadcasts ADVERT packets with node identity, name, and optional GPS location
- Tracks a board-dependent number of contacts (350 on most current builds; 100, 160 or 300 on some), each storing:
  - Public key
  - Cached path to that contact
  - Shared secret (computed on first contact, cached)
  - Name, last-heard timestamp, GPS coordinates (if shared)
- Manages a board/build-dependent number of group channels; query the device for its `max_channels` value

### Offline queue

When the companion app is disconnected, the firmware buffers incoming messages in an offline queue (256 messages on most builds, 128 or 16 on some). The app retrieves these via `CMD_SYNC_NEXT_MESSAGE` on reconnect.

### BLE interface

BLE device name format: `MeshCore-` + node name.
Default PIN: `123456` on devices without a display; devices with a display show a random PIN each session. A custom PIN can be set from the app.

### Connectivity options

| Interface | Notes |
|-----------|-------|
| BLE (NUS profile) | Primary mobile app interface |
| USB Serial | 115200 baud 8N1, framed protocol |
| WiFi TCP | TCP server on device, port 5000 by default (WiFi builds only) |

### Hardware examples

- RAK WisMesh Tag (nRF52840 + SX1262)
- Seeed SenseCAP T1000-E (nRF52840 + LR1110)
- LilyGO T-Deck (ESP32-S3 + SX1262 + keyboard + display)
- Heltec Vision Master T190 (ESP32-S3 + SX1262 + display)

---

## Repeater

**Firmware**: `simple_repeater`
**Base class**: `MyMesh : mesh::Mesh`
**Advert type byte**: `2` (Repeater)

The Repeater extends network coverage by forwarding packets from other nodes. It is the infrastructure backbone of any MeshCore deployment.

### What it does

- Listens continuously for incoming packets
- Forwards eligible packets based on routing rules:
  - Not a duplicate (checked via `SimpleMeshTables`)
  - Not disabled (`disable_fwd = false`)
  - Flood packets: hop count below `flood.max` (or `flood.max.unscoped` / `flood.max.advert`), and passes loop detection
  - Scoped flood packets: region defined and flood-allowed; unscoped floods: `*` entry allowed
- Appends its node hash (1–3 bytes) to flood packets before forwarding
- Maintains a neighbour table of nearby repeaters it has heard directly
- Broadcasts periodic ADVERT packets so other nodes can discover it

### Neighbour table

Up to 50 entries on most builds, each containing:
```
mesh::Identity id
uint32_t advert_timestamp
uint32_t heard_timestamp
int8_t   snr              // quarter-dB units, divide by 4
```

View it with `neighbors` on the CLI.

Only populated from zero-hop ADVERT packets from other repeater-type nodes (not companions or sensors).

### Retransmission timing

```
delay = random(0, 5×t + 1)
where t = estimated_airtime × delay_factor
txdelay (flood) default 0.5; direct.txdelay default 0.3
```

### Configuration

Managed through the CLI over USB serial or, where enabled and authorised, remote MeshCore management. No companion app is required.

Key parameters:

| Parameter | CLI Command | Description |
|-----------|-------------|-------------|
| Flood max hops | `set flood.max <n>` | 0–64 (default 64); drop floods at this hop count |
| Regions | `region …` | Region scopes and unscoped policy — see [Repeater Regions](./repeater-regions) |
| Power saving | `powersaving <on|off>` | Enable or disable supported repeater power saving |
| Duty cycle | `set dutycycle <1-100>` | Permitted duty-cycle percentage (default 50; v1.15+) |
| Radio params | `set radio <freq>,<bw>,<sf>,<cr>` | Must match the network profile |
| TX power | `set tx <dBm>` | Set radio-chip transmit power; account for any external PA |

### Statistics tracked

- Battery voltage
- Queue length
- Noise floor (dBm)
- Last RSSI and SNR
- Flood/direct send and receive counts
- TX and RX airtime (ms)
- Uptime (seconds)
- Duplicate packet count
- Error event flags

### Hardware examples

- D5 KeepTeen + nRF52840 controller board (field-deployable with weatherproofing)
- RAK WisBlock (RAK4631 nRF52840 + SX1262 core on a RAK19007 or similar base board) — low power, popular for solar
- Heltec WiFi LoRa 32 V3/V4 (ESP32-S3 + SX1262)
- STM32WL-based boards (integrated LoRa, low power)
- RP2040-based boards (e.g., Raspberry Pi Pico with an SX1262 module)

---

## Room Server

**Firmware**: `simple_room_server`
**Base class**: `MyMesh : mesh::Mesh`
**Advert type byte**: `3` (Room)

The Room Server is a **store-and-forward message board**. Clients connect to it, post messages, and sync down messages they haven't yet seen — similar to an offline bulletin board system.

### What it stores

- Up to 32 unsynced posts per board
- Each post: author identity, timestamp, text (max 151 characters)
- `PostInfo` struct: `mesh::Identity author`, `uint32_t timestamp`, `char text[151]`

### Access control

Four permission levels via `ClientACL` (up to 32 clients by default):

| Level | Name | Capabilities |
|-------|------|-------------|
| 0 | Guest | Read with guest password |
| 1 | Read-Only | Read without password |
| 2 | Read-Write | Read and post |
| 3 | Admin | All operations, manage users |

Default credentials: admin password `password`, guest password `hello`. **Change these immediately on deployment.**

### Login flow

Clients authenticate using `PAYLOAD_TYPE_ANON_REQ`. The client's public key travels in the clear and the password is encrypted with the ECDH secret of client and server; on success the server adds the client to its access list. Logins are therefore linkable to the client's identity — see [Encryption](./encryption).

- `SERVER_RESPONSE_DELAY = 300 ms` before responses

### Use cases

- Offline community message boards for events or emergencies
- Coordination messages that need to persist when recipients are offline
- Shared notice boards for infrastructure operators

---

## Sensor Node

**Firmware**: `simple_sensor`
**Base class**: `SensorMesh : mesh::Mesh`
**Advert type byte**: `4` (Sensor)

The Sensor node reports telemetry to authorised clients. It does not forward packets and is managed through the same CLI as repeaters.

### What it does

- Broadcasts ADVERT packets, optionally with a location (via `ADV_LATLON_MASK`)
- Responds to logged-in clients' telemetry requests with data encoded in **CayenneLPP format**
- Keeps time-series data and answers min/max/average requests
- Supports telemetry push subscriptions and alerts to admin contacts
- Uses the same password-based login and access list as repeaters

### GPS encoding

Latitude and longitude are encoded as `int32_t` (×1E6 scale = 6 decimal places of precision) in the ADVERT appdata field.

### CayenneLPP

CayenneLPP is a compact binary encoding for IoT sensor payloads (temperature, humidity, GPS, etc.). The sensor node uses this for standardised telemetry output that can be decoded by MQTT bridges and monitoring tools.

---

## Terminal Chat

**Firmware**: `simple_secure_chat`
**Base class**: `BaseChatMesh` with CLI interface
**Advert type byte**: `1` (Chat)

Terminal chat is a CLI-only companion. Useful for:
- Headless Linux devices (Raspberry Pi, etc.)
- Development and testing
- Command-line workflows

Limitations vs. full companion_radio:
- 100 contact limit
- No BLE interface
- All interaction via serial terminal only

---

## KISS Modem

**Firmware**: `kiss_modem`

Not strictly a node "role" in the mesh sense, but a firmware that exposes a MeshCore radio as a **KISS TNC** (Terminal Node Controller) over serial. The host computer sends and receives raw MeshCore packets as KISS frames, which enables:

- Running MeshCore logic or tools on a host computer
- Programmatic packet access from KISS-capable software

`SetHardware` extension frames expose MeshCore-specific features (signing, encryption, radio config, telemetry) while remaining transparent to standard KISS clients that ignore them. Note that the frames carry MeshCore packets, not AX.25, so APRS/AX.25 applications cannot use it directly. See the upstream [KISS modem protocol](https://github.com/meshcore-dev/MeshCore/blob/main/docs/kiss_modem_protocol.md).

---

## Choosing a Role for Your Deployment

| Scenario | Recommended Role |
|----------|-----------------|
| Portable device for messaging | Companion |
| Fixed hilltop/rooftop coverage extension | Repeater |
| Community notice board / offline BBS | Room Server |
| Environmental monitoring, weather station | Sensor |
| Running MeshCore tools on a host computer | KISS Modem |
| Developer workstation integration | Terminal Chat |
| Gateway to MQTT/internet | Repeater or Companion with bridge |

---

## Related Pages

- [Routing Algorithm](./routing)
- [Firmware Internals](./firmware/overview)
- [Hardware Recommendations](../hardware/recommended)
- [Community Rules & Safety](../community/rules-and-safety)
