# Orisec ControlPlus2 Protocol Reference

This document describes the binary UDP protocol used by the Orisec ControlPlus2 family of alarm panels (CP10, CP20, CP40, CP200, EP100, and Z-variants).

## Transport

The protocol operates over UDP with two transport modes:

### Local LAN (Direct)

- **Port:** `20202` (default; note that some CP20 panels on newer firmware have been observed communicating on UDP `10101` or refusing `20202`)
- **Encryption:** None — raw binary packets
- **Addressing:** Direct to panel IP on the local network
- **Latency:** Typically < 10ms on newer panels, though some CP20 / CM2 Wi-Fi combinations can take 1.3–4.3 seconds to respond to authentication
- **Push notifications:** Not available; clients must poll

This is the preferred mode for home automation integrations. The panel listens for UDP datagrams on its local port and responds to the same source address.

> **Session exclusivity note:** Many CM2 modules appear to permit only a single active session at a time. Continuous local polling can cause the official ControlPlus2 mobile app to report the panel as offline until local polling stops.

### Cloud Relay

- **Port:** `15000`
- **Servers:** Round-robin across multiple relay hosts:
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

### Request Packet (LoadUdlPkt)

All request packets follow a fixed structure:

```
Offset  Size  Field
──────  ────  ─────────────────────
0       2     Total packet length (LE uint16)
2       2     Command ID (LE uint16)
4       2     Start index (LE uint16)
6       2     Count (LE uint16)
8       2     Data length (LE uint16, 0 for queries)
10      N     Data payload (if data_length > 0)
N+10    2     CRC16 checksum (LE uint16)
```

All multi-byte fields are **little-endian**.

**Minimum packet:** 12 bytes (no data payload — the `data_length` field at offset 8 is 0, and the CRC occupies bytes 10–11).

### Multi-Command Packets (AddUdlPkt)

Multiple commands can be chained into a single packet. The `AddUdlPkt` function appends another command header (8 bytes) before the CRC:

```
[total_len] [cmd1 header] [cmd1 data?] [cmd2 header] [cmd2 data?] ... [CRC16]
```

The total length field at offset 0 is updated to reflect the full packet size. The CRC at the end covers all bytes from offset 0 to `total_len - 2`.

### Data Packets (LoadDataPkt)

When sending data (e.g., keypress commands, output toggles):

```
Offset  Size  Field
──────  ────  ─────────────────────
0       2     Total length = data_len + 12
2       2     Command ID
4       2     Start index
6       2     Count
8       2     Data length
10      N     Data bytes
10+N    2     CRC16
```

### Response Packet

Responses follow a similar structure with one important difference: the `item_size` field represents the **total number of items** in the response, not the per-item byte size.

```
Offset  Size  Field
──────  ────  ─────────────────────
0       2     Total response length (LE uint16)
2+      8     Command block header (repeating):
              [2] Command ID
              [2] Start index
              [2] Item count (total items in response)
              [2] Data length (bytes)
              [N] Payload data
...           More command blocks
N       2     CRC16 checksum
```

**Parsing a response:**
1. Read total length from bytes 0–1
2. Set `end = total_length - 2` (exclude CRC)
3. Start at offset 2
4. Read command header (8 bytes): cmd, start, item_size, data_len
5. Read `data_len` bytes of payload
6. Advance position by `8 + data_len`
7. Repeat until position >= end

### Acknowledgement Responses

When a command is acknowledged without data (e.g., login success, keypress accepted), the response block has `data_len = 0`:

```
CMD 1, start=1, item_size=0, data_len=0  → Login successful
CMD 11, start=1, item_size=0, data_len=0 → Keypress accepted
CMD 6, start=1, item_size=0, data_len=0  → Output control accepted
```

---

## CRC16

The protocol uses a standard **CRC-16/CCITT (XMODEM)** lookup table (polynomial `0x1021`, MSB-first table generation) with initial value `0xFFFF`.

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

The CRC is computed over all bytes from offset 0 to `total_length - 2`, and stored in the final 2 bytes of the packet (little-endian).

The precomputed 256-entry `CRC16_TABLE` is also provided directly in [`custom_components/orisec/const.py`](../custom_components/orisec/const.py).

---

## Command Reference

### Authentication & Info

| CMD | Name | Direction | Description |
|-----|------|-----------|-------------|
| 1   | Password | Req/Resp | Login. Data = ASCII password bytes. Empty response (`data_len=0`) = success. |
| 2   | Panel Info | Req/Resp | Returns panel type, version, variant. |
| 3   | Panel State | Req/Resp | Returns log pointer, user number, user area bitmask. |
| 20  | System Config | Req/Resp | Returns sub-commands with panel capabilities (not supported on some older firmware). |
| 99  | Error | Resp only | Error response. `data[0]` = error code. |
| 65500 | Cloud Server Status | Resp only | Cloud relay status/error sub-blocks (see [Server Response Handling](#server-response-handling)). |

**`CMD 99` error codes:**
- `3` = **Password failed** (fatal — login rejected)
- `5` = **Command not supported** (**non-fatal** — bytes `data[2:4]` give the LE uint16 command ID that is unsupported; e.g., if command `20` (`CMD_SYS_CONFIG`) returns error `5` on older firmware such as CP20 v04.01, fall back to `part_arm_mask = 7` and continue the session rather than aborting login)

### System Config Sub-Commands (CMD 20)

The CMD 20 response contains nested TLV blocks (`[tag (1B), len (1B), value (len B)]`):

| Sub-CMD | Description |
|---------|-------------|
| 65 | Max areas (1 byte) + area count + quick arm-state bytes |
| 80 | Part arm text count + null-terminated part-arm strings |
| 83 | Panel serial number (ASCII) |
| 85 | Panel UID (raw bytes) |
| 86 | `[max_remote_outputs, max_cameras, part_arm_mask, instant_arming_disabled (2B LE, optional)]` |
| 90 | Max zones (1 byte) + zone count + 4-byte per-zone records (`[idx, type, flags, area_mask]`) |

### Status Queries

| CMD | Name | Description |
|-----|------|-------------|
| 1110 | Zone Types | 1 byte per zone. See Zone Type table. |
| 1114 | Max Zones | Returns max zone count |
| 1120 | Zone Texts | Null-terminated ASCII strings, max 15 per query. |
| 1130 | Zone Wiring | Wiring type per zone |
| 1140 | Zone Areas | 1 byte per zone, bitmask of assigned areas |
| 1141 | Max Areas | Returns max area count |
| 1150 | Zone Bypass | Bypass state per zone |
| 2110 | Area Texts | Null-terminated ASCII area names |
| 2120 | Area Arm Mode | Arm mode per area |
| 2150 | Area Arm Attributes | Arm attributes per area |
| 3510 | System Text | Panel system text messages |
| 3514 | Max System Text | Max system text message count |
| 3520 | Remote Output Texts | Null-terminated ASCII output names |
| 3524 | Max Remote Outputs | Returns max remote output count |
| 3540 | Part Arm Texts | Null-terminated ASCII part arm mode names (up to 3) |
| 7610 | UDL Option | UDL configuration option |
| 8120 | User Type | User type for given user number |

### Live Status Queries

| CMD | Name | Item Size | Description |
|-----|------|-----------|-------------|
| 10110 | Zone Status | 2 bytes/zone | Bit 0 = active/open, Bit 1 = tamper |
| 10120 | Zone Timers | 2 bytes/zone | Seconds since last activity (batch ≤ 100 when > 60 zones) |
| 10160 | Zone Status 2 | Variable | Extended zone status |
| 10320 | System Output State | 1 byte/index | 65–97 byte array, each byte is area bitmask |
| 10340 | Remote Output State | 1 byte/output | 0 = off, non-zero = on |
| 10610 | Zone Notifications | 1 byte/zone | Zone notification enable state |
| 11140 | Activity Trace | 5 bytes/entry | Up to 250 recent activity entries (read in batches of 50). Byte 0 = zone/item ID; bytes 1–4 = packed timestamp (`sec = b1 & 0x3F`, `min = ((b1 >> 6) & 3) | ((b2 & 0xF) << 2)`, `month = (b2 >> 4) & 0xF`, `hour = b3 & 0x1F`, `day = ((b3 >> 5) & 7) | ((b4 & 3) << 3)`, `year = 2000 + (b4 >> 2)`). |

### Control Commands

| CMD | Name | Data Format | Description |
|-----|------|-------------|-------------|
| 6   | Control Output | `[id_lo, id_hi, new_state, action]` | Toggle remote output (`action=2`), zone omit (`action=3`), etc. |
| 9   | LCD | - | Request LCD display data |
| 10  | Keypad Char | ASCII bytes | Send characters to keypad |
| 11  | Keypress | `[key_code, area_lo, area_mid, area_hi]` | Send arm/disarm command |
| 12  | Event Log | - | Request event log entries |
| 23  | Fog Control | `[status_lo, status_hi, timer, mode]` | Fog device control / status |

---

## System Output State Array

The system output state (CMD 10320) is a 65+ byte array where each byte is a **bitmask of areas**. Bit 0 = Area 1, Bit 1 = Area 2, etc.

### Key Indices

| Index | Name | Description |
|-------|------|-------------|
| 0 | Not Used | - |
| 1 | AC Fault | Mains power fault |
| 2 | ATS Fault | ATS communication fault |
| 3 | System Open | System is open/unsealed |
| 4 | Just Disarmed | Recently disarmed |
| 5 | **Armed** | Area is armed (full or part) |
| 6 | **Part Armed** | Area is stay/part armed |
| 7 | Armed Alarm | Armed with alarm active |
| 8 | Bell | Bell/siren active |
| 9 | Strobe | Strobe light active |
| 10 | **Alarm** | System alarm active |
| 11 | Confirmed Alarm | Confirmed intruder alarm |
| 12 | Confirmed PA | Confirmed panic alarm |
| 13 | Alarm Abort | Alarm abort in progress |
| 14 | Fire | Fire alarm |
| 15 | PA | Panic alarm |
| 16 | Duress | Duress alarm |
| 17 | 24 Hour | 24-hour alarm |
| 18 | Medical | Medical alarm |
| 19 | Tamper | Tamper detected |
| 20 | **Ready** | System ready to arm |
| 21 | Trouble | System trouble condition |
| 22 | Alert | System alert |
| 23 | Bypass | Zones bypassed |
| 31 | Battery Fault | Battery fault detected |
| 32 | Box Tamper Fault | Panel lid/box tamper |
| 33 | Aux Tamper Fault | Auxiliary tamper fault |
| 34 | Bell Tamper Open | External sounder tamper |
| 35 | Engineer On-Site | Panel currently in engineer mode |
| 39 | System Low Volts | System supply voltage low |
| 40 | **In Exit** | Exit timer running (arming) |
| 41 | **In Entry** | Entry timer running |
| 42 | In 2nd Entry | Second entry timer |
| 43 | **In Alarm** | Currently in alarm state |
| 48 | Call Engineer | Engineer visit required |
| 49 | Device Fault | Peripheral/network device fault |
| 50 | Service Required | Service timer expired |
| 57 | **Panel AC On** | AC mains power present |
| 59 | Arming Failed | Last arm attempt failed |
| 61 | **Part Arm 1** | Part arm mode 1 (Stay 1) active |
| 62 | **Part Arm 2** | Part arm mode 2 (Stay 2) active |
| 63 | **Part Arm 3** | Part arm mode 3 (Stay 3) active |
| 66 | Coms Fault | Communications module fault |
| 71 | Code Tamper | Too many invalid code attempts |
| 73–75 | Fuse Faults | 73 = Aux Fuse, 74 = Bell Fuse, 75 = Net Fuse |
| 79–82 | Peripheral Faults | 79 = Bell Fault, 80 = Expander Fault, 81 = Expander Tamper, 82 = Keypad Tamper |
| 83 | Chime Enabled | Chime active |
| 85–86 | Environmental | 85 = Flood, 86 = Carbon Monoxide |
| 91 | General Fault | General panel fault |
| 94 | Full Armed | Area is full-armed |
| 96 | Alarm Sounding | Alarm currently sounding |

### Alarm State Derivation

To determine the alarm state for a given area (area index 0-based):

```python
bit = 1 << area_index

if sos[10] & bit:          # SysAlarm
    state = "triggered"
elif sos[5] & bit:         # SysArmed
    if sos[6] & bit:       # SysStayArmed (Part Armed)
        state = "armed_home"
        # Check which part mode:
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

## Keypress Codes

| Code | Action |
|------|--------|
| 0 | Full Arm |
| 1 | Part Arm 1 |
| 2 | Part Arm 2 |
| 3 | Part Arm 3 |
| 4 | Disarm |
| 99 | Reset |
| 112 | Panic Alarm |

**Keypress packet data format:** `[key_code, area_mask_byte0, area_mask_byte1, area_mask_byte2]`

The area mask is a 24-bit bitmask: bit 0 = area 1, bit 1 = area 2, etc.

---

## Output Control

Remote outputs are controlled via CMD 6 with a 4-byte data payload:

```
Byte 0-1: Output ID (LE uint16) = 2000 + output_index (0-based)
Byte 2:   New state (current_state XOR 1 to toggle)
Byte 3:   Action type (2 = toggle output)
```

---

## Zone Types

| ID | Type | HA Device Class |
|----|------|-----------------|
| 0 | Not Used | - |
| 1 | Final Exit 1 | opening |
| 2 | Final Exit 2 | opening |
| 3 | Entry Route | opening |
| 4 | Intruder | motion |
| 5 | Perimeter | door |
| 6 | Fire | smoke |
| 7 | PA Silent | safety |
| 8 | PA Audible | safety |
| 9 | PA Confirmed | safety |
| 10 | PA Confirmed Silent | safety |
| 11 | Disarmed PA Silent | safety |
| 12 | Disarmed PA Audible | safety |
| 13 | Medical | problem |
| 14 | 24 Hour | problem |
| 15 | 24 Hour (Int) | problem |
| 16 | Tamper | tamper |
| 17 | Exit Terminator | opening |
| 29 | Flood 24 Hour | moisture |
| 30 | CO 24 Hour | gas |
| 33 | RTE / Door Bell | occupancy |

---

## Panel Types

| Panel ID | Model | Z-Variant |
|----------|-------|-----------|
| 40 | WCP40 | N/A |
| 110 | CP10 | ZP10 |
| 120 | CP20 | ZP20 |
| 140 | CP40 | ZP40 |
| 160 | EP100 | ZP100 |
| 200 | CP200 | N/A |

Z-variants are identified when `panel_var == 1` in the CMD 2 response (byte offset 4).

---

## Connection State Machine

A typical session follows these stages:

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

The zone names query (CMD 1120) is limited to 15 zones per request due to UDP packet size constraints. For panels with more zones, multiple batches are sent.

---

## Cloud Relay Protocol

When communicating through the cloud relay on UDP port `15000`, **every** outbound packet (both login and all subsequent queries/commands) undergoes **two transformations in order**: **first** server wrapping (`LoadServerData`), **then** XOR encryption (`UpdateTxData`).

### Relay Discovery & Session Flow

- A panel maintains its outbound connection to **one** of the 4 relay hosts at any given time (`UKDC1.fireandsecurityapps.co.uk`, `UKDC2.fireandsecurityapps.co.uk`, `orisec.hopto.org`, `orisec2.hopto.org`).
- Sending to a relay host that does not currently hold the panel's connection returns `CMD 65500` with status `90` (*Invalid IP / endpoint not found*). Clients must round-robin through the relay host list on error `90` or timeout, and then keep sending all subsequent packets for the session to whichever host answers.
- Use a single persistent UDP socket for the session (clients commonly bind local UDP port `15000`) so relay replies return to the same source port.
- Every subsequent query/command packet in the session must still be wrapped with `LoadServerData` and encrypted with `UpdateTxData`.

### 1. Server Wrapping (LoadServerData) — First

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

**Authorisation key:** This is an **optional** user/installer-configured security code set on the panel/CM2 (and entered into the "Authorisation" field in ControlPlus2 site settings). If no authorisation code is configured on the panel, `auth_key` is empty (`""`) and the `0x0F` block is omitted.

### 2. XOR Encryption (UpdateTxData) — Second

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
- `34` = Logo details response

---

## Practical Notes

- **UDP packet size:** Keep request packets under ~200 bytes. The panel allocates a 200-byte buffer for requests.
- **Response timing:** The panel typically responds within 10–50ms on LAN, though some CP20 / CM2 Wi-Fi combinations can take up to 4.3 seconds on login. Allow a 5-second timeout for reliability.
- **Settle time:** After receiving the first response datagram, wait ~200ms for any additional packets before processing.
- **Polling interval:** The mobile app polls every ~2 seconds in normal operation. This is sufficient for near-real-time status updates.
- **Zone name batching:** Request at most 15 zone names per query to avoid oversized response packets.
- **Multi-command packets:** Combining multiple queries into a single packet reduces round trips. The panel responds with all requested data in a single response (or occasionally split across 2 datagrams).
- **Area bitmask:** All area-related commands use a bitmask where bit N corresponds to area N+1. A panel with 2 areas uses bits 0 and 1 (mask `0x03`).
- **No session tokens:** The protocol is stateless after login. Each polling packet stands alone — there is no session ID or sequence number.
- **Re-login:** If the panel stops responding (e.g., after a power cycle), simply re-send the login packet. There is no explicit "logout" command.
