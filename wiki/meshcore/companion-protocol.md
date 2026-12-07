---
title: companion-protocol
description: MeshCore companion radio protocol — BLE/USB/TCP communication between app and device
published: true
date: 2026-12-07T00:00:00.000Z
tags: meshcore, protocol, ble, serial, technical
---

# Companion Radio Protocol

The companion radio protocol defines how the mobile/desktop app communicates with a companion radio device over BLE, USB serial, or WiFi TCP.

This page is a summary checked against firmware **v1.19.0** (companion protocol version 14). For byte-level frame layouts, use the upstream [companion protocol](https://github.com/meshcore-dev/MeshCore/blob/main/docs/companion_protocol.md) and [stats frame](https://github.com/meshcore-dev/MeshCore/blob/main/docs/stats_binary_frames.md) documents.

---

## Transport Options

| Transport | Details | Use Case |
|-----------|---------|----------|
| BLE (Nordic UART Service) | GATT-based, wireless | Primary mobile interface |
| USB Serial | 115200 baud 8N1, framed | Desktop/development |
| WiFi TCP | TCP server on device, port 5000 by default (WiFi builds) | Local network access |

---

## BLE Service (NUS — Nordic UART Service)

The device acts as a GATT server exposing the Nordic UART Service:

| Item | UUID |
|------|------|
| Service | `6E400001-B5A3-F393-E0A9-E50E24DCCA9E` |
| RX Characteristic (App → Device) | `6E400002-B5A3-F393-E0A9-E50E24DCCA9E` |
| TX Characteristic (Device → App) | `6E400003-B5A3-F393-E0A9-E50E24DCCA9E` |

- **RX**: App writes frames to this characteristic (Write with Response mode)
- **TX**: Device sends notifications on this characteristic (app subscribes)

BLE device name format: `MeshCore-` + node name.
Default PIN: `123456` on devices without a display; a random PIN is shown on screen each session on devices with a display (unless a custom PIN has been set).

---

## Frame Format

### USB Serial Framing

Frames exchanged over USB serial use length-prefixed delimiters:

| Direction | Start Byte | Length | Frame Data |
|-----------|-----------|--------|-----------|
| Device → App | `0x3E` (`>`) | 2-byte little-endian | Variable |
| App → Device | `0x3C` (`<`) | 2-byte little-endian | Variable |

`MAX_FRAME_SIZE = 176` bytes.

### BLE Framing

Over BLE, each characteristic write/notification is one complete frame. The BLE link layer handles integrity — no additional framing bytes are needed.

---

## Protocol Design

The device is the **server**; the app is the **client**.

Key rules:
- Communication is synchronous command/response
- **Send one command, wait for its response before sending the next**
- BLE **Write with Response** is the default and safest mode; Write without Response is faster but unacknowledged
- **Push notifications** (unsolicited messages) can arrive at any time, interleaved with pending command responses
- All multi-byte integers are **little-endian**

---

## Connection Sequence

On connecting to a device, the app should:

1. Subscribe to TX characteristic notifications (BLE) or open serial port
2. Send `CMD_DEVICE_QUERY (22)` → receive firmware version and protocol version
3. Send `CMD_APP_START (1)` → receive node identity, capabilities, and configuration
4. Optionally set device time: `CMD_SET_DEVICE_TIME (6)`
5. Begin normal operation

---

## Command Codes

### Core Commands

| Code | Name | Description |
|------|------|-------------|
| 1 | `CMD_APP_START` | Retrieve node identity, capabilities, and configuration |
| 5 | `CMD_GET_DEVICE_TIME` | Get current device clock (Unix epoch) |
| 6 | `CMD_SET_DEVICE_TIME` | Synchronise device clock from app |
| 19 | `CMD_REBOOT` | Restart the firmware |
| 20 | `CMD_GET_BATT_AND_STORAGE` | Battery voltage and storage statistics |
| 22 | `CMD_DEVICE_QUERY` | Firmware and protocol version negotiation |
| 23 | `CMD_EXPORT_PRIVATE_KEY` | Export node private key (backup) |
| 24 | `CMD_IMPORT_PRIVATE_KEY` | Import a private key (restore) |
| 37 | `CMD_SET_DEVICE_PIN` | Set BLE pairing PIN |
| 51 | `CMD_FACTORY_RESET` | Wipe all keys, contacts, and configuration |

### Messaging Commands

| Code | Name | Description |
|------|------|-------------|
| 2 | `CMD_SEND_TXT_MSG` | Send encrypted peer-to-peer text message |
| 3 | `CMD_SEND_CHANNEL_TXT_MSG` | Send encrypted group channel message |
| 7 | `CMD_SEND_SELF_ADVERT` | Broadcast own ADVERT immediately |
| 8 | `CMD_SET_ADVERT_NAME` | Set the node's display name |
| 10 | `CMD_SYNC_NEXT_MESSAGE` | Retrieve next queued message from offline buffer |
| 25 | `CMD_SEND_RAW_DATA` | Send raw binary data |
| 36 | `CMD_SEND_TRACE_PATH` | Send a TRACE packet (diagnostic path quality) |
| 39 | `CMD_SEND_TELEMETRY_REQ` | Request telemetry from a remote node |
| 50 | `CMD_SEND_BINARY_REQ` | Send binary request |
| 52 | `CMD_SEND_PATH_DISCOVERY_REQ` | Trigger explicit path discovery |
| 55 | `CMD_SEND_CONTROL_DATA` | Send CONTROL packet |
| 57 | `CMD_SEND_ANON_REQ` | Send anonymous (ephemeral ECDH) request |

### Contact Management

| Code | Name | Description |
|------|------|-------------|
| 4 | `CMD_GET_CONTACTS` | Retrieve all stored contacts |
| 9 | `CMD_ADD_UPDATE_CONTACT` | Add or update a contact entry |
| 13 | `CMD_RESET_PATH` | Clear cached path to a contact (force re-flood) |
| 14 | `CMD_SET_ADVERT_LATLON` | Set GPS coordinates for own advertisement |
| 15 | `CMD_REMOVE_CONTACT` | Delete a contact |
| 16 | `CMD_SHARE_CONTACT` | Share a contact's public key |
| 17 | `CMD_EXPORT_CONTACT` | Export contact data |
| 18 | `CMD_IMPORT_CONTACT` | Import a contact from exported data |
| 28 | `CMD_HAS_CONNECTION` | Check if a contact is reachable |
| 30 | `CMD_GET_CONTACT_BY_KEY` | Retrieve contact by public key |
| 42 | `CMD_GET_ADVERT_PATH` | Get cached advertisement path to a contact |

### Channel Management

| Code | Name | Description |
|------|------|-------------|
| 31 | `CMD_GET_CHANNEL` | Retrieve a channel definition |
| 32 | `CMD_SET_CHANNEL` | Create or update a channel |
| 54 | `CMD_SET_FLOOD_SCOPE_KEY` | Set the region scope used for outgoing floods (current session) |
| 62 | `CMD_SEND_CHANNEL_DATA` | Send a binary datagram to a channel (`GRP_DATA`) |
| 63 | `CMD_SET_DEFAULT_FLOOD_SCOPE` | Set the persisted default region scope |
| 64 | `CMD_GET_DEFAULT_FLOOD_SCOPE` | Read the default region scope |

### Radio Configuration

| Code | Name | Description |
|------|------|-------------|
| 11 | `CMD_SET_RADIO_PARAMS` | Set frequency, BW, SF, CR |
| 12 | `CMD_SET_RADIO_TX_POWER` | Set transmit power in dBm |
| 21 | `CMD_SET_TUNING_PARAMS` | Set advanced timing/tuning parameters |
| 38 | `CMD_SET_OTHER_PARAMS` | Set miscellaneous node parameters |
| 43 | `CMD_GET_TUNING_PARAMS` | Read current tuning parameters |
| 60 | `CMD_GET_ALLOWED_REPEAT_FREQ` | Read the frequencies on which client repeat may be enabled |
| 61 | `CMD_SET_PATH_HASH_MODE` | Set path hash size (1, 2 or 3 bytes) for own packets |

### Raw Packets and CLI

| Code | Name | Description |
|------|------|-------------|
| 65 | `CMD_SEND_RAW_PACKET` | Transmit a raw MeshCore packet |
| 66 | `CMD_RUN_CLI_COMMAND` | Run a companion CLI command (reply via `RESP_CODE_CLI_REPLY`) |

### Room Server Commands

| Code | Name | Description |
|------|------|-------------|
| 26 | `CMD_SEND_LOGIN` | Log in to a room server, repeater, or sensor |
| 27 | `CMD_SEND_STATUS_REQ` | Request status from a repeater/room server |
| 29 | `CMD_LOGOUT` | Log out from a server session |

### Signing and Crypto

| Code | Name | Description |
|------|------|-------------|
| 33 | `CMD_SIGN_START` | Begin signing sequence |
| 34 | `CMD_SIGN_DATA` | Feed data to signer |
| 35 | `CMD_SIGN_FINISH` | Complete signature, retrieve result |

### Stats and Diagnostics

| Code | Name | Description |
|------|------|-------------|
| 56 | `CMD_GET_STATS` | Retrieve core, radio, or packet statistics |

Stats type sub-codes: `0` = core, `1` = radio, `2` = packets.

### Custom Variables

| Code | Name | Description |
|------|------|-------------|
| 40 | `CMD_GET_CUSTOM_VARS` | Get custom variable store |
| 41 | `CMD_SET_CUSTOM_VAR` | Set a custom variable |

### Auto-add Configuration

| Code | Name | Description |
|------|------|-------------|
| 58 | `CMD_SET_AUTOADD_CONFIG` | Configure automatic contact addition policy |
| 59 | `CMD_GET_AUTOADD_CONFIG` | Read auto-add configuration |

---

## Response Codes

### Synchronous Responses (replies to commands)

| Code | Name | Description |
|------|------|-------------|
| 0 | `RESP_CODE_OK` | Command succeeded, no data |
| 1 | `RESP_CODE_ERR` | Command failed |
| 5 | `RESP_CODE_SELF_INFO` | Device identity and capabilities (reply to CMD_APP_START) |
| 6 | `RESP_CODE_SENT` | Message was transmitted on-air |
| 7 | `RESP_CODE_CONTACT_MSG_RECV` | Incoming message (legacy, v1/v2 protocol) |
| 8 | `RESP_CODE_CHANNEL_MSG_RECV` | Incoming channel message (legacy) |
| 16 | `RESP_CODE_CONTACT_MSG_RECV_V3` | Incoming message with SNR metadata (v3+) |
| 17 | `RESP_CODE_CHANNEL_MSG_RECV_V3` | Incoming channel message with SNR (v3+) |
| 24 | `RESP_CODE_STATS` | Statistics frame (v8+ protocol) |
| 27 | `RESP_CODE_CHANNEL_DATA_RECV` | Incoming channel datagram |
| 28 | `RESP_CODE_DEFAULT_FLOOD_SCOPE` | Default flood scope (reply to 64) |
| 29 | `RESP_CODE_CLI_REPLY` | Reply to `CMD_RUN_CLI_COMMAND` |

Other response codes (contacts list, device info, channel info, signatures, etc.) are listed in the upstream protocol document.

### Push Codes (Unsolicited Notifications)

| Code | Name | Description |
|------|------|-------------|
| `0x80` | `PUSH_CODE_ADVERT` | Advert received from a known contact |
| `0x81` | `PUSH_CODE_PATH_UPDATED` | A contact's path was updated |
| `0x82` | `PUSH_CODE_SEND_CONFIRMED` | ACK received for a sent message |
| `0x83` | `PUSH_CODE_MSG_WAITING` | One or more messages are waiting in queue |
| `0x84` | `PUSH_CODE_RAW_DATA` | Raw data received |
| `0x85` | `PUSH_CODE_LOGIN_SUCCESS` | Server login was accepted |
| `0x86` | `PUSH_CODE_LOGIN_FAIL` | Server login was rejected |
| `0x87` | `PUSH_CODE_STATUS_RESPONSE` | Status response from a server |
| `0x88` | `PUSH_CODE_LOG_RX_DATA` | Raw received-packet log data |
| `0x89` | `PUSH_CODE_TRACE_DATA` | Trace result |
| `0x8A` | `PUSH_CODE_NEW_ADVERT` | Advert from a newly discovered node (includes full contact details) |
| `0x8B` | `PUSH_CODE_TELEMETRY_RESPONSE` | Telemetry response |
| `0x8C` | `PUSH_CODE_BINARY_RESPONSE` | Binary request response |
| `0x8D` | `PUSH_CODE_PATH_DISCOVERY_RESPONSE` | Path discovery response |
| `0x8E` | `PUSH_CODE_CONTROL_DATA` | Control message received (v8+) |
| `0x8F` | `PUSH_CODE_CONTACT_DELETED` | A contact was removed (e.g. overwritten when full) |
| `0x90` | `PUSH_CODE_CONTACTS_FULL` | Contact storage is full — warning |

Push codes have the high bit set (`>= 0x80`), distinguishing them from synchronous response codes.

---

## Stats Binary Frame Format

Stats are retrieved via `CMD_GET_STATS (56)`. Send: `[0x38][type_byte]`.

### Core Stats (type 0) — 11 bytes

```
[0x18][0x00]
battery_mv    uint16  millivolts
uptime_secs   uint32
errors        uint16  error flags bitmask
queue_len     uint8   outbound queue length
```

### Radio Stats (type 1) — 14 bytes

```
[0x18][0x01]
noise_floor   int16   dBm
last_rssi     int8    dBm
last_snr      int8    SNR × 4 (divide by 4 for dB)
tx_air_secs   uint32  cumulative TX airtime in seconds
rx_air_secs   uint32  cumulative RX airtime in seconds
```

### Packet Stats (type 2) — 26 bytes (or 30)

```
[0x18][0x02]
recv          uint32  total received
sent          uint32  total sent
flood_tx      uint32
direct_tx     uint32
flood_rx      uint32
direct_rx     uint32
[30-byte frame only:]
recv_errors   uint32  receive/CRC errors
```

All multi-byte values are little-endian. Only SNR is in quarter-dB units; RSSI and noise floor are plain dBm.

---

## QR Code Format

Contacts and channels can be shared via QR code encoding a URI (see upstream [QR codes](https://github.com/meshcore-dev/MeshCore/blob/main/docs/qr_codes.md)):

### Contact QR

```
meshcore://contact/add?name=<url-encoded-name>&public_key=<64-char-hex>&type=<1-4>
```

`type`: 1 = Companion, 2 = Repeater, 3 = Room Server, 4 = Sensor.

### Channel QR

```
meshcore://channel/add?name=<url-encoded-name>&secret=<32-char-hex-secret>[&region_scope=<scope>]
```

The `secret` field is the 16-byte channel secret encoded as a 32-character hex string. `region_scope` is optional (MeshCore app v1.47.0+). Scan with the MeshCore app to add the contact or join the channel directly.

---

## Protocol Version Notes

The protocol has evolved across multiple versions:

| Version | Key Changes |
|---------|-------------|
| v1/v2 | Basic messaging, `RESP_CODE_CONTACT_MSG_RECV` (7) and channel (8) |
| v3+ | Added SNR/RSSI to message receipts (`_V3` response codes 16/17) |
| v8+ | Added `RESP_CODE_STATS` (24), `PUSH_CODE_CONTROL_DATA` (0x8E) |
| v9+ | Client repeat flag in device info / radio params |
| v10+ | Path hash mode in device info |
| v14 | Current as of firmware v1.19.0 |

Always send `CMD_DEVICE_QUERY` first to negotiate and adapt to the device's supported version.

---

## Related Pages

- [Node Roles](./node-roles)
- [Channels & Keys](./channels-and-keys)
- [Encryption & Authentication](./encryption)
- [Firmware Internals](./firmware/overview)
