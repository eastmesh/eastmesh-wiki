---
title: packet-structure
description: Complete on-air packet format for MeshCore LoRa transmissions
published: true
date: 2026-12-07T00:00:00.000Z
tags: meshcore, technical, packets, protocol
---

# Packet Structure

Complete reference for the MeshCore over-the-air packet format. All transmissions between nodes follow this layout.

Checked against MeshCore firmware **v1.19.0** (December 2026). The upstream [packet format](https://github.com/meshcore-dev/MeshCore/blob/main/docs/packet_format.md) and [payload](https://github.com/meshcore-dev/MeshCore/blob/main/docs/payloads.md) documents are the authoritative references if anything here disagrees.

---

## Wire Format Overview

Every MeshCore packet on the LoRa channel follows this layout:

```
[Header: 1 byte]
[Transport Codes: 4 bytes]  ← only present for TRANSPORT_FLOOD or TRANSPORT_DIRECT route types
[Path Length: 1 byte]       ← encodes hop count + hash size (not a raw byte count)
[Path: 0–64 bytes]          ← hop_count × hash_size bytes
[Payload: 0–184 bytes]
```

**Maximum total packet size**: 255 bytes (`MAX_TRANS_UNIT = 255`)

Packets are dropped by the firmware if:
- the decoded path byte length (`hop_count × hash_size`) exceeds 64
- the path length byte uses the reserved hash-size code (`0b11`)
- `payload > 184 bytes`
- Total exceeds 255 bytes

---

## Header Byte

The single-byte header is a bitfield packed as `0bVVPPPPRR`:

| Bits | Mask | Field | Description |
|------|------|-------|-------------|
| 0–1 | `0x03` | Route Type | Controls how packet is forwarded (flood vs. direct) |
| 2–5 | `0x3C` | Payload Type | One of 13 defined message types (`0x0C`–`0x0E` reserved) |
| 6–7 | `0xC0` | Payload Version | Currently always `0x00` (VER_1) |

### Route Types

| Value | Name | Description |
|-------|------|-------------|
| `0x00` | `TRANSPORT_FLOOD` | Flood with 4-byte transport codes prepended |
| `0x01` | `FLOOD` | Standard flood; path field accumulates node hashes in transit |
| `0x02` | `DIRECT` | Directed delivery with explicit hop-by-hop path |
| `0x03` | `TRANSPORT_DIRECT` | Direct routing with transport codes |

### Payload Types

| Value | Name | Description |
|-------|------|-------------|
| `0x00` | `REQ` | Encrypted request (dest, src, MAC, timestamp, type, data) |
| `0x01` | `RESPONSE` | Encrypted response (dest, src, MAC, 4-byte tag, content) |
| `0x02` | `TXT_MSG` | Encrypted peer-to-peer text message |
| `0x03` | `ACK` | Acknowledgement (4-byte CRC of message data) |
| `0x04` | `ADVERT` | Node advertisement (signed, unencrypted) |
| `0x05` | `GRP_TXT` | Group/channel text message |
| `0x06` | `GRP_DATA` | Group/channel binary datagram |
| `0x07` | `ANON_REQ` | Anonymous encrypted request (used for room server login) |
| `0x08` | `PATH` | Path return — reverse route carried back to sender |
| `0x09` | `TRACE` | Path trace — collects per-hop SNR data |
| `0x0A` | `MULTIPART` | Fragmented multi-packet message |
| `0x0B` | `CONTROL` | Control/discovery data |
| `0x0F` | `RAW_CUSTOM` | Application-defined raw bytes |

---

## Path Length Byte

The path length byte is **not** a raw byte count. It packs two values:

| Bits | Field | Meaning |
|------|-------|---------|
| 0–5 | Hop count | Number of path hashes (`0`–`63`) |
| 6–7 | Hash size code | `hash_size − 1`: `0b00` = 1 byte, `0b01` = 2 bytes, `0b10` = 3 bytes, `0b11` = reserved |

Examples: `0x05` = 5 hops × 1 byte (5 path bytes); `0x45` = 5 hops × 2 bytes (10 path bytes); `0x8A` = 10 hops × 3 bytes (30 path bytes).

Multi-byte path hashes reduce hash collisions between nodes in busy meshes. Firmware v1.12.0 and older only understands 1-byte hashes; from v1.14 repeaters forward all hash sizes. The hash size a node uses for its own traffic is set with `set path.hash.mode` (repeaters) or by the companion app. Some regional presets specify a hash size (for example, the "New Zealand (Narrow)" preset uses 2-byte hashes).

---

## Path Field

The path field serves dual purpose depending on route type:

**During FLOOD**: starts empty; each forwarding node **appends** its node hash (the first 1, 2, or 3 bytes of its Ed25519 public key, matching the packet's hash size) before retransmitting. By the time the packet reaches its destination, the path field is an ordered log of every hop traversed.

**During DIRECT**: contains the pre-determined sequence of node hashes for each intermediate hop. Each forwarding node checks whether the first hash matches its own. On match, it removes that hash and retransmits. When the hop count reaches 0, the node is the final destination.

**Limits**: maximum 63 hops (6-bit hop count) and 64 path bytes, so the practical hop limit is 63 with 1-byte hashes, 32 with 2-byte hashes, and 21 with 3-byte hashes.

---

## Transport Codes

When route type is `TRANSPORT_FLOOD` or `TRANSPORT_DIRECT`, four bytes of transport codes follow the header:

```
[transport_code_1: uint16_t, little-endian]  ← calculated from the region scope
[transport_code_2: uint16_t, little-endian]  ← reserved
```

Repeaters check the transport code against their region map and can selectively suppress forwarding. This allows region scoping — preventing floods from crossing administrative boundaries. See [Repeater Regions & Unscoped Messages](./repeater-regions).

---

## Payload Layouts by Type

### ADVERT (0x04) — Node Advertisement

Broadcast periodically by all node types. Unencrypted but signed.

```
[public_key:  32 bytes]  Ed25519 public key (node identity)
[timestamp:    4 bytes]  Unix epoch, little-endian
[signature:   64 bytes]  Ed25519 signature over public_key || timestamp || appdata
[appdata:   variable]    See flags below
```

**Appdata flags byte** (bitmask):

| Bits | Mask | Meaning |
|------|------|---------|
| 0–3 | `0x0F` | Node type: 0=none, 1=Companion/Chat, 2=Repeater, 3=Room server, 4=Sensor |
| 4 | `0x10` | `ADV_LATLON_MASK`: followed by `int32_t lat, lon` (×1E6 scale) |
| 5 | `0x20` | `ADV_FEAT1_MASK`: followed by 2 bytes (reserved for future use) |
| 6 | `0x40` | `ADV_FEAT2_MASK`: followed by 2 bytes (reserved for future use) |
| 7 | `0x80` | `ADV_NAME_MASK`: node name occupies the rest of the appdata |

### TXT_MSG (0x02) — Encrypted Text Message

Peer-to-peer private message. All content from `cipher_mac` onward is encrypted.

```
[dest_hash:     1 byte]  First byte of destination's public key
[src_hash:      1 byte]  First byte of sender's public key
[cipher_mac:    2 bytes] HMAC-SHA256 truncated to 2 bytes (authentication tag)
--- encrypted ---
[timestamp:     4 bytes] Unix epoch, little-endian
[type_attempt:  1 byte]  Lower 2 bits = retry attempt (0–3); upper 6 bits = txt_type
[message:    variable]   UTF-8 text (rest of the decrypted payload)
```

`txt_type` values: `0` = plain text, `1` = CLI data (command or reply), `2` = signed plain text (first 4 bytes are the sender's public-key prefix), `3` = explicit CLI command (v1.18+).

### ACK (0x03) — Acknowledgement

Sent in reply to confirm receipt of a message.

```
[crc: 4 bytes]  SHA256(timestamp || type_attempt || text || sender_pubkey), truncated to 4 bytes
```

The receiving node verifies the CRC matches the previously sent message. This also serves as a round-trip-time measurement point.

### PATH (0x08) — Path Return

Sent by the destination after receiving a flood packet, carrying the reverse route back to the originator.

```
[dest_hash:      1 byte]
[src_hash:       1 byte]
[cipher_mac:     2 bytes]
--- encrypted ---
[path_length:    1 byte]   Same encoding as the packet path length byte
[path:        variable]  Ordered node hashes (the route back to the destination)
[extra_type:     1 byte]
[extra_payload: variable]
```

### GRP_TXT / GRP_DATA (0x05, 0x06) — Group Channel Messages

Group/channel messages are keyed per-channel rather than per-contact.

```
[channel_hash: 1 byte]  First byte of SHA-256 of the channel's shared key
[cipher_mac:   2 bytes] HMAC-SHA256 truncated, over ciphertext
[ciphertext: variable]  AES-128-ECB encrypted content
```

For `GRP_TXT`, the plaintext is `timestamp (4) + flags (1) + "<sender name>: <message>"`. The sender name is ordinary, unverified text. For `GRP_DATA`, the plaintext is `data_type (2) + data_len (1) + data`.

### ANON_REQ (0x07) — Request From a Non-Contact

Used for logins to room servers, repeaters, and sensors, and for some anonymous repeater queries (regions, owner info, clock), where the receiver does not yet know the sender's public key.

```
[dest_hash:          1 byte]
[sender_pubkey:     32 bytes] Sender's own Ed25519 public key (its normal identity)
[cipher_mac:         2 bytes]
[ciphertext:      variable]  Encrypted with the ECDH secret of sender + destination
```

The sender's public key is sent in the clear. This packet type is "anonymous" only in that the sender does not need to be in the receiver's contact list — it does **not** hide the sender's identity.

### TRACE (0x09) — Path Trace

Diagnostic packet that collects per-hop SNR as it traverses the mesh.

Sent as a DIRECT packet:

```
[tag:         4 bytes]  Random tag chosen by the sender
[auth_code:   4 bytes]
[flags:       1 byte]   Lower 2 bits = path hash size code
[path_hashes: variable] The node hashes the trace should visit
```

The SNR measurements are written into the packet's **path field** as it travels: each hop on the route appends one byte, the SNR at which it received the packet. SNR bytes are `int8_t` in quarter-dB units (divide by 4 for dB).

### CONTROL (0x0B) — Control/Discovery

```
[flags:    1 byte]  Upper 4 bits = sub_type
[data:  variable]   Unencrypted
```

Current sub-types include node discovery request (`0x8`) and response (`0x9`), used by the companion app's "discover nearby nodes" feature.

---

## Size Constants Reference

| Constant | Value | Notes |
|----------|-------|-------|
| `MAX_TRANS_UNIT` | 255 bytes | Maximum total on-wire packet size |
| `MAX_PACKET_PAYLOAD` | 184 bytes | Maximum payload field length |
| `MAX_PATH_SIZE` | 64 bytes | Maximum path field length in bytes |
| `PATH_HASH_SIZE` | 1 byte | Legacy/default node hash size; 2- and 3-byte hashes are signalled in the path length byte |
| `PUB_KEY_SIZE` | 32 bytes | Ed25519 public key |
| `PRV_KEY_SIZE` | 64 bytes | Ed25519 private key (expanded form) |
| `SIGNATURE_SIZE` | 64 bytes | Ed25519 signature |
| `CIPHER_KEY_SIZE` | 16 bytes | AES-128 key |
| `CIPHER_BLOCK_SIZE` | 16 bytes | AES block size |
| `CIPHER_MAC_SIZE` | 2 bytes | Truncated HMAC tag |
| `MAX_ADVERT_DATA_SIZE` | 32 bytes | Maximum advertisement appdata |
| `MAX_HASH_SIZE` | 8 bytes | Seen-packet dedup hash entry size |

---

## Example: Decoding a Header Byte

Given header byte `0x12`:

```
Binary:       0 0 0 1 0 0 1 0
Bits 6–7:     00  → Version = 0 (VER_1)
Bits 2–5:   0100  → Payload type = 0x04 = ADVERT
Bits 0–1:     10  → Route type = 0x02 = DIRECT
```

This is a directly-routed advertisement packet.

---

## Related Pages

- [Routing Algorithm](./routing)
- [Encryption & Authentication](./encryption)
- [Channels & Keys](./channels-and-keys)
- [Firmware Internals](./firmware/overview)
