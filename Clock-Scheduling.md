# Clock Scheduling

Clock templates define the structure of your broadcast day. Each clock covers a time window (e.g., 6am-10am) and contains slots that specify what type of content plays and when.

## How Clocks Work

```
  Hour 13:00                              Hour 14:00
  ├──────────────────────────────────────────┤
  │  Smart Block: "Afternoon Mix" (55 min)   │ Jingle │
  │  Position 0, Offset 0:00                 │ Pos 1  │
  └──────────────────────────────────────────┘ 0:55   │
```

A clock template is selected based on the current hour. The scheduler reads the slots, runs smart blocks, and writes concrete schedule entries.

## Creating a Clock Template

Go to **Dashboard → Clocks → New**:

- **Name**: Descriptive label (e.g., "Morning Drive")
- **Start Hour**: When this clock begins (0-23, station timezone)
- **End Hour**: When this clock ends (1-24, exclusive)
- **Slots**: The content blocks within the clock

### Time Windows

| Start | End | Covers |
|-------|-----|--------|
| 6 | 10 | 6:00 AM to 9:59 AM (4 hours) |
| 22 | 2 | 10:00 PM to 1:59 AM (overnight wrap) |
| 0 | 24 | All day (catch-all) |

The end hour is **exclusive** — a clock with `start=13, end=15` covers 1:00 PM and 2:00 PM, but 3:00 PM falls to the next clock.

### Overnight Clocks

Clocks support overnight wrapping. A clock with `start=22, end=6` covers 10 PM through 5:59 AM.

## Slot Types

Each slot in a clock has a type, position, offset, and payload:

### Smart Block Slot
Runs a smart block to generate tracks.

```json
{
  "position": 0,
  "offset_ms": 0,
  "type": "smart_block",
  "payload": {
    "smart_block_id": "uuid-of-your-block",
    "duration_ms": 3300000
  }
}
```

- `duration_ms` overrides the smart block's built-in target duration
- If omitted, uses the block's own target

### Playlist Slot
Plays a specific playlist in track order.

```json
{
  "position": 1,
  "offset_ms": 3300000,
  "type": "playlist",
  "payload": {
    "playlist_id": "uuid-of-playlist",
    "duration_ms": 300000
  }
}
```

### Hard Item Slot
Plays one specific audio file (jingle, promo, station ID).

```json
{
  "position": 2,
  "offset_ms": 3300000,
  "type": "hard_item",
  "payload": {
    "media_id": "uuid-of-media-item"
  }
}
```

Duration is the file's actual length unless overridden.

### Webstream Slot
Relays an internet radio stream.

```json
{
  "position": 0,
  "offset_ms": 0,
  "type": "webstream",
  "payload": {
    "webstream_id": "uuid-of-webstream"
  }
}
```

Webstream entries automatically expand to fill the clock's time window. A 2-hour clock (13-15) produces a single 2-hour webstream entry.

### Stopset Slot
A commercial or underwriting break.

```json
{
  "position": 3,
  "offset_ms": 1800000,
  "type": "stopset",
  "payload": {
    "playlist_id": "uuid-of-ad-playlist",
    "duration_ms": 180000
  }
}
```

## Clock Priority (Narrow Beats Broad)

When multiple clocks cover the same hour, the **narrowest window wins**:

```
Clock A:  0-24 (24 hours)  → "Default Mix"
Clock B:  6-12 (6 hours)   → "Morning Block"    ← Wins 6-11
Clock C:  8-9  (1 hour)    → "Breakfast Show"    ← Wins at 8
```

Priority is determined by `(end_hour - start_hour)` ascending. Ties are broken by `start_hour` then `created_at`.

This means you can set up a broad catch-all clock and override specific hours with more targeted programming.

## Multi-Hour Clocks

A clock covering multiple hours (e.g., 13-15) will:

1. Generate a **single entry** for webstream slots spanning the full window
2. Generate **per-hour entries** for smart block/playlist/hard item slots

For smart blocks, the engine runs once per hour within the clock's window, each hour producing its own set of tracks.

## Example: Full 24-Hour Station

```
Clock: "Late Night Ambient"     (0-6)    → Webstream: SomaFM Drone Zone
Clock: "Morning News"           (6-7)    → Webstream: BBC World Service
Clock: "Morning Drive"          (7-10)   → Smart Block: Upbeat Pop/Rock
Clock: "Midday Mix"             (10-14)  → Smart Block: Variety
Clock: "Afternoon"              (14-18)  → Smart Block: Chill Mix
Clock: "Evening Groove"         (18-21)  → Smart Block: R&B/Soul
Clock: "Late Night Jazz"        (21-24)  → Smart Block: Jazz
```

Every hour is covered. No gaps. The scheduler runs through each hour and generates the appropriate entries.

## Example: Clock with Multiple Slots

A more complex hour with bumpers and a stopset:

```
Clock: "Morning Drive" (7-10)
  Slot 0 (offset 0:00):  Hard Item — "good-morning-jingle.mp3"
  Slot 1 (offset 0:00):  Smart Block — "Morning Mix" (25 min)
  Slot 2 (offset 0:25):  Stopset — "Morning Ads" playlist (3 min)
  Slot 3 (offset 0:28):  Smart Block — "Morning Mix" (25 min)
  Slot 4 (offset 0:53):  Hard Item — "station-id.mp3"
```

## Simulating a Clock

Before committing, use the **Simulate** button on the clock detail page (or via API) to see what the scheduler would generate:

```
POST /api/v1/clocks/{clockID}/simulate?minutes=60
```

Returns a list of `SlotPlan` entries showing start times, end times, durations, and slot types.

## Managing Clocks via API

### List Clocks
```
GET /api/v1/clocks?station_id={stationID}
```

### Create Clock
```
POST /api/v1/clocks
{
  "station_id": "uuid",
  "name": "Evening Jazz",
  "start_hour": 18,
  "end_hour": 22,
  "slots": [
    {
      "position": 0,
      "offset_ms": 0,
      "type": "smart_block",
      "payload": {"smart_block_id": "uuid", "duration_ms": 3300000}
    }
  ]
}
```

### Update Clock
```
PUT /api/v1/clocks/{clockID}
```
Same body as create. All existing slots are replaced.

### Delete Clock
```
DELETE /api/v1/clocks/{clockID}
```
Deletes the clock and all its slots. Triggers a schedule refresh.

## Timezone Handling

Clocks use your station's configured timezone. If your station is set to `America/New_York`, a clock with `start_hour=6` means 6:00 AM Eastern, regardless of the server's timezone.

If no timezone is configured, UTC is used.

## See Also

- [Smart Blocks](Smart-Blocks) — Rule-based content selection
- [Scheduling Guide](Scheduling-Guide) — End-to-end walkthrough
