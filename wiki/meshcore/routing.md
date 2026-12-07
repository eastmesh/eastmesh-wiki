---
title: routing
description: MeshCore packet routing algorithm — hybrid flood and path-cached direct routing
published: true
date: 2026-12-07T00:00:00.000Z
tags: meshcore, technical, routing, protocol
---

# Routing Algorithm

MeshCore uses a hybrid routing scheme that combines initial flood discovery with path-cached direct routing for all subsequent messages. This design dramatically reduces airtime compared to pure flooding while maintaining resilience and self-healing capability.

Defaults and command names on this page were checked against MeshCore firmware **v1.19.0** (December 2026).

---

## Overview: Three Phases

Every conversation between two nodes follows this lifecycle:

```
Phase 1: Discovery Flood    → packet traverses the mesh, building a path record
Phase 2: Path Return        → destination sends the reverse route back
Phase 3: Cached Direct      → all future messages use the known path directly
```

When a path fails (no ACK received), the firmware resets to Phase 1 automatically.

---

## Phase 1 — Discovery Flood

**Trigger**: sender has no cached path to destination (`out_path_len == -1`)

The sender transmits the message with route type `ROUTE_TYPE_FLOOD`. The path field starts **empty**.

At each intermediate repeater:
1. Node receives the flood packet
2. Node checks its duplicate suppression table — if seen before, drop it
3. Node checks the hop count against its hop limit (`flood.max`, or `flood.max.unscoped` / `flood.max.advert` for those packet kinds)
4. Node runs loop detection (`loop.detect`, default `minimal`): if its own hash already appears too many times in the path, the packet is dropped
5. If eligible, node **appends its own node hash** (1, 2, or 3 bytes, matching the packet's hash size) to the path field
6. Node schedules retransmission (with a random delay — see Retransmission Timing below)

When the destination receives the packet, the path field contains an ordered sequence of every intermediate hop's node hash.

**Example** (3-hop path):
```
Sender → RepeaterA → RepeaterB → RepeaterC → Destination
                                              path = [A_hash, B_hash, C_hash]
```

---

## Phase 2 — Path Return

After receiving the flooded message, the destination node:
1. Reverses the accumulated path
2. Wraps it in a `PAYLOAD_TYPE_PATH` packet
3. Sends it back toward the originator (may flood again, or use the reversed path directly)

When the originator receives the PATH packet, it stores the route:
```
ContactInfo.out_path[]    = reversed path bytes
ContactInfo.out_path_len  = number of hop bytes
```

This path is now cached for all future messages to that contact.

---

## Phase 3 — Cached Direct Routing

All subsequent messages use route type `ROUTE_TYPE_DIRECT` with the stored path pre-populated in the path field.

At each hop along the path:
1. Forwarding node checks: does the first hash in the path match my node hash?
2. **Yes**: remove that hash from the path and retransmit after a short random delay (high priority)
3. **No**: ignore the packet entirely

When the hop count reaches 0 after stripping, the packet has reached its destination.

This results in:
- No redundant retransmissions from nodes not on the path
- Minimal airtime consumption per message
- Deterministic delivery along the known best route

**Airtime savings**: Compared to perpetual flooding, cached direct routing can reduce airtime by ~95–98% for repeated messages on a stable topology.

---

## Path Failure and Reset

If the sender does not receive an ACK after its retry attempts, the cached path is reset (in the companion app this is automatic, and you can also reset a contact's path manually):

```
ContactInfo.out_path_len = -1   // forces next send to flood again
```

The next message triggers a new discovery flood, re-learning the current best path. This provides self-healing behaviour when topology changes (node goes offline, new repeater added, etc.).

---

## Duplicate Suppression

The `SimpleMeshTables` class prevents loops and redundant processing using a single **seen-packet table** of 160 entries, each an 8-byte packet hash (ACKs are tracked in the same table).

The table uses **cyclic (ring buffer) replacement** — the oldest entry is overwritten when full. `wasSeen()` performs a linear scan. Separate counters track `_direct_dups` and `_flood_dups` for statistics.

When a node receives a packet it has already processed, it is silently dropped at this stage before any routing decision is made.

---

## Retransmission Timing

To avoid simultaneous retransmissions from multiple nodes hearing the same packet, repeaters wait a **random delay** before retransmitting:

```
t     = estimated_airtime(packet) × factor
delay = random(0, 5 × t)
factor: txdelay (flood, default 0.5) or direct.txdelay (direct, default 0.3)
```

Adjust with `set txdelay <value>` and `set direct.txdelay <value>`.

### Optional SNR-based receive delay

Repeaters and room servers can also delay *processing* of received flood packets based on link quality, so nodes that heard a packet well act first:

```
delay = (rxdelay_base^(0.85 - score) - 1.0) × air_time
```

Where `score` is derived from the received SNR and packet length. This is **off by default** (`rxdelay` = 0) on current repeater firmware; enable it with `set rxdelay <base>` only if your local mesh has agreed to. Delays under 50 ms are ignored and the maximum is 32 s.

---

## Hop Limit

Each repeater has configurable flood hop limits (range 0–64):

| Setting | Applies to | Default |
|---------|-----------|---------|
| `flood.max` | Flood packets in general | 64 |
| `flood.max.unscoped` | Floods with no region scope | 64 (tracks `flood.max` until set) |
| `flood.max.advert` | Flooded adverts | 8 |

```
CLI: set flood.max <0–64>
```

A repeater stops forwarding a flood packet once its hop count reaches the limit. Many local meshes set a lower `flood.max` than the default to stop floods spreading across a large network; agree the value with neighbouring operators.

For direct packets, the effective hop limit is the length of the stored path (at most 63 hops, and fewer with 2- or 3-byte hashes).

---

## Priority Scheme

The `Dispatcher` uses a numeric priority queue (0 = highest priority):

| Packet Type | Priority | Notes |
|-------------|----------|-------|
| Direct-routed messages | 0 | Highest priority |
| Flood packets | Higher number | Lower priority than direct traffic |
| Trace packets | 5 | Diagnostic, low priority |

---

## Airtime Budget and Duty Cycle

The firmware enforces an airtime budget to respect duty cycle limits:

```
duty_cycle = 1 / (1 + airtime_factor)
default airtime_factor = 1.0  →  50% duty cycle
```

The `Dispatcher` keeps a transmit-time budget that refills over a rolling window at the duty-cycle rate. If the budget runs low, queued transmissions wait until enough budget has accumulated.

For regions with strict duty-cycle requirements, set the explicit percentage (for example, `set dutycycle 10` for a 10% limit; added in firmware v1.15.0). `set af` is retained for compatibility but deprecated from v1.15.0 onward.

---

## Channel Activity Detection (CAD)

Hardware Channel Activity Detection before transmitting is **off by default** on repeaters; enable it with `set cad on`. Separately, an RSSI-based "interference threshold" (`set int.thresh`, default off) can make the node wait when the channel is busy. Related timers:

- CAD fail max duration: 4000 ms — if the channel stays busy for 4 seconds, a CAD timeout error is flagged
- Stuck-radio watchdog: 8000 ms — flags an error if the radio has not returned to receive mode
- `NOISE_FLOOR_CALIB_INTERVAL = 2000 ms` — noise floor sampling interval

---

## Neighbour Table (Repeaters)

Repeaters maintain a neighbour table of nearby repeater-type nodes they have directly heard:

```
NeighbourInfo {
    mesh::Identity id
    uint32_t advert_timestamp
    uint32_t heard_timestamp
    int8_t snr               // stored as SNR × 4, divide by 4 for dB
}
```

Up to `MAX_NEIGHBOURS` entries (50 on most builds, 8 on some memory-constrained boards). Only populated from zero-hop ADVERT packets from other repeaters. Used for local mesh topology awareness and path selection heuristics.

---

## Rate Limiting

Repeaters apply rate limiting to protect against abuse:

- **`discover_limiter`**: throttles path-discovery flood requests — prevents a compromised or misbehaving node from saturating the mesh with discovery floods
- **`anon_limiter`**: throttles anonymous requests (room server login) — prevents DoS via repeated anonymous login attempts

---

## Transport Codes and Region Scoping

`ROUTE_TYPE_TRANSPORT_FLOOD` packets carry 4 bytes of transport codes; the first 16-bit code is calculated from the region scope. Repeaters check it against their region map and forward only scopes that are defined and flood-allowed (`region allowf` / `region denyf`). Packets with no transport code are "unscoped" and are controlled by the `*` entry and `flood.max.unscoped`.

This enables administrative boundaries within a larger network — for example, separating state-level mesh regions. See [Repeater Regions & Unscoped Messages](./repeater-regions) for configuration.

---

## Routing State Summary

| Condition | `out_path_len` | Next Action |
|-----------|---------------|-------------|
| New contact / path unknown | `-1` | Send as FLOOD, accumulate path |
| Path known and valid | `> 0` | Send as DIRECT with cached path |
| ACK timeout / path failure | reset to `-1` | Trigger new FLOOD discovery |
| Contact out of range | stays `-1` | Message queued, retry on next advert heard |

---

## Related Pages

- [Packet Structure](./packet-structure)
- [Node Roles](./node-roles)
- [Radio Layer](./radio-layer)
- [Firmware Internals](./firmware/overview)
