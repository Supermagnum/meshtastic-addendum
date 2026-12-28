# Suggested MeshCore datagram format: road, traffic and weather information

**Status:** suggestion for discussion. Not implemented, and not an official MeshCore format.

## Purpose

Relay public road, traffic and weather information over MeshCore, for use where there is no mobile coverage. Sources can be DATEX II feeds or similar open data from road and weather authorities.

Many countries used to send this information over FM (RDS-TMC) or DAB. Where those services have closed, drivers often depend on a phone app and mobile data.

A **bridge** with internet access reads the source, picks out what matters locally, and sends it as compact packets. The existing network of MeshCore repeaters carries them further. One or two bridges per area are enough.

## Principles

- **Open.** Anyone may read and implement the format. It is sent on a public hashtag channel, where the key comes from the name.
- **GPS positions only.** No location tables are needed, so it works in any country.
- **Codes, not text.** Each app shows events in the user's own language.
- **Signed when needed.** A signature shows who sent the information and that it is unchanged. It does not hide anything.
- **No change to MeshCore firmware.** The data is an ordinary channel datagram. Repeaters forward it without knowing the channel or the format.
- **Low traffic.** Repeaters are run by volunteers and shared by everyone in the region.

## Where it fits in a MeshCore packet

The format below is the data part of a channel datagram (`PAYLOAD_TYPE_GRP_DATA`).

| | Value |
|---|---|
| `data_type`, testing | One value in the range `0xFF00`–`0xFFFF`, for example `0xFF60` |
| `data_type`, permanent | One registered by pull request to `docs/number_allocations.md`. MeshCore requires a working project first |
| Maximum data | 165 bytes |
| Channel | Hashtag channel, for example `#roadweather` |
| Channel key | First 16 bytes of the SHA-256 of the channel name, including `#` |
| Region (scope) | The smallest region that covers the area, for example a county |

For `#roadweather` the key is `c66c7f0fce856234ff1d176902d7ab9a`.

A bridge sends with the companion command `CMD_SEND_CHANNEL_DATA` (62), with `path_len` set to `0xFF` (flood). Receivers get the data as `RESP_CODE_CHANNEL_DATA_RECV` (27).

All multi-byte numbers are little-endian. A packet holds one kind of record.

```text
+----------------+---------------------+----------------------+
| Header, 8 bytes| Records             | Signature, 64 bytes  |
|                | 11, 17 or 21 bytes  | (optional)           |
|                | each                |                      |
+----------------+---------------------+----------------------+
```

| Kind | Record | Size | Max per packet, unsigned | Max per packet, signed |
|---|---|---|---|---|
| 1 | Road event at a point | 11 bytes | 14 | 8 |
| 2 | Road event along a stretch | 17 bytes | 9 | 5 |
| 3 | Weather observation | 21 bytes | 7 | 4 |

## Header (8 bytes)

| Offset | Field | Type | Meaning |
|---|---|---|---|
| 0 | `type` | u8 | Bits 7–5: format version, now 1. Bit 4: signed. Bits 3–0: kind |
| 1 | `count` | u8 | Number of records |
| 2 | `source` | u16 | ISO 3166-1 numeric country code × 64 + provider number (0–63) |
| 4 | `time` | u32 | Time sent, Unix time in UTC |

Example: Norway is 578. Provider 1 gives `578 × 64 + 1 = 36993`.

Two bridges relaying the same data use the same `source`, so receivers can remove duplicates.

MeshCore nodes drop a packet that is identical to one they have already seen. `time` must therefore be new in every packet, also when events are repeated.

## Position (6 bytes)

| Field | Type | Encoding |
|---|---|---|
| `lat` | i24 | `round(latitude × 2^23 / 90)`, limited to the i24 range |
| `lon` | i24 | `round(longitude × 2^23 / 180)`, limited to the i24 range |

One step is about 1.2 m in latitude. In longitude it is about 2.4 m at the equator and 1.2 m at 60° north.

## Kind 1: road event at a point (11 bytes)

| Offset | Field | Type | Meaning |
|---|---|---|---|
| 0 | `id` | u16 | First 2 bytes of the SHA-256 of the event's id in the source |
| 2 | `position` | 6 bytes | See above |
| 8 | `event` | u8 | Bits 7–3: event type. Bits 2–0: severity |
| 9 | `direction` | u8 | Affected direction of travel: compass heading in 2° steps (0–179). 255 = both or unknown |
| 10 | `expires` | u8 | 30-minute steps after `time`, up to 127.5 hours |

`source`, `id` and position together identify an event. A new packet with the same three replaces the old one. If an event moves, cancel it and send a new one.

## Kind 2: road event along a stretch (17 bytes)

The same 11 bytes as kind 1, followed by the end position (6 bytes). The receiver matches the start and end to the road on its own map.

### Event types

| Code | Event | Code | Event |
|---|---|---|---|
| 0 | Other | 12 | Strong wind |
| 1 | Accident | 13 | Poor visibility |
| 2 | Road works | 14 | Convoy driving |
| 3 | Obstruction on the road | 15 | Ferry cancelled or delayed |
| 4 | Broken-down vehicle | 16 | Bridge or tunnel problem |
| 5 | Animals on the road | 17 | Weight, height or width limit |
| 6 | Queue or slow traffic | 18 | Detour |
| 7 | Landslide or rockfall | 19 | Public event |
| 8 | Avalanche | 20 | Abnormal load |
| 9 | Flooding | 21 | Traffic lights out of order |
| 10 | Slippery road | 22 | Oil or other spill |
| 11 | Snow or drifting snow | 23–31 | Reserved |

### Severity

| Code | Meaning | Code | Meaning |
|---|---|---|---|
| 0 | Cancelled, remove the event | 4 | High |
| 1 | Information | 5 | Very high |
| 2 | Low | 6 | Road closed |
| 3 | Medium | 7 | Reserved |

## Kind 3: weather observation (21 bytes)

### What APRS does

APRS sends weather as text in a fixed order after the position. From the APRS specification:

```text
!4903.50N/07201.75W_220/004g005t077r000p000P000h50b09900wRSW
```

This means wind from 220° at 4 mph, gusts of 5 mph, 77 °F, no rain, 50 % humidity and 990.0 hPa.

This suggestion keeps these ideas from APRS:

- One report holds both the position and the measurements.
- The same basic measurements: wind, gust, temperature, rain, humidity, pressure and snow.
- Unknown values are marked as unknown instead of being sent as zero.
- A station may report something located elsewhere, as with APRS objects. Such an object can also be updated or cancelled, like the road events above.

It differs in three ways: binary instead of text, metric units, and extra fields for roads. The APRS example takes 60 bytes. A record here takes 21, with more fields.

### What MeshCore already has

MeshCore sensor nodes can report weather in the CayenneLPP format. That is a node's **own** measurements, sent to those who ask for or subscribe to them. A node with its own sensors should keep using that.

It is not a broadcast from a bridge that relays many stations. That is what this record is for.

### Record

| Offset | Field | Type | Unit | Unknown |
|---|---|---|---|---|
| 0 | `station` | u16 | First 2 bytes of the SHA-256 of the station's id in the source | – |
| 2 | `position` | 6 bytes | See above | – |
| 8 | `age` | u8 | Minutes from measurement to `time` | 255 |
| 9 | `air_temp` | i8 | 0.5 °C | -128 |
| 10 | `road_temp` | i8 | 0.5 °C, road surface | -128 |
| 11 | `wind_dir` | u8 | 2°, direction the wind comes from | 255 |
| 12 | `wind_speed` | u8 | 0.5 m/s | 255 |
| 13 | `wind_gust` | u8 | 0.5 m/s | 255 |
| 14 | `humidity` | u8 | % | 255 |
| 15 | `pressure` | u8 | hPa above 850 | 255 |
| 16 | `rain_1h` | u8 | 0.2 mm, last hour | 255 |
| 17 | `rain_24h` | u8 | 1 mm, last 24 hours | 255 |
| 18 | `snow_depth` | u8 | cm | 255 |
| 19 | `visibility` | u8 | 100 m | 255 |
| 20 | `surface` | u8 | Road surface code | 255 |

Values above the range are sent as the highest valid value.

| Surface code | Meaning | Surface code | Meaning |
|---|---|---|---|
| 0 | Dry | 4 | Slush |
| 1 | Moist | 5 | Snow |
| 2 | Wet | 6 | Ice |
| 3 | Frost | 7–254 | Reserved |

Weather warnings that affect driving, such as strong wind, are sent as road events.

## Signature (64 bytes, optional)

- Algorithm: Ed25519.
- Signed data: the ASCII text `mesh-road-weather-v1`, followed by the header and all records.
- The signature is placed last, and bit 4 of `type` is set.
- The bridge can sign with its own key, or with its node's MeshCore identity. The companion commands `CMD_SIGN_START`, `CMD_SIGN_DATA` and `CMD_SIGN_FINISH` (33–35) do the latter.
- Each bridge publishes its public key. Apps link the key to a `source`.
- Every packet is signed separately, so a lost packet does not affect the others.

Receivers should:

1. Drop a packet if its signature is wrong.
2. Mark events as unverified if the packet is unsigned or the key is unknown.
3. Keep the newest `time` for each event, also for cancelled events, and ignore older packets. This stops a cancelled event from being replayed.
4. Never change a route automatically because of unverified information.

A signature does not protect against jamming or someone filling the channel.

### Why a separate signature?

MeshCore signs adverts, but not channel datagrams. A datagram does not show who sent it either, and anyone who knows the channel name can send on it. Without this signature, false events cannot be told from real ones.

## Users of the regular MeshCore app

The regular app cannot show this format. For serious events, such as closed roads, a bridge can also send an ordinary text message on the same channel, for example:

```text
Rv 3 closed: landslide. Expected to open 18:00. 61.5000, 11.2500
```

Everyone who has added the channel can read it. The text and the sender's name share 160 characters. Each message takes a whole packet and is not signed, so use this sparingly.

## Airtime

Calculated time for one transmission with a region set. "After 3 hops" includes the path that repeaters add, with 2-byte path hashes. **Every repeater that forwards the packet uses the same time again.**

| Signed packet | Data | SF8, 62.5 kHz, CR 4/8, from the bridge | Same, after 3 hops | SF7, 62.5 kHz, CR 4/5, after 3 hops |
|---|---|---|---|---|
| 1 road event | 83 bytes | 1.1 s | 1.1 s | 0.4 s |
| 3 road events | 105 bytes | 1.2 s | 1.3 s | 0.5 s |
| 5 road events | 127 bytes | 1.5 s | 1.5 s | 0.6 s |
| 8 road events | 160 bytes | 1.7 s | 1.8 s | 0.7 s |
| 5 road stretches | 157 bytes | 1.6 s | 1.7 s | 0.6 s |
| 4 weather stations | 156 bytes | 1.6 s | 1.7 s | 0.6 s |

SF8 with CR 4/8 is used in Norway and SF7 with CR 4/5 in the Netherlands.

Suggested limits, for the area as a whole. The last column assumes full packets at the Norwegian settings. It shows the share of each repeater's allowance at 10 % duty cycle, which is 360 s per hour.

| Traffic | Limit | Share of each repeater's allowance |
|---|---|---|
| Reading the source | As often as the source allows, for example every 60 s | 0 % |
| New, changed or cancelled events | At most one packet every 10 minutes | 3.0 % |
| Repeating active events | At most one packet every 30 minutes | 1.0 % |
| Weather | At most one packet every 60 minutes | 0.5 % |
| **Total** | | **About 4.5 %** |

A full packet every 60 seconds would take about 30 %, which is too much for a shared network.

- A new road closure may be sent at once.
- Send only events and stations within the region used.
- Send the most serious events first. Leave out long-term road works if space is short.
- With two bridges in the same area, the second should stay silent while it hears the first.
- Follow the local duty-cycle rules.
- Ask the repeater owners in the region before starting a bridge.

## Forwarding by repeaters

- Only repeaters forward packets. Ordinary companion nodes do not, so coverage depends on how well the repeaters are linked.
- Repeaters forward the packet if they accept its region. They do not need the channel key.
- Packets without a region may be limited to a few hops or dropped, depending on each repeater's settings. A bridge should always set a region.
- All nodes must use the same radio settings as the local network. In Norway that is 869.618 MHz, 62.5 kHz, SF8, CR 4/8.

## Existing format: Road Events

MeshCore already has a registered format for road reports, Road Events (`0x0150`), used by Roadstr and Roadbeacon on the channel `#roadstr`. It carries reports and votes from drivers, signed by each author, with one report of 117–163 bytes per packet.

This suggestion is for another use: many events at once from an official source, at 11 bytes each. The two can be used side by side, and an app can show both.

## Example packets

These show the data part of the datagram. All values are hexadecimal and use `source` 36993 and time 2026-12-28 12:00:00 UTC.

**Road event, unsigned (19 bytes):** landslide, road closed, both directions, 61.5° N 11.25° E, expires after 6 hours.

```text
21018190404f326b2b1a7777570000083eff0c
```

**The same event, signed (83 bytes):**

```text
31018190404f326b2b1a7777570000083eff0c1c7ec83dff62cb720211584d9e
2e0196c1882684e7ce9ab626b42450b9148980621024fa6edb901e3b17d33c3a
c470efac226e39725495cffb7a92a105375e02
```

Test key only, never use it for real traffic. Private key (seed): bytes `00` to `1f` in order. Public key:

```text
03a107bff3ce10be1d70dd18e74bc09967e4d6309ba50d5f1ddc8664125531b8
```

**Road stretch, unsigned (25 bytes):** road works, medium severity, direction 180°, from 61.5° N 11.25° E to 61.6° N 11.2° E, expires after 48 hours.

```text
22018190404f326b2c1a777757000008135a60e09b57e6f607
```

**Weather, unsigned (29 bytes):** 10 minutes old, air -7.5 °C, road -6.0 °C, wind from 220° at 8 m/s, gusts 14 m/s, humidity 86 %, 1000 hPa, rain 0.4 mm last hour and 6 mm last 24 hours, snow depth 35 cm, visibility 4 km, snow on the road.

```text
23018190404f326b42007777570000080af1f46e101c56960206232805
```

## Open questions

1. Is a separate format wanted, or should Road Events be extended to cover official sources?
2. Which channel name should be used, and should it be the same in all countries?
3. Who assigns provider numbers and publishes the public keys?
4. Do the terms of each data source allow relaying by radio, and how should the source be credited?
5. What do repeater owners consider an acceptable amount of traffic?
6. Should the same data also be sent over Meshtastic? The records and signature can be the same. Packets there can be larger, up to 233 bytes, so a packet meant for both must stay within 165 bytes.

## References

- [MeshCore firmware and documentation](https://github.com/meshcore-dev/MeshCore), checked at v1.19.0
- [MeshCore data type allocations](https://github.com/meshcore-dev/MeshCore/blob/main/docs/number_allocations.md)
- [Road Events format](https://github.com/jooray/roadbeacon/blob/main/nips/road-events.md)
- [Norwegian MeshCore settings, LA3T](https://www.la3t.no/meshcore/)
- [APRS specification, weather reports](https://aprs-protocol-specification.pages.dev/markitdown/17-weather-reports)
- [DATEX II from the Norwegian Public Roads Administration](https://www.vegvesen.no/en/fag/technology/open-data/a-selection-of-open-data/what-is-datex/)
- [List of DATEX providers](https://github.com/Supermagnum/navi-server/blob/main/docs/datex-providers.md)


Filed as issue: https://github.com/meshcore-dev/MeshCore/issues/4238
