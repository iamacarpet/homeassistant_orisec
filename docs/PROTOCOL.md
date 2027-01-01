# Orisec ControlPlus2 & Engineer Protocol Reference

This document describes the binary UDP UDL protocol used by the Orisec alarm panel family (CP10, CP20, CP40, CP200, EP100, WCP40, CK/T10, CK/T20, CK/T60, and Z-variants), covering both the end-user **ControlPlus2** command set and the full **Engineer** programming and diagnostics command set.

## Table of Contents

- [Transport](#transport)
- [Packet Format](#packet-format)
- [CRC16](#crc16)
- [Panel String Character Encoding](#panel-string-character-encoding)
- [Command Reference Overview](#command-reference-overview)
- [Authentication, Panel Info & Session State](#authentication-panel-info--session-state)
- [System Config TLV (CMD 20)](#system-config-tlv-cmd-20)
- [Live Status Queries](#live-status-queries)
- [System Output State Array (CMD 10320)](#system-output-state-array-cmd-10320)
- [Control Commands (CMD 6 & CMD 11)](#control-commands-cmd-6--cmd-11)
- [Virtual Keypad & LCD Protocol (CMD 9 & CMD 10)](#virtual-keypad--lcd-protocol-cmd-9--cmd-10)
- [Event Log (CMD 12)](#event-log-cmd-12)
- [Density / UR Fog Generator (CMD 23)](#density--ur-fog-generator-cmd-23)
- [Live Hardware Diagnostics (CMD 10810, 10840, 12510)](#live-hardware-diagnostics-cmd-10810-10840-12510)
- [Camera Configuration (CMD 7720)](#camera-configuration-cmd-7720)
- [Panel Clock (CMD 9110–9160)](#panel-clock-cmd-91109160)
- [Building Engineer UIs, Config Editors & Diagnostic Tools](#building-engineer-uis-config-editors--diagnostic-tools)
- [Engineer Programming Protocol Reference](#engineer-programming-protocol-reference)
- [Connection State Machine](#connection-state-machine)
- [Cloud Relay Protocol](#cloud-relay-protocol)
- [Cloud HTTP Helper APIs (Reference)](#cloud-http-helper-apis-reference)
- [Practical Notes](#practical-notes)

---

## Transport

The protocol operates over UDP with two transport modes:

### Local LAN (Direct)

- **Port:** `20202` (default; note that some CP20 panels on newer firmware have been observed communicating on UDP `10101` or refusing `20202`)
- **Encryption:** None — raw binary packets
- **Addressing:** Direct to panel IP on the local network
- **Latency:** Typically < 10ms on newer panels, though some CP20 / CM2 Wi-Fi combinations can take 1.3–4.3 seconds to respond to authentication
- **Push notifications:** Not available; clients must poll

This is the preferred mode for home automation integrations and local configuration tools. The panel listens for UDP datagrams on its local port and responds to the same source address.

> **Session exclusivity note:** Many CM2 modules appear to permit only a single active session at a time. Continuous local polling can cause the official ControlPlus2 mobile app to report the panel as offline until local polling stops.

### Cloud Relay

- **Port:** `15000`
- **Servers:** Round-robin across multiple relay hosts (dynamically refreshed via `/api/app/getservers`):
  - `UKDC1.fireandsecurityapps.co.uk`
  - `UKDC2.fireandsecurityapps.co.uk`
  - `orisec.hopto.org`
  - `orisec2.hopto.org`
- **Encryption:** XOR-based stream cipher (see [Cloud Relay Protocol](#cloud-relay-protocol))
- **Authentication:** Requires the 16-character panel serial number, plus an optional authorisation key (only if an Authorisation Code is configured on the panel/CM2)

The cloud relay acts as a NAT traversal service: the client sends UDP packets to the relay server, which forwards them to the panel (which maintains an outbound connection to the server).

> **Note on cloud relay usage:** This integration intentionally uses **local LAN UDP only** and does not implement cloud relay polling. Orisec's terms and conditions for third-party access to their cloud relay infrastructure are unclear, and long-term, persistent polling via the cloud relays could risk rate-limiting or having a unit blocked. The cloud protocol details below are documented for reference only.

---

## Packet Format

### Request Packet (`LoadUdlPkt`)

All request packets follow a fixed structure:

```
Offset  Size  Field
──────  ────  ─────────────────────
0       2     Total packet length (LE uint16)
2       2     Command ID (LE uint16)
4       2     Start index (LE uint16, 1-based)
6       2     Count (LE uint16)
8       2     Data length (LE uint16, 0 for queries)
10      N     Data payload (if data_length > 0)
N+10    2     CRC16 checksum (LE uint16)
```

All multi-byte fields are **little-endian**.

**Minimum packet:** 12 bytes (no data payload — the `data_length` field at offset 8 is `0`, and the CRC occupies bytes 10–11).

### Multi-Command Packets (`AddUdlPkt`)

Multiple commands can be chained into a single packet. Each additional command appends an 8-byte header (and optional payload) before the CRC:

```
[total_len] [cmd1 header] [cmd1 data?] [cmd2 header] [cmd2 data?] ... [CRC16]
```

The total length field at offset 0 is updated to reflect the full packet size. The CRC at the end covers all bytes from offset 0 to `total_len - 2`.

### Data / Write Packets (`LoadDataPkt`)

When sending control data or writing configuration values:

```
Offset  Size  Field
──────  ────  ─────────────────────
0       2     Total length = data_len + 12
2       2     Command ID
4       2     Start index (1-based)
6       2     Count
8       2     Data length (N)
10      N     Data bytes
10+N    2     CRC16
```

> **Variable-width write sizing:** Several programming bitmask opcodes (such as `1140`, `1160`, `2140–2190`, `2310`, `2320`, `3130–3190`, `4110–4170`, `8140`, `8150`, `8240`) vary in byte width by panel model and firmware (for example, 1 byte vs. 2 bytes vs. 4 bytes for area bitmasks on larger panels). Clients should record the per-item byte width `item_size = data_len / count` observed when reading each opcode and reuse that exact width when serialising write payloads.

### Response Packet

Responses follow a similar structure with one important difference: offset `+4` in each block header is the **total item count** (`count`), so for fixed-width arrays the per-item byte width is `item_size = data_len / count`.

```
Offset  Size  Field
──────  ────  ─────────────────────
0       2     Total response length (LE uint16)
2+      8     Command block header (repeating):
              [2] Command ID
              [2] Start index (1-based)
              [2] Item count (total items in response)
              [2] Data length (bytes)
              [N] Payload data
...           More command blocks
N       2     CRC16 checksum
```

**Parsing a response:**
1. Read `total_length` from bytes 0–1.
2. Set `end = total_length - 2` (exclude CRC).
3. Start at offset `2`.
4. Read command header (8 bytes): `cmd`, `start`, `count`, `data_len`.
5. Read `data_len` bytes of payload.
6. Advance position by `8 + data_len`.
7. Repeat until `position >= end`.

### Acknowledgement Responses

When a command or configuration write is acknowledged without return data (e.g., login success, keypress accepted, programming write accepted), the response block has `data_len = 0`:

```
CMD 1,  start=1, count=0, data_len=0  → Login successful
CMD 6,  start=1, count=0, data_len=0  → Output / zone / VP control accepted
CMD 10, start=1, count=0, data_len=0  → Virtual keypad keys accepted
CMD 11, start=1, count=0, data_len=0  → Arm/disarm/PA keypress accepted
CMD 23, start=1, count=0, data_len=0  → Density Fog control accepted
```

---

## CRC16

The protocol uses a **CRC-16/CCITT (XMODEM)** lookup table (polynomial `0x1021`, MSB-first table generation) with initial value `0xFFFF`.

```python
def make_crc16_table():
    table = []
    for i in range(256):
        c = i << 8
        for _ in range(8):
            c = ((c << 1) ^ 0x1021) & 0xFFFF if (c & 0x8000) else (c << 1) & 0xFFFF
        table.append(c)
    return table

CRC16_TABLE = make_crc16_table()

def calc_crc16(data, count):
    crc = 0xFFFF
    for i in range(count):
        crc = CRC16_TABLE[(data[i] ^ crc) & 0xFF] ^ (crc >> 8)
    return crc & 0xFFFF
```

The CRC is computed over all bytes from offset `0` to `total_length - 2`, and stored in the final 2 bytes of the packet (little-endian).

The precomputed 256-entry `CRC16_TABLE` is also provided directly in [`custom_components/orisec/const.py`](../custom_components/orisec/const.py).

---

## Panel String Character Encoding

Text fields (zone names, area names, user names, system text, ARC strings, etc.) are transmitted as **variable-length NUL-terminated (`0x00`)** strings concatenated in the payload. When parsing multi-string responses, advance past each string's trailing `0x00` terminator (`len(string) + 1` bytes).

Standard printable ASCII (`0x20..0x7E`) is transmitted verbatim. Extended accented Latin and Greek characters use Orisec's single-byte character table:

| Byte (Dec) | Byte (Hex) | Character(s) | Byte (Dec) | Byte (Hex) | Character(s) |
|---:|---:|---|---:|---:|---|
| `174` | `0xAE` | `á` | `188` | `0xBC` | `î` |
| `175` | `0xAF` | `ó` | `189` | `0xBD` | `ê` |
| `176` | `0xB0` | `ñ` | `200` | `0xC8` | `Γ` / `γ` |
| `177` | `0xB1` | `Á` | `201` | `0xC9` | `Δ` / `δ` |
| `178` | `0xB2` | `é` | `202` | `0xCA` | `Θ` / `θ` |
| `179` | `0xB3` | `í` | `203` | `0xCB` | `Λ` / `λ` |
| `180` | `0xB4` | `ú` | `204` | `0xCC` | `Ξ` / `ξ` |
| `183` | `0xB7` | `ô` | `205` | `0xCD` | `Π` / `π` |
| `184` | `0xB8` | `è` | `206` | `0xCE` | `Σ` / `σ` |
| `185` | `0xB9` | `à` | `207` | `0xCF` | `Φ` / `φ` |
| `186` | `0xBA` | `â` | `208` | `0xD0` | `Ψ` / `ψ` |
| `187` | `0xBB` | `ç` | `209` | `0xD1` | `Ω` |

> **Greek lookalike transliteration on write:** Greek characters that share ASCII forms (`Α/α`, `Β/β`, `Ε/ε`, `Ζ/ζ`, `Η/η`, `Ι/ι`, `Κ/κ`, `Μ/μ`, `Ν/ν`, `Ο/ο`, `Ρ/ρ`, `Τ/τ`, `Υ/υ`, `Χ/χ`, `ω`) are encoded as their ASCII equivalents (`A/a`, `B`, `E`, `Z`, `H/n`, `I`, `k`, `M/u`, `N/v`, `O/o`, `P/p`, `T/t`, `Y/t`, `X/x`, `w`).

**Field length limits (characters, excluding NUL terminator):**
- `2330` (Area Account #): 6
- `7620` (UDL Password), `8130` (User Name), `9410` (Device Text): 15
- `8160` (NFC Tag Serial): 19
- `8170` (Remote Keyfob Serial): 13
- `9210` (Logic Chain Text): 24
- All other text opcodes (`1120`, `2110`, `3510`, `3540`, `4180`, `5140`, `7110`, `7120`, `7150`, `7190`, `7210`, `7510–7530`, `8110`, `9310`): 20

---

## Command Reference Overview

| Range / CMD | Category | Access Level |
|---|---|---|
| `1`, `2`, `3`, `99`, `65500` | Auth, Panel Info, State/Keepalive, Errors, Relay Meta | All users |
| `6`, `11`, `20`, `23` | Controls, Arm/Disarm/PA, Fast Config TLV, Density Fog | User / Engineer |
| `9`, `10`, `12` | Virtual Keypad LCD, Keypad Keys, Event Log | All users |
| `1110–1250`, `1114`, `1141` | Zone Config & Capacity | Read (User/Eng), Write (Engineer) |
| `2110–2330` | Area Config & Timers | Read (User/Eng), Write (Engineer) |
| `3110–3620` | System Timers, Standards, Config, Text, Control Timers, Holidays, Radio, Voice | Read (`3510–3540` User), Read/Write (Engineer) |
| `4110–4180`, `4114` | Keypad Config & Capacity | Engineer |
| `5110–5140`, `5114` | Expander Config & Capacity | Engineer |
| `6110–6130`, `6114`, `6210`, `6214` | System Outputs & COM Ports | Engineer |
| `7110–7630`, `7114` | ARCs, Test Calls, Fast Format, Speech Dialler, UDL Options | Read (`7610` User), Read/Write (Engineer) |
| `7720` | Camera Config Strings | User |
| `8110–8260`, `8114` | User Config & Capacity | Read (`8120` User), Read/Write (Engineer) |
| `9110–9160` | Panel RTC Clock | All users (read-only) |
| `9210–9240`, `10410`, `10414` | Logic Chains & Chain Link Pool | Engineer |
| `9310–9320`, `9410` | Remote Control Outputs & System Device Text | Engineer |
| `10110`, `10120`, `10160` | Live Zone Status, Activity Timers, Extended Status 2 | All users |
| `10320`, `10340` | Live System Output Flags & Remote Output States | All users |
| `10810`, `10840` | Radio Device Telemetry / Vehicle Protector & Radio Model IDs | User (`10810` VP) / Engineer |
| `11140` | Zone Activity Trace Buffer (250 entries) | All users |
| `12510` | Wired Bus Device Inventory & Status | Engineer |

---

## Authentication, Panel Info & Session State

| CMD | Name | Direction | Description |
|---:|---|---|---|
| `1` | Password | Req/Resp | Login. `start=1, count=1`, payload = raw ASCII password bytes (no NUL). Empty response (`data_len=0`) = access granted. |
| `2` | Panel Info | Req/Resp | Returns panel firmware version, variant, and model ID. |
| `3` | Panel State | Req/Resp | Keepalive & session info: log pointers, logged-in user number, and accessible area bitmask. |
| `99` | Error | Resp only | Error response. |
| `65500` | Cloud Server Status | Resp only | Cloud relay status/error sub-blocks (see [Server Response Handling](#server-response-handling)). |

### `CMD 2` — Panel Info Response

Request: `LoadUdlPkt(2, 1, 1)`.

```
Offset  Size  Field
──────  ────  ───────────────────────────────────────────────
0       1     Firmware major version (uint8)
1       1     Firmware minor version (uint8) → "{major}.{minor:02d}"
2..3    2     Reserved
4       1     panel_var (uint8; 1 = Z-variant)
5       1     panel_id (uint8)
```

#### Panel Types

| `panel_id` | Standard (`panel_var != 1`) | Z-Variant (`panel_var == 1`) | Notes |
|---:|---|---|---|
| `40` | `WCP40` | `WCP40` | Hardware Monitor bit 4 represents `"Onboard PA"` instead of `"Aux Tamper"` |
| `61` | `CK/T60` | `CK/T60` | |
| `110` | `CP10` | `ZP10` | |
| `111` | `CK/T10` | `ZKT10` | |
| `120` | `CP20` | `ZP20` | |
| `121` | `CK/T20` | `ZKT20` | |
| `140` | `CP40` | `ZP40` | |
| `160` | `EP100` | `ZP100` | |
| `200` | `CP200` | `CP200` | |
| *other* | `CP{panel_id}` | `CP{panel_id}` | Fallback format (e.g., `50` → `CP50`, `100` → `CP100`) |

### `CMD 3` — Panel State / Keepalive Response

Request: `LoadUdlPkt(3, 1, 1)`.

```
Offset  Size    Field
──────  ──────  ────────────────────────────────────────────────────────────
0..1    2       Reserved
2..3    2 LE    log_ptr (current event log pointer)
4..5    2 LE    log_ptr_man (manager/mandatory log pointer)
6..7    2 LE    user_number (0 = Engineer; 1+ = end users)
8..9    2 LE    user_area bitmask (or 4 bytes LE at 8..11 if data_len > 14)
```

> **Role checks:** Engineer-only sessions verify `user_number == 0`. End-user clients query `CMD 8120` (`user_type`) and `CMD 7610` (`udl_option`) after login, typically rejecting Duress users (`user_type == 7`) and blocking Engineer/Technician codes (`user_type <= 2`) unless `udl_option & 0x10` is enabled.

### `CMD 99` — Error Response

```
Offset  Size  Field
──────  ────  ───────────────────────────────────────────────
0       1     Error code (uint8)
1       1     Reserved
2..3    2 LE  Offending Command ID (uint16 LE)
```

| Error Code | Meaning | Handling |
|---:|---|---|
| `3` | **Password / Access Failed** | Fatal — login rejected or insufficient privilege. |
| `4` | **Session / Login Timeout** | Fatal — panel closed the idle session; client must re-authenticate with `CMD 1`. |
| `5` | **Command Not Supported** | **Non-fatal** — `data[2:4]` gives the unsupported opcode (e.g., `CMD 20` on older CP20 v04.01 firmware → fall back to `part_arm_mask = 7` and query capabilities individually). |

---

## System Config TLV (`CMD 20`)

Request: `LoadUdlPkt(20, 1, 1)`. Supported on newer panel firmware to fetch core capabilities and initial state in a single round trip. If unsupported, the panel responds with `data_len = 0` or `CMD 99` error `5`.

Payload consists of concatenated TLV records: `[tag (1B), len (1B), value (len B)]`.

| Tag (Dec) | Tag (ASCII) | Payload Layout |
|---:|---|---|
| `65` | `'A'` | **Areas & Quick Arm State:** `val[0]` = `max_areas`; `val[1]` = `entry_count`; followed by `entry_count` bytes, each encoding `area_idx = b & 0x1F` (0-based) and `state = b >> 5` (`0` = Disarmed, `1` = Part 1, `2` = Part 2, `3` = Part 3, `4` = Full Armed). Populates accessible areas and initial armed/ready state. |
| `80` | `'P'` | **Part-Arm Labels:** `val[0]` = `count`; followed by `count` sequential NUL-terminated strings (Part 1..3 names). |
| `83` | `'S'` | **Panel Serial Number:** ASCII string (`val[0..len-1]`). |
| `85` | `'U'` | **Panel UID:** `len` raw unsigned bytes. |
| `86` | `'V'` | **System Limits:** `val[0]` = `max_remote_outputs`; `val[1]` = `max_cameras`; `val[2]` = `part_arm_mask` (`b0`=P1, `b1`=P2, `b2`=P3); `val[3..4]` *(optional, if `len >= 5`)* = `instant_arming_disabled` (`uint16 LE` area bitmask). |
| `90` | `'Z'` | **Zone Summary:** `val[0]` = `max_zones`; `val[1]` = `entry_count`; followed by `entry_count` × 4-byte records: `[zone_idx_0based, zone_type, reserved, area_mask_1_to_8]`. *(Note: if `max_areas > 8`, discard the 1-byte `area_mask` and query `CMD 1140` for multi-byte area bitmasks.)* |

---

## Live Status Queries

| CMD | Name | Per-Item Size | Description |
|---:|---|---|---|
| `10110` | Zone Status | 2 bytes LE | Live zone loop state, tamper, mask, fault, omit, alarm, low battery (see bitfield below). |
| `10120` | Zone Timers | 2 bytes LE | Elapsed seconds since last zone activation (batch ≤ 100 when `max_zones > 60`, or ≤ 50 when `>= 100`). Zones with `< 600` s (10 min) are commonly treated as having recent activity. |
| `10160` | Zone Status 2 | 2 bytes LE | Extended zone status flags: **bit 7 (`0x0080`)** = Vehicle Protector armed/response confirmed; **bit 8 (`0x0100`)** = Zone Notify enabled. |
| `10320` | System Output State | `data_len / count` LE | 65–97 element array where each element is an **area bitmask** (see [System Output State Array](#system-output-state-array-cmd-10320)). |
| `10340` | Remote Output State | 1 byte | `0` = OFF, non-zero = ON (`start=1`, `count = max_rem_outputs + 1`). |
| `11140` | Activity Trace | 5 bytes | Ring buffer of 250 timestamped zone activations (read in batches of 50: `start = 1, 51, 101, 151, 201`). |

> **Note on `CMD 10610`:** Some earlier notes listed `10610` as "Zone Notifications", but the panel command for extended zone status and notification flags is **`10160`** (`10610` is not handled as a valid response block).

### `CMD 10110` — Zone Status Bitfield (`uint16 LE`)

| Bit(s) | Mask | Meaning |
|---|---|---|
| `0–1` | `0x0003` | Loop state: `0` = OK/Healthy, `1` = Active/Open, `2` = Tamper, `3` = Tamper (Short) |
| `2` | `0x0004` | Masked (anti-mask active) |
| `3` | `0x0008` | **Wireless zone (`wiring == 5`):** Signal Lost; **Wired zone:** Fault |
| `5–7` | `0x00E0` | Omitted / Bypassed (`0x20 \| 0x40 \| 0x80`) |
| `8` | `0x0100` | Zone in Alarm |
| `12` | `0x1000` | **Wireless zone (`wiring == 5`):** Low Battery; **Wired zone:** Fault |

### `CMD 11140` — Activity Trace Entry Layout (5 bytes)

```
Offset  Size  Field
──────  ────  ────────────────────────────────────────────────────────────
0       1     zone_id (1-based zone number; 0 = empty slot)
1..4    4 LE  Packed 32-bit timestamp (ts = b1 | b2<<8 | b3<<16 | b4<<24):
                second = b1 & 0x3F                             (bits  0..5,  0–59)
                minute = ((b1 >> 6) & 0x03) | ((b2 & 0x0F) << 2) (bits 6..11, 0–59)
                month  = (b2 >> 4) & 0x0F                      (bits 12..15, 1–12)
                hour   = b3 & 0x1F                             (bits 16..20, 0–23)
                day    = ((b3 >> 5) & 0x07) | ((b4 & 0x03) << 3) (bits 21..25, 1–31)
                year   = 2000 + (b4 >> 2)                      (bits 26..31, 2000–2063)
```

---

## System Output State Array (`CMD 10320`)

`CMD 10320` returns an array of area bitmasks (bit `k` = Area `k + 1`). Standard polling commonly requests `start=1, count=65` (indices `0..64`), though the panel defines **97 system flags (`0..96`)** and higher indices (such as `72`, `94`, `96`) can be queried by increasing `count` or `start`.

| Index (0-based) | Wire `start` | Flag Name | Description |
|---:|---:|---|---|
| 0 | 1 | `NotUsed` | Not Used |
| 1 | 2 | `ACFault` | AC Fault |
| 2 | 3 | `ATSFault` | ATS Fault |
| 3 | 4 | `SysOpen` | Disarmed / System Open |
| 4 | 5 | `JustDisarmed` | Just Disarmed |
| 5 | 6 | **`SysArmed`** | **Armed (Full or Part)** |
| 6 | 7 | **`SysStayArmed`** | **Part Armed** |
| 7 | 8 | `SysArmedAlarm` | Armed / Alarmed |
| 8 | 9 | `Bell` | Bell Active |
| 9 | 10 | `Strobe` | Strobe Active |
| 10 | 11 | **`SysAlarm`** | **Alarm** |
| 11 | 12 | `ConfirmedAlarm` | Confirmed Alarm |
| 12 | 13 | `ConfirmedPaAlarm` | Confirmed PA |
| 13 | 14 | `AlarmAbort` | Alarm Abort |
| 14 | 15 | `SysFire` | Fire Alarm |
| 15 | 16 | `SysPA` | PA Alarm |
| 16 | 17 | `SysDuress` | Duress Alarm |
| 17 | 18 | `Sys24hr` | 24hr Alarm |
| 18 | 19 | `SysMedical` | Medical Alarm |
| 19 | 20 | `SysTamper` | Tamper Alarm |
| 20 | 21 | **`Ready`** | **Ready to Arm** |
| 21 | 22 | `SysTrouble` | Fault / Trouble |
| 22 | 23 | `SysAlert` | Alert |
| 23 | 24 | `SysBypass` | Zones Omitted / Bypassed |
| 24 | 25 | `OnSoakTest` | Zone on Soak Test |
| 25 | 26 | `InWalkTest` | In Walk Test |
| 26 | 27 | `Flash1Sec` | Flash 1 Sec |
| 27 | 28 | `UserTestActive` | User Test Active |
| 28 | 29 | `PstnFault` | PSTN Fault |
| 29 | 30 | `PstnOffHook` | PSTN Off Hook |
| 30 | 31 | `PstnRing` | PSTN Ringing |
| 31 | 32 | `BatteryFault` | Battery Fault |
| 32 | 33 | `BoxTampFault` | Box Tamper Fault |
| 33 | 34 | `AuxTampFault` | Aux Tamper Fault |
| 34 | 35 | `BellTampOpen` | Bell Tamper Fault |
| 35 | 36 | `EngOnSite` | Engineer On-Site |
| 36 | 37 | `DetReset` | Detector Reset |
| 37 | 38 | `Switch12V` | Detector Latch |
| 38 | 39 | `DetTest` | Detector Test |
| 39 | 40 | `SystemLowVolts` | System Low Volts |
| 40 | 41 | **`InExit`** | **In Exit (Arming)** |
| 41 | 42 | **`InEntry`** | **In Entry (Pending)** |
| 42 | 43 | `In2ndEntry` | In 2nd Entry |
| 43 | 44 | **`InAlarm`** | **In Alarm** |
| 44 | 45 | `SysAuxiliary` | Auxiliary Alarm |
| 45 | 46 | `SysWarning` | Warning Alarm |
| 46 | 47 | `SecurityKey` | Keypads Locked |
| 47 | 48 | `OpFault` | Output Fault |
| 48 | 49 | `CallEngineer` | Call Engineer / ARC |
| 49 | 50 | `DeviceFault` | Device Fault |
| 50 | 51 | `ServiceRequired` | Service Required |
| 51 | 52 | `CleanerBypassed` | Cleaner Omitted |
| 52 | 53 | `Smoke2Wire` | 2-Wire Smoke |
| 53 | 54 | `SmokeAlarm` | 2-Wire Smoke Alarm |
| 54 | 55 | `SmokeFault` | 2-Wire Smoke Fault |
| 55 | 56 | `DoorAccess` | Door Access |
| 56 | 57 | `AlarmTest` | Alarm Test |
| 57 | 58 | **`PanelAcOn`** | **Panel AC On** |
| 58 | 59 | `ResetActive` | Reset Active |
| 59 | 60 | `ArmingFailed` | Arming Failed |
| 60 | 61 | `ConfirmDevice` | Confirm Device |
| 61 | 62 | **`StayArm1`** | **Part Arm 1** |
| 62 | 63 | **`StayArm2`** | **Part Arm 2** |
| 63 | 64 | **`StayArm3`** | **Part Arm 3** |
| 64 | 65 | `PstnSendSuccessful` | PSTN Successful |
| 65 | 66 | `PstnSendFailed` | PSTN Failed |
| 66 | 67 | `ComsFault` | Coms Module Fault |
| 67 | 68 | `RandomOutput` | Random Output |
| 68 | 69 | `MessageWaiting` | Message Waiting |
| 69 | 70 | `ClockAlarm` | Clock Alarm |
| 70 | 71 | `TimerAlarm` | Timer Alarm |
| 71 | 72 | `CodeTamper` | Code Tamper |
| 72 | 73 | `En50131Fault` | EN50131 Fault |
| 73 | 74 | `AuxFuseFault` | Aux Fuse Fault |
| 74 | 75 | `BellFuseFault` | Bell Fuse Fault |
| 75 | 76 | `NetFuseFault` | Net Fuse Fault |
| 76 | 77 | `RemTest` | Remote Test |
| 77 | 78 | `BellLight` | Bell Backlight |
| 78 | 79 | `BellPwrTest` | Bell Power Off |
| 79 | 80 | `BellFault` | Bell Fault |
| 80 | 81 | `ExpFault` | Expander Fault |
| 81 | 82 | `ExpTamper` | Expander Tamper |
| 82 | 83 | `KeypadTamper` | Keypad Tamper |
| 83 | 84 | `ChimeEnabled` | Chime Enabled |
| 84 | 85 | `Inactivity` | Zone Inactivity |
| 85 | 86 | `Flood` | Flood Alarm |
| 86 | 87 | `CarbonMon` | CO Alarm |
| 87 | 88 | `KeyfobBsExit` | Keyfob Exit |
| 88 | 89 | `ComfortLights` | Comfort LEDs |
| 89 | 90 | `WirelessLeds` | Wireless LEDs |
| 90 | 91 | `WirelessSleep` | Wireless Sleep |
| 91 | 92 | `GeneralFault` | General Fault |
| 92 | 93 | `ZoneLockOut` | Zone Re-Arm Lock |
| 93 | 94 | `InstantEntry` | Instant Alarm |
| 94 | 95 | `FullArmed` | Full Armed |
| 95 | 96 | `UsersOnSite` | Users On Site |
| 96 | 97 | `AlarmSounding` | Alarm Sounding |

### Alarm State Derivation

To determine the alarm state for a given area (`area_index` is 0-based):

```python
bit = 1 << area_index

if sos[10] & bit:          # SysAlarm
    state = "triggered"
elif sos[5] & bit:         # SysArmed
    if sos[6] & bit:       # SysStayArmed (Part Armed)
        state = "armed_home"
        if sos[61] & bit: part = 1
        elif sos[62] & bit: part = 2
        elif sos[63] & bit: part = 3
    else:
        state = "armed_away"
elif sos[40] & bit:        # InExit
    state = "arming"
elif sos[41] & bit:        # InEntry
    state = "pending"
else:
    state = "disarmed"
```

---

## Control Commands (`CMD 6` & `CMD 11`)

### `CMD 6` — Output, Zone Omit, Zone Notify & Vehicle Protector Control

Header: `LoadDataPkt(6, 1, 1, payload)` (`data_len = 4`). Empty ACK (`data_len = 0`) on success.

| Action (`payload[3]`) | Purpose | `payload[0..1]` | `payload[2]` | Notes |
|---:|---|---|---|---|
| `2` | **Toggle Remote Output** | `uint16 LE` = `2000 + output_num` (1-based) | `new_state` (`0` = OFF, `1` = ON; `current ^ 1`) | Re-read `CMD 10340` |
| `3` | **Toggle Zone Omit** | `[zone_num (1-based), 0]` | `2` (toggle) | Re-read `CMD 10110`. Standard/Manager/Master users (`user_type` `3..6`). |
| `4` | **Toggle Zone Notify** | `[zone_idx (0-based!), 0]` | `2` (toggle) | Re-read `CMD 10160`. Note: uses 0-based `zone_idx` (unlike actions `3` and `5`). |
| `5` | **Toggle Vehicle Protector** | `[zone_num (1-based), 0]` | `2` (toggle) | Re-read `CMD 10160` & `CMD 10810`. Only valid when VP telemetry `byte[32] & 0x10 != 0`. |

### `CMD 11` — Keypress (Arm / Disarm / Reset / Panic)

Header: `LoadDataPkt(11, 1, 1, payload)` (`data_len = 4`). Empty ACK (`data_len = 0`) on success.

```
Offset  Size  Field
──────  ────  ─────────────────────────────────────────
0       1     key_code (uint8)
1..3    3 LE  24-bit Area Bitmask (bit 0 = Area 1 ... bit 23 = Area 24)
```

| `key_code` | Action | Notes |
|---:|---|---|
| `0` | Full Arm | Re-sending during exit terminates exit delay (Quick/Instant Arm) if enabled. |
| `1` | Part Arm 1 | Re-sending during exit terminates exit delay if enabled. |
| `2` | Part Arm 2 | Re-sending during exit terminates exit delay if enabled. |
| `3` | Part Arm 3 | Re-sending during exit terminates exit delay if enabled. |
| `4` | Disarm | |
| `99` (`0x63`) | Reset | Alarm / System Reset |
| `112` (`0x70`) | Panic Alarm (PA) | Sent with user's full accessible area bitmask |

---

## Virtual Keypad & LCD Protocol (`CMD 9` & `CMD 10`)

### `CMD 9` — Live Graphic LCD Buffer

Request: Poll clock (`9110–9130`, or `9110–9160` when date is also desired) chained with `LoadUdlPkt(9, 1, 1)`.

The response is a stream of bytes targeting a **4-line (`0..3`) × 128-unit virtual LCD**. Control bytes (`0x01..0x1A`) control line selection, formatting, and embedded widgets:

| Byte | Hex | Control | Total Wire Bytes | Semantics |
|---:|---:|---|---:|---|
| `1` | `0x01` | Double-Height Off | 1 | Disable double-height text |
| `2` | `0x02` | Double-Height On | 1 | Enable double-height text |
| `3` | `0x03` | Underline Off | 1 | Disable underline |
| `4` | `0x04` | Underline On | 1 | Enable underline |
| `5` | `0x05` | Invert Off | 1 | Disable highlight/inverted text |
| `6` | `0x06` | Invert On | 1 | Enable highlight/inverted text (active selection) |
| `7` | `0x07` | Cursor Move | 2 (`[7, arg]`) | Move cursor |
| `8` | `0x08` | Pad Right | 2 (`[8, pos]`) | Advance X cursor to `(display_width / 128.0) * pos` |
| `9` | `0x09` | Clear to EOL | 1 | Flush current text run; reset X to `0` |
| `10` | `0x0A` | Center | 1 | Center-align current text run on line |
| `11` | `0x0B` | Right Justify | 1 | Right-justify current text run |
| `12` | `0x0C` | Time | 1 | Injects live panel clock formatted as `HH:MM.SS` (from `9110–9130`) |
| `13` | `0x0D` | Date | 1 | Date placeholder |
| `14` | `0x0E` | Progress Bar | 4 (`[14, end_x, max_val, cur_val]`) | Progress bar from current X to `end_x` (0–128 grid), ratio `cur_val / max_val` |
| `15` | `0x0F` | Graphics Data | 1 | Graphics data marker |
| `16` | `0x10` | Align | 2 (`[16, arg]`) | If `arg > 0`: store anchor X + `arg`; if `arg == 0`: advance X to anchored column offset |
| `17` | `0x11` | Next Line | 1 | Advance to next line (`0→1→2→3`), clearing that line's buffer |
| `18..21` | `0x12..0x15` | Select Line 1..4 | 1 | Select line `byte - 18` (`0..3`), clearing that line's buffer |
| `22..25` | `0x16..0x19` | Select Font 0..3 | 1 | Select font size `0..3` (`Font 3` is compact/small) |
| `26` | `0x1A` | Text Mode | 2 (`[26, mask]`) | Soft-icon bitmask: `b0` ABC, `b1` NUM, `b3` DelChr, `b4` Copy, `b5` Paste, `b6` Del, `b7` Toggle |

- **Printable bytes (`32..122`, `124`):** Standard ASCII.
- **Custom LCD glyphs (`126..173`, `181`, `182`):** Orisec keypad icon glyphs (`orisecV4.ttf`, mapped to `(char)(byte - 126 + 63)`).
- **Extended language characters (`174..180`, `183..209`):** Accented Latin & Greek characters (see [Panel String Character Encoding](#panel-string-character-encoding)).

### `CMD 10` — Virtual Keypad Keystrokes

Request: `LoadDataPkt(10, 1, 1, key_bytes)` — 1 ASCII byte per queued keystroke. Empty ACK (`data_len = 0`) on success, after which the client immediately re-polls `CMD 9`.

| Key Group | ASCII Bytes |
|---|---|
| Digits | `'0'`–`'9'` (`0x30`–`0x39`) |
| Arming / Functions | `'F'` (`0x46` Full), `'P'` (`0x50` Part), `'A'` (`0x41` Area/Aux), `'C'` (`0x43` Chime), `'R'` (`0x52` Reset) |
| Confirm / Cancel | `'Y'` (`0x59` Yes/Tick), `'N'` (`0x4E` No/Cross) |
| Omit / B key | `'O'` (`0x4F` Omit) / `'B'` (`0x42` B) |
| Navigation Arrows | `'l'` (`0x6C` Left), `'u'` (`0x75` Up), `'d'` (`0x64` Down), `'r'` (`0x72` Right) |

---

## Event Log (`CMD 12`)

### Request

Events are read 1-based (`start = 1` is newest), typically chaining 2 `CMD 12` blocks per packet (`count = 1` each):

- **Unfiltered:** `LoadUdlPkt(12, index, 1)` (`data_len = 0`)
- **Filtered:** `LoadDataPkt(12, index, 1, bytes([filter_mask]))` (`data_len = 1`)

#### 1-Byte Event Log Filter Bitmask

| Bit | Mask | Category |
|---:|---:|---|
| 0 | `0x01` | Priority |
| 1 | `0x02` | Alarm |
| 2 | `0x04` | Tamper |
| 3 | `0x08` | Fault |
| 4 | `0x10` | Arming |
| 5 | `0x20` | Test |
| 6 | `0x40` | Restore |
| 7 | `0x80` | Custom |

### Response

```
Offset          Size     Field
──────────────  ───────  ───────────────────────────────────────────────────
0 .. len-3      len - 2  Event text string (ending with 23-char timestamp/date;
                         '|' separates details, often formatted as '(...)')
len - 2         1        NUL / separator byte
len - 1         1        event_id (uint8, 0..196)
```

- **Legacy panel format:** Older panel firmware terminates the log line with `\n` (`0x0A` = `10`) and omits the trailing event ID byte. If both the first and second entries return `event_id == 10`, clients should treat the log as legacy text-only without typed icons.
- **Event ID Categories (`0..196`):**
  - `0–55`: Zone alarms, tampers, faults, masks, omits, low battery, signal lost, inactivity, keyswitches, flood, CO, doorbell & restores
  - `56–60`: System alarm states (Alarm Active, Bells Active, Re-arm Lockout, Confirmed Alarm/PA)
  - `61–70`: User access, tags, remotes, duress, code tamper, user lockout/deleted
  - `71–90`: Exit/entry phases, Full Armed, Part Armed 1–3, Disarmed, Arm Failed
  - `91–121`: Power up, AC/battery, date/time, engineer on/off, fuses, tampers, keypad/expander/bell lost & found
  - `122–145`: Tests, soak/double-knock/beam-pair, abort, bell faults, ATS/ATP, keypad PA/Fire/Med, output fault
  - `146–172`: Cleaner omit, comms module, zone count, tag PA/Med, resets, expander AC/batt, user added, walk test
  - `173–186`, `191`: Density / UR Fog faults & restores
  - `187–190`: SPT fault/restore, CM2 update, UDL locked fault
  - `192–196`: Vehicle Protector armed/disarmed, keyfob button, remote control active/healthy

---

## Density / UR Fog Generator (`CMD 23`)

### Read Request & Response

Request: `LoadUdlPkt(23, 1, 1)`. Response is an array of little-endian `uint16` words (8 words = 16 bytes when fitted; `len <= 3` words or `word[2] == 0` indicates no fog unit fitted):

| Offset | Word | Field | Bitfields / Semantics |
|---:|---:|---|---|
| `0..1` | `word[0]` | Control / Coms | Low and high bytes mirror control flags; `(word[0] & 0x8080) == 0x8080` = **Coms Lost**. |
| `2..3` | `word[1]` | Unit Status | `b0` (`0x01`): **Armed**; `b1` (`0x02`): **Ready**; `b2` (`0x04`): **Tamper**; `b3` (`0x08`): **Tank Empty**. |
| `4..5` | `word[2]` | **Model ID** | `0` = not fitted; `10`=Density 390, `12`=Density 900, `14`=Density 1500, `15`=Density 2400, `54`=Density 200, `59`=Tempest, `67`=UNIK, `68`=COMPACT. |
| `6..7` | `word[3]` | **Tank Level** | `0–100` (%). |
| `8..9` | `word[4]` | **Heater Temp** | °C (`>= 350` = ready/normal; not applicable on Tempest `59` / UNIK `67`). |
| `10..11` | `word[5]` | **Remaining Shoot Time** | Seconds remaining in tank. |
| `12..13` | `word[6]` | **Configured Shoot Time** | Programmed shoot duration (seconds). |
| `14..15` | `word[7]` | **Power Faults** | `bits 8–9` (`0x0300`): **Battery Fault**; `bit 10` (`0x0400`): **Mains AC Fault**. |

### Write Request (`LoadDataPkt(23, 1, 1, payload)`)

4-byte payload initialized from current status `[word0_lo, word0_hi, word6_lo (shoot_secs), word5_lo (rem_secs)]`. Control bit modifications are applied identically to **both** `payload[0]` and `payload[1]`:

| Action | `payload[0]` & `payload[1]` Op | `payload[2]` (Shoot Secs) |
|---|---|---|
| **Shoot Fog** | `\|= 0x02` | Configured (`word[6]`) |
| **Arm / Disarm Fog** | `^= 0x01` | Configured (`word[6]`) |
| **Service Shoot (4s)** | `\|= 0x02` | `4` |
| **Test Shoot (10s / 15s / 20s)** | `\|= 0x02` | `10` / `15` / `20` |
| **Reset Tank** | `\|= 0x04` | Configured (`word[6]`) |

Response: Empty ACK (`data_len = 0`).

---

## Live Hardware Diagnostics (`CMD 10810`, `10840`, `12510`)

### `CMD 10810` — Radio Device Telemetry & Vehicle Protector Status

Request: `LoadUdlPkt(10810, start, count)` (1-based zone number; batch ≤ 5 zones per request).

Response: Fixed-size byte block per zone (`item_size >= 36` bytes; `>= 43` bytes on newer firmware with version byte):

| Byte Offset | Size | Field & Decoding |
|---:|---:|---|
| `4` | 1B | **Primary Signal Strength (%):** `100` if `b / 2.0 >= 95` else `int(b * 50.0 / 95.0)` |
| `5` | 1B | **Secondary Signal Strength (%):** If `b > 5`, same formula as byte 4 |
| `15` | 1B | **Battery Voltage:** `b / 10.0` V (e.g., `30` → `3.0 V`) |
| `16` | 1B | **Temperature:** `(b - 40) / 2.0` °C (0.5 °C steps, offset by 40; e.g., `80` → `20.0 °C`) |
| `32` | 1B | **Vehicle Protector Ready/Active Flag (zones with `type == 34`):** **bit 4 (`0x10`)** = `1` means VP is ready/armed and can be toggled via `CMD 6` action `5` |
| `35` | 1B | **Assigned Receiver:** `99` = `"AP"` (panel onboard), `0..9` = `"Keypad {b + 1}"`, `>= 10` (and `!= 99`) = `"Expander {b - 9}"` |
| `42` | 1B | **Device Firmware Version** *(if `item_size > 42` and `b > 0`)*: `b / 10.0` |

### `CMD 10840` — Radio Device Model IDs

Request: `LoadUdlPkt(10840, start, count)` (batch ≤ 100). Response: `1 byte` per zone.

| ID(s) | Model | ID(s) | Model | ID(s) | Model |
|---|---|---|---|---|---|
| `10, 11, 12` | `W-KFI-4` | `30, 40` | `W-SD` | `50` | `ES-120` |
| `20` | `W-IR-100` | `31` | `W-MC-C` | `51, 52` | `INT-CS` |
| `21` | `W-IR-200` | `32, 41, 42` | `W-SD-C` | `53` | `Density` |
| `22` | `W-DT-300` | `33, 36` | `W-PA` | `60, 61` | `W-RK-700` |
| `23, 24, 25` | `XD1` / `XD2` / `XD4` | `34` | `W-XPR-EXT` | `70` | `Cavius` |
| `26, 27` | `W-360` | `35` | `W-DB` | `71, 72, 73` | `W-ROX-10` |
| | | `43` | `W-VP` | | |

### `CMD 12510` — Wired System Bus Devices

Request: `LoadUdlPkt(12510, start, count)` across **slots `1..30`** (batch ≤ 5):
- Slots `1..10`: **Keypads 1..10**
- Slots `11..20`: **Expanders 1..10**
- Slots `21..26`: Reserved / unused
- Slots `27..30`: **Network Bells 1..4**

Response: `item_size` bytes parsed as little-endian `uint16` words (≥ 6 words = 12 bytes per slot):

| Offset | Word | Field |
|---:|---:|---|
| `0..1` | `word[0]` | **Status Bitmask:** `0x0001` Fire Active, `0x0002` Medical Active, `0x0004` PA Active, `0x0010` Lost, `0x0020` Tamper Open, `0x0100` Fault, `0x0400` AC Off |
| `2..7` | `word[1..3]` | Reserved |
| `8..9` | `word[4]` | **Device Type (`0` = absent):** low byte (`byte[8]`) = sub-flags (for `model_id == 16`, bit 3 `0x08` distinguishes RK-920 vs RK-720); high byte (`byte[9]`) = `model_id` (`0..18`) |
| `10..11` | `word[5]` | **Firmware Version:** high byte (`byte[11]`) = `major`, low byte (`byte[10]`) = `minor` (`"{major}.{minor}"`) |

**Wired Device Model IDs (`byte[9]`):**
`1` RK-500/550/700, `2` TK-650/1250, `3` ZX-10, `4` External Sounder, `5` PZX-10, `6` W-XP, `7` W-XP-R / W-XPR-EXT, `8` INT PRX, `9` W-CP-40-Keypad, `10` RK-400, `11` LED-400, `12` RK-450, `13` INT-CS, `14` ROX-5/10, `15` Voice Unit, `16` RK-720/850/920/1050, `17` W-XP2.

---

## Camera Configuration (`CMD 7720`)

Request: `LoadUdlPkt(7720, start, count)` (batch ≤ 4; `max_cameras` comes from `CMD 20` Tag `86` byte 1).

Response: Sequential NUL-terminated ASCII strings matching:
`<Type> [<IP>] [ap=<user>:<pass>] [n=<name>]`

| Type | Stream Resolution |
|---|---|
| `Dahua` | `rtsp://<user>:<pass>@<ip>/cam/realmonitor?channel=1&subtype=1` |
| `HiLook` | `rtsp://<user>:<pass>@<ip>/Streaming/Channels/101` |
| `Partizan` | RTSP URL resolved via camera lookup endpoint with `username`, `password`, and lowercase `name` |
| `CM3` | Cloud web portal using `<serial>@orisec.co.uk` and a serial-derived credential |

---

## Panel Clock (`CMD 9110–9160`)

Read-only (`start=1, count=1`, `1 byte` each):

| CMD | Field | CMD | Field |
|---:|---|---:|---|
| `9110` | Hour (`0–23`) | `9140` | Day (`1–31`) |
| `9120` | Minute (`0–59`) | `9150` | Month (`1–12`) |
| `9130` | Second (`0–59`) | `9160` | Year (2-digit offset from 2000) |

---

## Building Engineer UIs, Config Editors & Diagnostic Tools

Because the Orisec protocol exposes every programming table and diagnostic register as uniform read/write opcodes, third-party tools (such as web panels, Home Assistant configuration cards, desktop utilities, or CLI backup tools) can implement full commissioning, configuration editing, and diagnostics without relying on the virtual keypad.

### 1. Session Setup & Capability-Driven UI Layout

1. **Authenticate as Engineer:** Send `CMD 1` with the Engineer PIN, followed by `CMD 2` (panel model/firmware) and `CMD 3` (verify `user_number == 0`).
2. **Maintain Keepalive:** Panels enforce an idle session timeout and will return `CMD 99` error `4` if no traffic arrives. While an engineer is editing a form, send a lightweight `CMD 3` keepalive every 2–5 seconds so changes are not interrupted by a silent disconnect.
3. **Discover Panel Limits Dynamically:** Immediately query all 16 capacity opcodes (`1114` through `10414`) in one or two multi-command packets. Use these returned limits to drive the UI dynamically:
   - Size item selectors (e.g., Zones `1..max_zones`, Areas `1..max_areas`, Users `0..max_users-1`, Keypads `1..max_keypads`, Expanders `1..max_expanders`, Outputs `1..max_sys_outputs`, COM Ports `1..max_comports`, ARCs `1..max_arcs`, Control Timers `1..max_control_timers`, Holidays `1..max_holiday_dates`, Remote Outputs `1..max_rem_outputs`, Chains `1..max_chains`).
   - Hide sections whose capacity returns `0`.
   - Hide optional per-item fields (such as Area Account # `2330` or Remote Buttons 3–4 `8250`/`8260`) if reading them returns `data_len == 0` or `CMD 99` error `5`.
   - Apply model-specific label adjustments based on `CMD 2` (for example, on `WCP40` (`panel_id == 40`), label Hardware Monitoring `3190` bit 4 as **"Onboard PA"** instead of **"Aux Tamper"**).

### 2. Lazy Loading, Batching & Safe Read-Modify-Write

- **Lazy-load per section:** Avoid reading the entire panel NVM on connect—UDP requests must stay under ~200 bytes and full dumps require dozens of round trips. Load only the section currently open in the UI, caching results locally with a manual **Reload from Panel** action.
- **Respect safe batch sizes:**
  - Zones, Areas, Users, Keypads, Expanders, System Outputs, Remote Outputs: **5–10 items** per request (string fields like `1120` up to 10–15).
  - ARCs (`7110–7210`): **1–2 items** per request (multiple long strings per ARC).
  - Logic Chains (`9210–9240`): **≤ 5 chains** per request; Chain Link Pool (`10410`): up to `max_chains * 2` links (6 bytes each; split if `> 25` links).
  - Radio Telemetry (`10810`) & Wired Bus Devices (`12510`): **≤ 5 items** per request.
- **Always read before writing:**
  1. Record the per-item byte width (`data_len / count`) returned on read for every variable-width bitmask opcode and serialize writes using that exact byte width.
  2. Preserve any upper/reserved bits in bitmasks by toggling only known bits on top of the read value rather than constructing bitmasks from scratch.

### 3. Recommended Configuration Editor UX Patterns

- **Local Staging & Explicit Commit:** Store both `original` and `edited` values per field in client state. Visually highlight modified fields, offer **Undo / Revert** (reset `edited = original`) and **Copy / Paste** (clone an item's configuration onto another zone, area, user, keypad, timer, etc.), and only transmit `LoadDataPkt` writes when the user explicitly clicks **Save / Upload**. This prevents partially-written configurations if the network drops mid-edit.
- **Single-Item Writes & Cross-Field Sync:** Write one record (`count = 1`) per save, chaining its changed opcodes into one or more packets under 200 bytes. When the user changes a Zone's primary Type (`1110`), consider offering to auto-sync Part 1/2/3 Zone Types (`1230–1250`) to match (the default commissioning expectation unless overridden for part-set behavior).
- **Timer Pickers with Bit-7 Units:** For bit-7-encoded timers (`3110`, `3260`, `9220`, `10410`), render a numeric input (`0..127`) paired with a unit toggle (`Sec`/`Min` or `Min`/`Hr`) mapped directly to bit `7` (`0x80`).
- **Cascading Trigger / Output Pickers (`6110`, `7420`, `7540`, `10410`):** The packed 32-bit trigger format maps naturally to a 2- or 3-step form control:
  1. **Category selector (`0..20`)** — e.g., System Event, Control Timer, Zone Alarm, Keypad Temp, Radio Signal.
  2. **Target / Sub-index selector** — dynamically populated from the appropriate panel list (`0..96` system flags for category `0`; `1..max_zones` for categories `5..12`; `1..max_users` for `13`; `1..max_control_timers` for `1`; `1..max_rem_outputs` for `2`; `1..max_chains` for `3`; `1..max_keypads` for `14, 16, 20`; `1..max_expanders` for `15, 17`).
  3. **Conditional Threshold input (`high16`)** — shown only for Resistance (`12`, Ohms), Light (`14–15`, %), Temperature (`16–18`, °C), and Radio Signal (`19`, %).
- **Logic Chain Link Pool Management (`10410`):** All chains share a single fixed-size pool of `max_chains * 2` link slots (`chain_id == 0` indicates a free slot). A chain editor UI should:
  - Display the global count of remaining spare slots (`count(chain_id == 0)`).
  - Filter the pool by `chain_id == current_chain` to render that chain's links with Normal/Inverted toggle (`bit 6`), Trigger picker (`bytes 1..4`), and Active Time (`byte 5`).
  - On Add/Delete/Edit, update the in-memory pool (assigning a spare slot on Add, zeroing `chain_id` on Delete) and write the full link table (`start = 1, count = max_chains * 2`) back to `CMD 10410` along with the chain metadata (`9210–9240`).

### 4. Building Live Commissioning & Diagnostic Views

| Tool / View | Opcodes Used | How to Implement |
|---|---|---|
| **Interactive Walk Test** | `1110`, `1120`, `10110` | Load configured zones (`zone_type != 0`) and poll `CMD 10110` every ~2s. Highlight zones red while Active (`bits 0–1 == 1`) and mark them locally as "Tested" (green) once they restore (`bits 0–1 == 0`) after activation. Provide List/Grid toggles, an "Untested Only" filter, and a local Reset button. *(Passive monitoring — no special panel command is required.)* |
| **Wireless / RF Health Dashboard** | `1110`, `1120`, `1130`, `10110`, `10810`, `10840` | Filter to wireless zones (`wiring == 5`). Combine model IDs (`10840`), telemetry (`10810`: primary/secondary signal %, battery voltage, temperature, assigned receiver, device FW), and live fault flags (`10110`: bit 3 Signal Lost, bit 12 Low Battery). |
| **Wired Bus Topology & Health** | `2`, `12510` | Display the panel card from `CMD 2`, then scan slots `1..30` via `CMD 12510` (Keypads 1–10, Expanders 1–10, Bells 1–4). Omit empty slots (`word[4] == 0`) and display model name, firmware version (`word[5]`), and live Lost/Tamper/Fault/AC Off badges (`word[0]`). |
| **Filtered Event Log Viewer** | `12` | Query 2 events per packet (`start = 1, 2, ...`) with optional 1-byte category filter bitmask (`Priority..Custom`), paginate "+10" on scroll/refresh, and group entries by date header. |
| **Config Backup, Diff & Templates** | `2`, `1114..10414`, all read/write opcodes | Serialize all sections alongside `panel_id`, firmware version, and capacities to JSON/YAML for offline backup and diffing. Before restoring a backup, verify `panel_id` and capacities match, check NVM Lock (`3140` bit 14), and guard against accidentally overwriting User 0 (`start = 1` on `8110`/`8120`) which would lock out engineer access. |

### 5. Scope & Limitations to Keep in Mind

The direct UDL programming opcodes cover nearly all alarm configuration, but a few operations are **not** exposed as writable registers and still require either the **Virtual Keypad (`CMD 9`/`10`)** or local panel interaction:
- Setting the panel date/time (`9110–9160` are read-only)
- Wi-Fi SSID/password and GPRS/APN network configuration
- Panel firmware updates and factory/NVM default resets
- Enrolling new wireless devices into the panel (learning serials)

---

## Engineer Programming Protocol Reference

All opcodes below support **both Read (`LoadUdlPkt`) and Write (`LoadDataPkt`)** in an Engineer (`user_number == 0`) session.

### Common Encodings

1. **Bit-7 Timer Unit Encoding** (`3110`, `3260`, `9220`, `10410`):
   - **Fixed mode:** raw `0..255`.
   - **Sec/Min mode:** bits `0..6` = value (`0..127`), bit `7` (`0x80`): `0` = Seconds, `1` = Minutes.
   - **Min/Hr mode:** bits `0..6` = value (`0..127`), bit `7` (`0x80`): `0` = Minutes, `1` = Hours.
2. **Decimal Clock Time Encoding** (`3310`, `3320`, `7320`): `uint16 LE` = `HH * 100 + MM` (e.g., `14:30` = `1430` = `0x0596`).
3. **Packed 32-bit Output / Trigger Encoding** (`6110`, `7420`, `7540`, `10410`):
   - `low16 = val & 0xFFFF` → `category = low16 // 1000` (`0..20`), `sub_index = low16 % 1000`
   - `high16 = val >> 16` → threshold parameter (Ohms for category `12`; °C for `16–18`; % for `14, 15, 19`)
   - **Categories (`0..20`):** `0` System (`sub_index` = system flag `0..96`), `1` Control Timer, `2` Remote Control, `3` Chain Active, `4` Zone Count, `5` Zone Mimic, `6` Zone Alarm, `7` Zone Tamper, `8` Zone Masked, `9` Zone Fault, `10` Zone Omitted, `11` Zone Inactive, `12` Zone Resistance (Ω), `13` User Active, `14` Keypad Light (%), `15` Expander Light (%), `16` Keypad Temp (°C), `17` Expander Temp (°C), `18` Radio Temp (°C), `19` Radio Signal (%), `20` Door Control.

### Capacity / Discovery Opcodes (`start=1, count=1`, 1-byte response)

| CMD | Capacity Field | CMD | Capacity Field |
|---:|---|---:|---|
| `1114` | `max_zones` | `4114` | `max_keypads` |
| `1141` | `max_areas` (`area_size = max_areas // 8 + 1`) | `5114` | `max_expanders` |
| `3114` | `max_sys_timers` | `6114` | `max_sys_outputs` |
| `3254` | `max_chain_ctls` | `6214` | `max_comports` |
| `3264` | `max_radio_timers` | `7114` | `max_arcs` |
| `3314` | `max_control_timers` | `8114` | `max_users` |
| `3414` | `max_holiday_dates` | `10414` | Total chain link slots (`max_chains = val // 2`) |
| `3514` | `max_sys_text_messages` | | |
| `3524` | `max_rem_outputs` | | |

### Zones (`1110–1250`, read batch ≤ 10–15, write 1)

| CMD | Size | Field |
|---:|---|---|
| `1110` | 1B | Zone Type (`0..34`, see table below) |
| `1120` | NUL-str (max 20) | Zone Text |
| `1130` | 1B | Wiring Type (`0` N/C, `1` N/O, `2` Single EOL N/C, `3` Double EOL, `4` Triple EOL, `5` Wireless Device, `6` 1K/1K/(3K), `7` 4K7/6K8/(12K), `8` 2K2/4K7/(6K8), `9` 3K3/3K3, `10` 4K7/4K7, `11` 8K2/8K2/(8K2), `12` 5K6/5K6, `13` 2K2/2K2) |
| `1140` | var LE | Zone Areas bitmask |
| `1150` | 1B | Omit/Bypass flags: `b0` Part 1, `b1` Part 2, `b2` Part 3, `b3` Manual Omit, `b4` Auto Omitted, `b5` Keyswitch Omit, `b6` Ignore Signal Lost, `b7` Omit from Ready |
| `1160` | 2B LE | Zone Attributes: `b0` Double Knock, `b1` Disable Comms, `b2` Reset, `b3` Fast Response, `b4` Auto Rearm, `b5` Remote Detector Test, `b6` Momentary Key, `b7` Record Activity, `b8` Beam Pair, `b9` Beam Pair 2nd, `b10` Monitor when armed, `b11` Send Real-time status, `b12` Internals Only, `b13` Chime Visible, `b14` Beam Pair Clear, `b15` Inactivity Alert |
| `1170` | 1B | Chime (`0` Off, `1–4` Tones 1–4, `5–6` Door Bell 1–2, `7` Voice) |
| `1180` | 1B | On Test (`b0` = On Test) |
| `1230` / `1240` / `1250` | 1B each | Part 1 / Part 2 / Part 3 Zone Type (`0..34`) |

#### Complete Zone Types Table (`0..34`)

| ID | Zone Type | HA Device Class | ID | Zone Type | HA Device Class |
|---:|---|---|---:|---|---|
| `0` | Not Used | — | `18` | Full Arm Key | — |
| `1` | Final Exit 1 | `opening` | `19` | Part 1 Key | — |
| `2` | Final Exit 2 | `opening` | `20` | Part 2 Key | — |
| `3` | Entry Route | `opening` | `21` | Part 3 Key | — |
| `4` | Intruder | `motion` | `22` | Omit Key | — |
| `5` | Perimeter | `door` | `23` | Security Key | — |
| `6` | Fire | `smoke` | `24` | Auxiliary | `problem` |
| `7` | PA Silent | `safety` | `25` | Warning | `problem` |
| `8` | PA Audible | `safety` | `26` | Log / Monitor | — |
| `9` | PA Confirmed | `safety` | `27` | Fault | `problem` |
| `10` | PA Confirmed Silent | `safety` | `28` | Counter | — |
| `11` | Disarmed PA Silent | `safety` | `29` | Flood 24 Hour | `moisture` |
| `12` | Disarmed PA Audible | `safety` | `30` | CO 24 Hour | `gas` |
| `13` | Medical | `problem` | `31` | Disarm Key | — |
| `14` | 24 Hour | `problem` | `32` | Wireless Tamper | `tamper` |
| `15` | 24 Hour (Int) | `problem` | `33` | RTE / Door Bell | `occupancy` |
| `16` | Tamper | `tamper` | `34` | Orisec VP (Vehicle Protector) | — |
| `17` | Exit Terminator | `opening` | | | |

### Areas (`2110–2330`, read batch ≤ 10, write 1)

| CMD | Size | Field |
|---:|---|---|
| `2110` | NUL-str (max 20) | Area Text |
| `2120` / `2130` | 1B each | Full / Part Arm Mode (`0` Final Exit, `1` Timed, `2` Terminator, `3` Deferred, `4` Instant) |
| `2140` | var LE (2B) | Area Attributes 1 (`b0` Chain 2=Inactivity, `b1` Entry Confirm, `b2` Local Exit Tones, `b3` Anti-Mask=Armed, `b4` Exit when ready, `b5` Chime=Chain 1, `b6` Walk Squawk, `b7` Walk Voice, `b8` Alarm&Tamp=Confirm, `b9` BS entry stray logic, `b10` Disarm only with Tag, `b11` No Coms if Eng on site, `b12` No Silent Conf Tone, `b13` Constant Exit Tone) |
| `2150` | var LE | Arming Attributes (`b0` Arm w/ No AC, `b1` Arm w/ ATS Flt, `b2` Arm Tampers Flt, `b3` Auto Part Set, `b4` Auto Arming, `b5` **Remote Arming Enabled**, `b6` Check Users On Site) |
| `2160` | var LE | Engineer Attributes (`b0` Enable Eng Access, `b1` Alarm Eng Reset, `b2` Confirm Eng Reset, `b3` Tamper Eng Reset, `b4` Faults Eng Reset, `b5` AC/ATS Eng Reset) |
| `2170` | var LE (2B) | Bell Attributes (`b0` Bell On Arm Fail, `b1` Strobe On Full Arm, `b2` Bell if ATS faulty, `b3` Full Bell Squawk, `b4` Part Bell Squawk, `b5` Part Disables Bell, `b6` Disarm alarm=no Bell, `b7` Disarm Tamper=no Bell, `b8` Part Disable Coms, `b9` Disarm=no Coms, `b10` Bell on Confirmed, `b11` Strobe On Part Arm, `b12` Disarm Fire=no coms/Bell, `b13` Delay speaker w/ bell) |
| `2180` | var LE | Key Control (`b0` KSW Silent Arm, `b1` KSW Disable if Armed, `b2` KSW Instant Arm, `b3` BS keyfob exit, `b4` BS keyfob entry) |
| `2190` | var LE | Timer Control (`b0..b3` Arm w/ Timer 1..4, `b4..b7` Disarm w/ Timer 1..4) |
| `2210–2290` | 1B each (`0..255`) | Area Timers: `2210` Exit (s), `2220` Entry 1 (s), `2230` Entry 2 (s), `2240` 2nd Entry, `2250` Settle (s), `2260` Bell Delay (m), `2270` Bell Time (m), `2280` Coms Delay (m), `2290` Strobe Timeout (m) |
| `2310` | var LE | Common Areas bitmask |
| `2320` | var LE | Silent Exit (`b0` Full, `b1..b3` Part 1..3, `b4` Partset Entry) |
| `2330` | NUL-str (max 6) | Area Account # (panel-dependent) |

### System Timers, Options, Text, Radio, Schedules & Voice (`3110–3620`, `9410`)

| CMD | Count / Size | Field |
|---:|---|---|
| `3110` | `max_sys_timers` × 1B | 32 System Timers (0-based indices): `0` AC fail (S/M), `1` ATS delay (S/M), `2` Fast time 10ms, `3` Abort delay (S/M), `4` Batt test period (h), `5` Batt test duration (s), `6` Soak test (d), `7` Double knock (S/M), `8` Beam pair (S/M), `9` Service period (wks), `10` Confirm delay (M/H), `11` PA Confirm delay (M/H), `12–13` Pulse 1–2 (S/M), `14` Pulse 3 (M/H), `15–16` Delay 1–2 (S/M), `17` Delay 3 (M/H), `18` Warning delay (M/H), `19–20` Random min/max, `21` Access time (S/M), `22–24` KSW/Auto re-arm & Eng log off (M/H), `25` Chime view (S/M), `26–28` Inactivity / Confirm Inactivity / Notify timeout (M/H), `29` Keypad timeout (S/M), `30` Fog Shoot Time (s), `31` Fog Eng Test Time (s) |
| `3130` | 1 × var LE | Standards (`b0` EN50131, `b1` Grade 3, `b2` BS8243, `b3` PD6662:2017, `b4` BS8243 6.4.4, `b5` Disable Alerts, `b6` Eng Enabled Always) |
| `3140` | 1 × 2B LE | System Config (`b0` Auto BST/GMT, `b1` Test Bat by Time, `b2` Reinstate on Disarm, `b3` Power Up=Clear Zones, `b4` Chime on Restore, `b5` View Active Zones, `b6` Global Keypad Info, `b7` Disable Armed Omit, `b8` Reinstate Forced, `b9` Welcome msg, `b10` Disarmed msg, `b11` Flash Bell Light, `b12` Manual Bell Light, `b13` Flasher Mode, `b14` Lock NVM, `b15` CoTD ENG Mode) |
| `3150` | 1 × var LE | Requirements (`b0` Soak arm ind, `b1` Log max 3 msgs, `b2` EXP Lost=Zone Tamper, `b3` 5&6 digit codes only, `b4` Keypad blanking, `b5` User omit tampers, `b6` Confirm 6.4.4, `b7` Keypad LED) |
| `3160` | 1 × var LE | Panel Speaker Sounds (`b0` Alarm, `b1` Fault, `b2` Chime, `b3` Entry, `b4` Exit, `b5` Advisory, `b6` Tamper) |
| `3170` | 4 × 1B | Speaker Volume Levels (`0..9`): Normal, Chime, Advisory, Alarm |
| `3190` | 1 × 2B LE | Hardware Monitoring (`b0` AC, `b1` Tel Line, `b2` Panel Tamp, `b3` Bell Tamp, `b4` Aux Tamp / WCP40 Onboard PA, `b5` Aux Fuse, `b6` Sys Volts, `b7` Battery, `b8` Net Bell Tamp, `b9` Net Bell Faults, `b10` Single Path, `b11` ATS Path, `b12` Aux/Bell EOL, `b13` Fog Log Only, `b14` UNIK Charge) |
| `3210` | 1 × 1B | System Language (`0` English UK, `1` Spanish, `2` Italian, `3` Dutch, `4` French, `5` Greek, `6` English Ex) |
| `3250` | `max_chain_ctls` × 1B | Chain Controls (`0`=none, `1..max_chains`): `0` Bell backlight, `1` Bell comfort LEDs, `2` Wireless LED, `3` Wireless Sleep, `4` Bell, `5` Strobe, `6` Flasher, `7–8` Ext Prox Red/Green LED, `9–12` Density Fog Armed/Alarm/2nd Alarm/PA |
| `3260` | `max_radio_timers` × 1B | Radio Timers (bit-7 unit encoding): `0` Poll delay (S/M), `1` Radio bell (S/M), `2` Radio strobe (S/M), `3` Radio OK time (S/M), `4` Radio lost delay (M/H) |
| `3270` | 1 × 1B | Radio Options (`b0` Sleep in unset, `b1` Wake in Alarm, `b2` Wake in Entry, `b3` Comfort LEDs, `b4` Fire/Flood Radio, `b5` Fire/Flood Groups, `b6` Disable W-INT-CS LEDs) |
| `3310` / `3320` | `max_control_timers` × 2B LE | Control Timer On / Off Time (`HH * 100 + MM`) |
| `3330` / `3340` | `max_control_timers` × 1B | Control Timer Days On / Off (`b0..b6` = Mon..Sun) |
| `3410` / `3420` / `3430` | `2B / 2B / 1B` | Holiday Dates: Start Day (`1..31`), Start Month (`1..12`), Days Active (`0..255`) |
| `3510` | `max_sys_text` × NUL-str | System Text: `0` Banner, `1` Call ARC, `2` Company, `3` Telephone, `4` Emergency, `5` Info 1, `6` Info 2, `7` Site, `8` Panel, `9` **Company ID** (installer branding identifier) |
| `3520` | `max_rem_outputs` × NUL-str | Remote Output Texts (read-only alias; writes use `9310`) |
| `3540` | 3 × NUL-str | Part-Arm Texts (Part 1, Part 2, Part 3) |
| `3610` / `3620` | 15 × `1B` each | Voice Messages: Trigger Chain (`3610`) & Repeat Attributes (`3620`: `b0` Keep Repeating, `b1..b7` 10s/30s/60s/5m/15m/30m/60m) |
| `9410` | 2 × NUL-str (max 15) | System Device Text (`0` Aux, `1` User Test) |

### Keypads, Expanders, System Outputs & COM Ports (`4110–6210`)

| Group | CMD | Size | Field |
|---|---:|---|---|
| **Keypads** | `4110` / `4120` / `4130` / `4140` | var LE | Areas (`4110`), Options (`4120`, `b0..b13`: 1&3 Fire, 4&6 PA, 7&9 Med, Quick Full/Part/Omit/Chime, Quiet/No Beeps, Silent/Delayed PA, Tamper, Code Tamper, Lockout), Sounds (`4130`, `b0..b6`), Quick Menus (`4140`, `b0..b7`: Control outputs, Reserved, Alarm Clock, Chime areas, Phone Messages, Send SMS, LCD Messages, Countdown Timer) |
| | `4150` / `4160` / `4170` | var LE | Mapped Onboard Inputs 1 / 2 / 3 (`0`=none, `1..max_zones`) |
| | `4180` | NUL-str | Keypad Location |
| **Expanders** | `5110` / `5120` / `5130` / `5140` | `1B / 1B / 1B / NUL-str` | Areas, Options (`b0` Tamper, `b1` Onboard Speaker, `b2` Monitor Battery, `b3` Monitor AC), Sounds (`b0..b6`), Location |
| **System Outputs** | `6110` / `6120` / `6130` | `4B LE / 1B / area_size LE` | Packed Output Type (`6110`), Attributes (`6120`: `b0` Latch, `b1` Invert, `b2` User Test, `b3..b4` Pulse 1–2, `b5..b6` Delay 1–2, `b7` Armed Only), Areas (`6130`) |
| **COM Ports** | `6210` | `1B` / port | Mode (`0` Orisec UDL, `1` Printer, `2` Contact ID, `3` Orisec Radio, `4` CID Serial, `5` WebWayOne SPT, `6` CSL DualCom Pro, `7` Control 4, `8` Finmon, `9` Density Fog/UNIK, `10` BT Redcare, `11` Pinnacle Systems, `12` Loxone) |

### Communications (`7110–7630`)

| Group | CMD | Size | Field |
|---|---:|---|---|
| **ARCs** | `7110` / `7120` / `7150` / `7190` / `7210` | NUL-str | Phone #, Account #, Dial Sequence, IP Address, IP Port |
| | `7130` / `7140` / `7160` / `7170` / `7180` | `1B` each | Protocol (`0` Disabled, `1` Contact ID, `2` SIA II, `3` SIA III, `4` Fast Format, `5` Voice, `6` SMS), Options (`b0` Next ARC on Fail, `b1` PSTN Pre-dial, `b2` SIA + Areas, `b3` SIA + Area text, `b4` SIA + Zone/user text), Reported Events (`b0..b7`: Priority, Alarms, Tampers, Faults, Open & Close, Tests, Restore, Custom), Stop ARC 1–8 (`b0..b7`), Areas bitmask |
| **Test Calls** | `7310` / `7320` / `7330` | `2B LE / 2B LE / 1B` | Periodic interval (hours), Scheduled Time (`HH * 100 + MM`), Days (`b0..b6` Mon..Sun) |
| **Fast Format** | `7410` / `7420` / `7430` / `7440` | `1B / 4B LE / 1B / area_size LE` | Channel Type (`b0` Report, `b1` Restore, `b2` Open/Close), Packed Trigger, Attributes (`b0..b7`), Areas (16 channels) |
| **Speech Dialler** | `7510` / `7520` / `7530` / `7540` | `NUL-str ×3 / 4B LE` | Phone 1, Phone 2, Dial Sequence, Packed Trigger (4 channels) |
| **UDL Options** | `7610` / `7620` / `7630` | `2B LE / NUL-str / 1B` | Options (`b0` 2 Call Defeat, `b1` No UDL if Armed, `b2` No UDL Keypad, `b3` No App Access, `b4` No Local Wi-Fi, `b5` Cloud Clock, `b6` SMS Code Req, `b7` Remote Servicing), UDL Password (max 15), Rings before answer |

### Users (`8110–8260`, wire `start = 1` = User 0 Engineer)

| CMD | Size | Field |
|---:|---|---|
| `8110` / `8130` | NUL-str | PIN Code (max 20) / User Name (max 15) |
| `8120` | 1B | User Type: `0` Not in Use, `1` Engineer, `2` Technician, `3` Master, `4` Manager, `5` Standard, `6` Local Standard, `7` Duress, `8` Arm Only, `9` Disarm Only, `10` Access Control, `11` Access Latching |
| `8140` / `8240` | var LE | User Areas bitmask (`8140`) / Door Control bitmask (`8240`) |
| `8150` | 2B LE | User Options (`b0` Keyfob PA 1+2, `b1` Part arm only, `b2` Auto yes, `b3` Silent full arm, `b4` Silent part arm, `b5` Door access, `b6` Code+Tag, `b7` Simple Keyfob, `b8` Keyfob PA Confirmed, `b9` Disarm All Areas, `b10` Keyfob PA Silent) |
| `8160` / `8170` | NUL-str | NFC Tag Serial (max 19) / Remote Keyfob Serial (max 13) |
| `8190` / `8210` | 1B each | Locked By Chain (`0..max_chains`) / Language (`0..6`, same as `3210`) |
| `8220` / `8230` / `8250` / `8260` | 1B each | Remote Button 1–4 Action (`0` Disabled, `1` Full Arm, `2–4` Part 1–3, `5` Disarm, `6–10` Rem Ctl 1–5, `11` Arm Area, `12` Disarm Area; `8250`/`8260` panel-dependent) |

### Logic Chains & Remote Outputs (`9210–9320`, `10410`)

| Group | CMD | Size | Field |
|---|---:|---|---|
| **Chains** | `9210` / `9220` / `9230` / `9240` | `NUL-str / 1B / 1B / 1B` | Chain Text (max 24), Active Time (bit-7 Sec/Min), Areas bitmask, Options (`b0` Invert, `b1` Timer Reload, `b2` Arm Areas, `b3` Disarm Areas, `b4` Delay 1, `b5` Delay 2) |
| **Chain Links** | `10410` | **6 bytes / link** (`count = max_chains * 2`) | `+0`: bits `0..5` (`& 0x3F`) = Parent Chain ID (`0` = spare), bit `6` (`0x40`) = Inverted; `+1..+4` (`uint32 LE`): Packed Trigger (`6110` format); `+5` (`1B`): Link Active Time (bit-7 Sec/Min) |
| **Remote Outputs** | `9310` / `9320` | `NUL-str / 1B` | Remote Output Text (max 20) / Timer (`0..255`, `0` = unset) |

---

## Connection State Machine

A typical end-user session follows these stages:

### Stage 1: Login
```
Send: [CMD 1 (password)] + [CMD 2 (panel info)] + [CMD 3 (state)]
      + [CMD 3514 (max sys text)] + [CMD 20 (config)] + [CMD 23 (fog)]
Recv: Access granted + panel type/version + user info + system config
```

> **Compatibility note (CP20 / older firmware):** Some panels do not support `CMD 20` (or `CMD 23`) and return a `CMD 1` ACK alongside a `CMD 99` block with `error = 5` (*Command not supported*, with `data[2:4]` indicating the unsupported command ID). Clients must treat `CMD 99 (error 5)` as non-fatal — or send `CMD 1` on its own first before requesting `CMD 2` / `CMD 3` / `CMD 20` in a follow-up packet.

### Stage 2: Configuration
```
Send: [CMD 1114 (max zones)] + [CMD 1141 (max areas)] + [CMD 3524 (max outputs)]
      + [CMD 8120 (user type)] + [CMD 7610 (UDL option)]
Recv: Panel capabilities and limits
```

*(Engineer sessions instead query all 16 capacity opcodes `1114..10414` in Stage 2 after confirming `user_number == 0`.)*

### Stage 3: Initial Data Load
```
Send: [CMD 1110 (zone types)] + [CMD 1140 (zone areas)] + [CMD 2110 (area names)]
Send: [CMD 1120 (zone names)] — batches of 15
Send: [CMD 3520 (output names)] + [CMD 10340 (output states)]
Send: [CMD 3540 (part arm texts)] + [CMD 2150 (area arm attrs)]
      + [CMD 10320 (sys output state)] + [CMD 3 (panel state)]
      + [CMD 10110 (zone status)]
```

### Stage 4: Polling (every 2 seconds)
```
Send: [CMD 10320 (sys output state)] + [CMD 3 (panel state)]
      + [CMD 10110 (zone status)] + [CMD 10120 (zone timers)]
Recv: Updated status data
```

The zone names query (`CMD 1120`) is limited to 15 zones per request due to UDP packet size constraints. For panels with more zones, multiple batches are sent.

---

## Cloud Relay Protocol

When communicating through the cloud relay on UDP port `15000`, **every** outbound packet (both login and all subsequent queries/commands) undergoes **two transformations in order**: **first** server wrapping (`LoadServerData`), **then** XOR encryption (`UpdateTxData`).

### Relay Discovery & Session Flow

- A panel maintains its outbound connection to **one** of the relay hosts at any given time (`UKDC1.fireandsecurityapps.co.uk`, `UKDC2.fireandsecurityapps.co.uk`, `orisec.hopto.org`, `orisec2.hopto.org`).
- Sending to a relay host that does not currently hold the panel's connection returns `CMD 65500` with status `90` (*Invalid IP / endpoint not found*). Clients must round-robin through the relay host list on error `90` or timeout, and then keep sending all subsequent packets for the session to whichever host answers.
- Use a single persistent UDP socket for the session (clients commonly bind local UDP port `15000`) so relay replies return to the same source port.
- Every subsequent query/command packet in the session must still be wrapped with `LoadServerData` and encrypted with `UpdateTxData`.

### 1. Server Wrapping (`LoadServerData`) — First

The raw panel UDL packet (`panel_pkt`, trimmed to the `uint16 LE` length at bytes `0..1`) is wrapped with relay addressing:

```
[total_length (2 LE)]
[0x0F, auth_key_len, auth_key_bytes...]               (omitted if auth_key is empty)
[0x0D, serial_len, serial_bytes...]                   (16-char ASCII panel serial number)
[0x0B, payload_len_lo, payload_len_hi, panel_pkt...]  (raw UDL panel packet)
[0xAA]                                                (end marker)
```

Server command bytes:
- `0x0B` (11) = Server-to-panel data
- `0x0D` (13) = Set endpoint (serial number)
- `0x0F` (15) = Authorisation key

**Authorisation key:** This is an **optional** user/installer-configured security code set on the panel/CM2. If no authorisation code is configured on the panel, `auth_key` is empty (`""`) and the `0x0F` block is omitted.

### 2. XOR Encryption (`UpdateTxData`) — Second

The **entire output of `LoadServerData`** (`wrapped`) is encrypted using an XOR stream cipher, adding **20 bytes** of header (`len(wrapped) + 20`):

```
Offset  Size  Field
──────  ────  ─────────────────────────────────────────────────────────────────
0       1     seed (random byte 0..254, plaintext)
1       1     marker = 0x09 (plaintext)
2       16    panel serial number (ASCII, zero-padded if < 16 chars), XOR'd with stream
18      2     CRC16 (LE uint16) of plaintext `wrapped`, ALSO XOR'd with stream
20      N     `wrapped` payload, XOR'd with stream AND then XOR'd with auth_key
```

**Exact stream & key rules:**
1. Pick a random `seed` in `0..254` and write `[seed, 0x09]` to `out[0..1]`.
2. Compute `crc = calc_crc16(wrapped, len(wrapped))` over the **plaintext** `LoadServerData` packet and place it little-endian at `out[18..19]`.
3. Initialise `counter = seed`.
4. Loop `i` from `0` to `17` (18 bytes covering `out[2..19]` — the 16-byte serial number followed by the 2-byte CRC16):
   - If `i < len(serial_num)`: `out[2 + i] = ord(serial_num[i]) ^ add_in_crc(counter)`
   - Else (including `i = 16, 17` where the 2 CRC bytes sit): `out[2 + i] ^= add_in_crc(counter)`
   - Increment `counter = (counter + 1) & 0xFF` (wraps `255 → 0`).
5. **Without resetting `counter`**, loop `j` from `0` to `len(wrapped) - 1`:
   - `out[20 + j] = wrapped[j] ^ add_in_crc(counter)`
   - Increment `counter = (counter + 1) & 0xFF`.
6. If `auth_key` is non-empty, XOR **in-place on top of the Step 5 output** (payload bytes `out[20..]` only — not the 20-byte header):
   - `out[20 + k] ^= ord(auth_key[k % len(auth_key)])`

**Reference Python implementation:**
```python
import random
import struct

def add_in_crc(counter: int) -> int:
    if counter == 0:
        return 0xA5  # 165
    return ((CRC16_TABLE[counter] >> 8) + CRC16_TABLE[counter]) & 0xFF

def load_server_data(panel_pkt: bytes, serial_num: str, auth_key: str = "") -> bytes:
    pkt_len = struct.unpack_from("<H", panel_pkt, 0)[0]
    body = bytearray()
    if auth_key:
        ak = auth_key.encode("ascii")
        body += bytes([0x0F, len(ak)]) + ak
    sn = serial_num.encode("ascii")
    body += bytes([0x0D, len(sn)]) + sn
    body += bytes([0x0B]) + struct.pack("<H", pkt_len) + panel_pkt[:pkt_len]
    body += bytes([0xAA])
    total_len = 2 + len(body)
    return struct.pack("<H", total_len) + bytes(body)

def update_tx_data(wrapped: bytes, serial_num: str, auth_key: str = "") -> bytes:
    seed = random.randint(0, 254)
    out = bytearray(len(wrapped) + 20)
    out[0] = seed
    out[1] = 0x09

    crc = calc_crc16(wrapped, len(wrapped))
    out[18] = crc & 0xFF
    out[19] = (crc >> 8) & 0xFF

    sn = serial_num.encode("ascii")
    counter = seed
    for i in range(18):
        if i < len(sn):
            out[2 + i] = sn[i] ^ add_in_crc(counter)
        else:
            out[2 + i] ^= add_in_crc(counter)
        counter = (counter + 1) & 0xFF

    for j, b in enumerate(wrapped):
        out[20 + j] = b ^ add_in_crc(counter)
        counter = (counter + 1) & 0xFF

    if auth_key:
        ak = auth_key.encode("ascii")
        for k in range(len(wrapped)):
            out[20 + k] ^= ak[k % len(ak)]

    return bytes(out)
```

> **Fallback note:** If the relay responds with error `92` (*Authorisation key failed*), clients may retry `update_tx_data` with `auth_key=""` while still including `0x0F` in `load_server_data`.

### Server Response Handling

Responses from the cloud relay are returned as **unencrypted** standard UDL response packets (no `UpdateTxData` decryption or server unwrapping is required).

Relay-specific status/error messages arrive as a `CMD 65500` block containing `[code (1B), len (1B), data (len B)]` entries:
- `90` = Invalid IP / endpoint not found (panel offline on relay)
- `91` = Authorisation failed
- `92` = Authorisation key failed
- `34` = Logo details response — ASCII comma-separated fields: `[reserved, phone, website, lcdMessage, themeColour, highlight, locked, appText]`

---

## Cloud HTTP Helper APIs (Reference)

Alongside UDP port `15000`, the Orisec cloud service exposes JSON-over-HTTPS helper endpoints on `https://appserverorisec.azurewebsites.net` (requiring an application `apiKey`):

| Endpoint | Purpose |
|---|---|
| `POST /api/app/getservers` | Returns active UDP relay hostnames (`Servers Online[].dnsName`). |
| `POST /api/app/paneldetails` | Given `panelid` (serial), returns `uid`, preferred relay `dnsName`, and `authKey`. |
| `POST /api/app/getpanelnotifications` | Returns recent cloud notifications for `panelId` plus `server` (last active relay DNS hint). |
| `POST /api/app/setappdata` / `getappdata` | Uploads or retrieves site config using a 9-character Cloud Code (`siteId`). |
| `POST /api/app/getlogoinfo` | Returns installer metadata for `companyId` (read from `CMD 3510` index 9); logo PNG is hosted at `https://orisec.co.uk/cm2/<companyId>_logo.png`. |

Push notifications use Firebase Cloud Messaging topics named `<serialNumber>_<1..10>` (for the 10 event categories: Priority, Alarms, Tampers, Faults, Arming, Test, Restore, Custom, Zones, Chains), with `<serialNumber>_5C` used for the alternate arming sound.

---

## Practical Notes

- **UDP packet size:** Keep request packets under ~200 bytes. The panel allocates a 200-byte buffer for requests.
- **Response timing:** The panel typically responds within 10–50ms on LAN, though some CP20 / CM2 Wi-Fi combinations can take up to 4.3 seconds on login. Allow a 5-second timeout for reliability.
- **Settle time:** After receiving the first response datagram, wait ~200ms for any additional packets before processing.
- **Polling interval:** Clients typically poll every ~2 seconds in normal operation, which is sufficient for near-real-time status updates and keeping engineer sessions alive.
- **Batch sizing:** Request at most 15 zone names per query to avoid oversized response packets, and ≤ 5 items per query for `CMD 10810` radio telemetry and `CMD 12510` wired bus devices.
- **Multi-command packets:** Combining multiple queries into a single packet reduces round trips. The panel responds with all requested data in a single response (or occasionally split across 2 datagrams).
- **Area bitmask:** All area-related commands use a bitmask where bit N corresponds to area N+1. A panel with 2 areas uses bits 0 and 1 (mask `0x03`).
- **No session tokens:** The protocol is stateless after login. Each polling packet stands alone — there is no session ID or sequence number.
- **Re-login:** If the panel stops responding (e.g., after a power cycle or `CMD 99` error `4` timeout), simply re-send the login packet. There is no explicit "logout" command.
