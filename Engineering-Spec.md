# Grimnir Radio — Software Engineering Spec

**Version:** 1.18.64
**Architecture:** Go-Based Broadcast Automation Platform
**License:** AGPL-3.0-or-later
**Status:** Production-ready

This document describes the architecture, design decisions, and technical specifications for Grimnir Radio — a modern broadcast automation system combining professional scheduling, GStreamer-based audio processing, and a built-in HTTP stream relay, without dependency on Liquidsoap or Icecast.

---

## Design Principles

### Core Principle
**Go owns the control plane. A dedicated media engine owns real-time audio.**

### Key Tenets
1. **No audio scripting DSL** - Declarative configuration, not embedded logic
2. **No monolithic process** - Separate concerns, isolated failure domains
3. **Planner/Executor separation** - Timeline generation separate from execution
4. **Observable and controllable** - All actions via API, real-time telemetry
5. **Deterministic scheduling** - Same inputs → same outputs
6. **Suitable for 24/7 unattended operation**

---

## Context & Goals

### Implemented Goals

- Deliver a reliable, deterministic radio automation control plane
- Replace Liquidsoap with a graph-based media pipeline (GStreamer-based, gRPC-controlled)
- Support multiple databases (PostgreSQL, MySQL, SQLite)
- JWT-based authentication with RBAC
- Event-driven architecture for inter-service communication (Redis/NATS/in-memory)
- Multi-station/multi-mount architecture
- API-first design (REST + WebSocket)
- Sample-accurate timing with professional DSP (loudness normalization, AGC, compression, limiting, and 8+ additional node types)
- Multiple outputs per station with isolated failure domains
- Priority-based source management with 5-tier ladder
- Production-grade observability (OpenTelemetry tracing, Prometheus metrics)
- Built-in HTTP stream relay (ICY metadata, HLS, failover chains) — no Icecast required
- Live DJ input (RTP, SRT, WebRTC)
- Multi-instance horizontal scaling with Redis-based leader election and CRC32 consistent hashing
- Migration tools for AzuraCast and LibreTime

---

## High-Level Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                    API Gateway (Go)                          │
│         :8080 REST + :9091 gRPC + WebSocket + SSE            │
│              JWT Auth + RBAC + Rate Limiting                 │
└───────┬──────────────────────────────────┬───────────────────┘
        │                                  │
   ┌────▼─────────────┐            ┌──────▼────────────────┐
   │   Planner        │            │  Media Library        │
   │  (Scheduler)     │            │   Service             │
   │                  │            │  - LUFS Analysis      │
   │ - Smart Blocks   │            │  - Rotation Rules     │
   │ - Clock Compile  │            │  - Artist Separation  │
   │ - Timeline Gen   │            │  - Metadata Index     │
   └────┬─────────────┘            └───────────────────────┘
        │
        │ Schedule Timeline (time-ordered events)
        │
   ┌────▼──────────────────────────────────────────────────┐
   │         Station Executor Pool (Go)                    │
   │  [Executor-1] [Executor-2] ... [Executor-N]           │
   │  One per station │ State Machine │ Priority Logic     │
   └────┬──────────────────────────────────────┬───────────┘
        │                                      │
        │ gRPC Control Channel          Telemetry Stream
        │ (LoadGraph, Play, Stop, Fade)       │
        │                                      │
   ┌────▼──────────────────────────────────────▼───────────┐
   │       Media Engine (GStreamer per station)            │
   │                                                        │
   │  [Input] → [Decode] → [DSP Graph] → [Encode] → [Out] │
   │              ↓           ↓             ↓         ↓    │
   │           Files      Loudness        MP3    HTTP Relay │
   │           Live       AGC/Comp        AAC    HLS        │
   │           WebRTC     Limiter         Opus   Recording  │
   │                      Ducking                           │
   │                      EQ/Gate                           │
   │                                                        │
   │  Telemetry: buffer_depth, dropouts, cpu, loudness     │
   └────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────┐
│         Realtime Event Bus (Redis/NATS/in-memory)         │
│  Events: now_playing, source_failure, buffer_health        │
└────────────────────────────────────────────────────────────┘
```

---

## Process Architecture

### Two-Binary Design

**Binaries:**

1. **`grimnirradio`** (Control Plane) - Port 8080
   - Single entry point for all API traffic
   - Authentication and authorization
   - Scheduler (30-second tick, 48h rolling window)
   - Executor pool (one goroutine per station)
   - Priority system (5-tier ladder)
   - Webstream relay with ICY/HLS/failover
   - WebSocket/SSE connections
   - Event bus coordination

2. **`mediaengine`** (Media Engine) - Port 9091
   - Graph-based audio pipeline (GStreamer)
   - gRPC server for control commands
   - 12+ DSP node types
   - Telemetry stream back to executor
   - Multiple outputs per instance
   - Isolated failure domains

---

## Modules & Responsibilities

### Implemented Modules

**`cmd/grimnirradio`**
- Main binary entry point
- Bootstraps all services
- Graceful shutdown orchestration

**`cmd/mediaengine`**
- Separate media engine binary
- gRPC server implementation
- GStreamer graph builder and manager
- Per-station pipeline isolation
- Telemetry publisher

**`internal/api`**
- 26+ REST endpoints (stations, media, smart blocks, clocks, schedule, playout, analytics, webstreams, migrations, priority)
- WebSocket event streaming
- JWT middleware
- RBAC enforcement
- Request/response validation

**`internal/scheduler`**
- Smart Block rule evaluation
- Clock template compilation
- 48-hour rolling schedule generation (30-second tick)
- Deterministic materialization (seeded random)
- Quota enforcement, separation windows

**`internal/executor`**
- Per-station execution goroutines
- State machine: Idle → Loading → Playing → Fading → Error → Stopped
- Priority-based source management
- gRPC client to media engine
- Telemetry monitoring and failover logic

**`internal/mediaengine`**
- gRPC client for media engine control
- Command wrappers: LoadGraph, Play, Stop, Fade, InsertEmergency, RouteLive
- Telemetry stream consumer

**`internal/priority`**
- 5-tier priority ladder definitions and logic
- Source priority: Emergency (0) → Live Override (1) → Live Scheduled (2) → Automation (3) → Fallback (4)
- Conflict resolution

**`internal/playout`**
- Director and playback management
- Joins relative media paths with `mediaRoot` before sending to media engine
- Coordinates executor with media engine commands

**`internal/webstream`**
- Built-in HTTP/ICY stream relay
- ICY metadata polling and injection; falls back to `icy-name`/`icy-description` headers when `StreamTitle` is empty
- HLS output
- Failover chains with exponential backoff and configurable grace windows
- Preflight validation before scheduled slot begins
- Now-playing updates via play history

**`internal/live`**
- Live DJ input authorization
- RTP, SRT, WebRTC source support
- Handover triggering via priority system
- DJ connect/disconnect events

**`internal/clock`**
- Clock hour template processing
- Slot compilation (smart block, hard item, stopset)
- Schedule simulation

**`internal/models`**
- GORM data models for all entities
- JSON field support for flexible metadata
- Relationship definitions

**`internal/db`**
- Connection management via GORM
- Automatic migrations on startup
- Multi-backend support (PostgreSQL, MySQL, SQLite)

**`internal/auth`**
- JWT token issuance and validation
- Claims structure (user_id, roles, station_id)
- 3-tier RBAC middleware (admin, manager, dj)

**`internal/events`**
- Event bus abstractions (in-memory, Redis Pub/Sub, NATS JetStream)
- Event types: now_playing, health, schedule.update, dj.connect, webstream.failover, priority.change
- Multi-instance support

**`internal/media`**
- File storage abstraction (filesystem or S3)
- Upload handling (multipart)
- Path generation: relative paths in database, absolute paths sent to media engine
- `Store()` returns relative path; `Delete()` joins with rootDir

**`internal/migration`**
- AzuraCast backup import
- LibreTime backup import
- Dry-run mode with diff preview
- Progress tracking via WebSocket events

**`internal/config`**
- Environment variable loading
- Validation and defaults
- Dual naming support (`GRIMNIR_*` preferred, falls back to `RLM_*`)

**`internal/logging`**
- Zerolog configuration
- Development vs production formatting
- Request ID propagation

**`proto/mediaengine/v1/`**
- Protobuf definitions for media engine gRPC interface
- Service: LoadGraph, Play, Stop, Fade, InsertEmergency, RouteLive, StreamTelemetry

---

## Data Model

### Implemented Entities

All entities exist in `internal/models/`:

- **users**: Authentication accounts (id, email, password_hash, role)
- **stations**: Station definitions with timezone support
- **mounts**: Output streams with encoder configuration
- **encoder_presets**: GStreamer encoder templates
- **media_items**: Audio files with metadata, analysis results, cue points, OriginalFilename, FileModifiedAt
- **tags**: Metadata labels for categorization
- **media_tag_links**: Many-to-many media↔tags
- **smart_blocks**: Rule definitions with filters, quotas, separation
- **clock_hours**: Hour templates with slots
- **clock_slots**: Clock elements (smart_block, hard_item, stopset)
- **schedule_entries**: Materialized schedule with time windows
- **play_history**: Played tracks for analytics and separation rules; updated with ICY metadata from webstreams
- **analysis_jobs**: Analyzer work queue
- **executor_states**: Per-station runtime state (state enum, current priority, source type, heartbeat)
- **priority_sources**: Active sources with priority tier, starts_at, ends_at, active flag
- **webstreams**: External stream definitions with URL, fallback URLs, health state

---

## API Surface (v1)

### Implemented Endpoints

**Auth:**
- `POST /api/v1/auth/login` - Login → JWT token
- `POST /api/v1/auth/refresh` - Refresh token

**Stations:**
- `GET /api/v1/stations` - List stations
- `POST /api/v1/stations` - Create station (admin, manager)
- `GET /api/v1/stations/{id}` - Get station

**Mounts:**
- `GET /api/v1/stations/{id}/mounts` - List mounts
- `POST /api/v1/stations/{id}/mounts` - Create mount

**Media:**
- `POST /api/v1/media/upload` - Upload audio
- `GET /api/v1/media/{id}` - Get media details

**Smart Blocks:**
- `GET /api/v1/smart-blocks` - List smart blocks
- `POST /api/v1/smart-blocks` - Create
- `POST /api/v1/smart-blocks/{id}/materialize` - Generate playlist

**Clocks:**
- `GET /api/v1/clocks` - List clocks
- `POST /api/v1/clocks` - Create
- `POST /api/v1/clocks/{id}/simulate` - Preview schedule

**Schedule:**
- `GET /api/v1/schedule` - Get upcoming entries
- `POST /api/v1/schedule/refresh` - Rebuild
- `PATCH /api/v1/schedule/{id}` - Modify entry

**Live:**
- `POST /api/v1/live/authorize` - Authorize live source
- `POST /api/v1/live/handover` - Trigger live takeover

**Playout:**
- `POST /api/v1/playout/reload` - Restart pipeline
- `POST /api/v1/playout/skip` - Skip track
- `POST /api/v1/playout/stop` - Stop

**Priority Management:**
- `POST /api/v1/priority/emergency` - Emergency takeover (priority 0)
- `POST /api/v1/priority/override` - Manual override (priority 1)
- `GET /api/v1/priority/sources` - List active sources
- `DELETE /api/v1/priority/sources/{id}` - Remove source

**Executor State:**
- `GET /api/v1/executor/states` - List all executor states
- `GET /api/v1/executor/states/{stationID}` - Get state for station

**Webstreams:**
- `GET /api/v1/webstreams` - List webstreams
- `POST /api/v1/webstreams` - Create webstream
- `GET /api/v1/webstreams/{id}` - Get webstream
- `PATCH /api/v1/webstreams/{id}` - Update webstream
- `DELETE /api/v1/webstreams/{id}` - Delete webstream
- `GET /api/v1/webstreams/{id}/health` - Check health

**Migrations:**
- `POST /api/v1/migrations/azuracast` - Import AzuraCast backup
- `POST /api/v1/migrations/libretime` - Import LibreTime backup
- `GET /api/v1/migrations/{jobID}` - Migration status
- `GET /api/v1/migrations/{jobID}/events` - SSE progress stream

**Analytics:**
- `GET /api/v1/analytics/now-playing` - Current track
- `GET /api/v1/analytics/spins` - Play history

**Events:**
- `GET /api/v1/events` - WebSocket stream

**Health:**
- `GET /healthz` - Health check
- `GET /api/v1/health` - Detailed health

**Media Engine Control (internal gRPC, not HTTP):**
```
rpc LoadGraph(GraphConfig) returns (GraphHandle)
rpc Play(PlayRequest) returns (PlayResponse)
rpc Stop(StopRequest) returns (StopResponse)
rpc Fade(FadeRequest) returns (FadeResponse)
rpc InsertEmergency(InsertRequest) returns (InsertResponse)
rpc RouteLive(RouteRequest) returns (RouteResponse)
rpc StreamTelemetry(TelemetryRequest) returns (stream Telemetry)
```

---

## Scheduling Model

### Key Properties
- **Deterministic**: Same inputs → same outputs
- **30-second tick**: Scheduler runs every 30 seconds
- **48-hour rolling window**: Schedule materialized 48 hours in advance
- **Planner/Executor separation**: Timeline generation distinct from execution

### Timeline Generation

1. Load clock templates for station
2. Compile hour-by-hour structure
3. Materialize Smart Blocks (deterministic seeded generation)
4. Insert scheduled shows/overrides
5. Validate: no gaps, no overlaps, separation rules honored
6. Persist timeline to `schedule_entries` table
7. Publish `schedule.refresh` event

### Executor Process

1. Poll timeline for upcoming events (T-5 min lookahead)
2. At T-30s: preload next item (download, decode, analyze)
3. At T-5s: check priority (is there a higher-priority source?)
4. At T: execute transition (fade out current, fade in next)
5. Monitor telemetry (buffer health, dropouts)
6. On failure: escalate to fallback

---

## Media Engine

### DSP Node Types (12+)

1. **Loudness Normalization** - EBU R128 / ATSC A/85; target LUFS configurable; true peak limit
2. **AGC (Automatic Gain Control)** - Maintains consistent signal level; attack/release times
3. **Compressor** - Dynamic range compression; threshold, ratio, knee, attack, release, makeup gain
4. **Limiter** - Brick-wall limiting; look-ahead; prevents clipping
5. **EQ (Equalizer)** - Multi-band parametric equalization
6. **Gate** - Noise gate; threshold-based silence suppression
7. **Silence Detector** - Dead air detection; triggers failover to fallback
8. **Ducking** - Sidechain ducking for microphone over music
9. **Stereo Enhancer** - Stereo width processing
10. **De-esser** - Sibilance reduction
11. **Transient Shaper** - Attack/sustain shaping
12. **Harmonic Exciter** - Harmonic enhancement

### Input Sources

- MP3, AAC, FLAC, OGG, WAV (file-based with seek support for cue points)
- RTP (RFC 3550) live input
- SRT (Secure Reliable Transport) live input
- WebRTC (browser-based DJ)
- External HTTP/ICY streams (via webstream relay)

### Output Formats

- HTTP stream relay (MP3, AAC, Opus) — built-in, no Icecast required
- HLS (HTTP Live Streaming)
- Recording (continuous timestamped files)

### Media Path Handling

**Critical**: Media paths in the database are **relative** (e.g., `station_id/ab/cd/file.audio`), not absolute.

- `internal/media/storage_fs.go`: `Store()` returns relative path, `Delete()` joins with rootDir
- `internal/playout/director.go`: Joins relative paths with `mediaRoot` before sending to media engine
- The media engine receives **absolute paths** via gRPC

---

## Priority System

### 5-Tier Priority Ladder

```
Priority 0: Emergency         [INTERRUPTS EVERYTHING]
  ↓         EAS alerts, system failure fallback
Priority 1: Live Override     [PREEMPTS SCHEDULED]
  ↓         Manual DJ takeover, manager override
Priority 2: Live Scheduled    [REPLACES AUTOMATION]
  ↓         Booked live shows
Priority 3: Automation        [NORMAL OPERATION]
  ↓         Smart Blocks, scheduled tracks
Priority 4: Fallback          [DEAD AIR PREVENTION]
              Emergency audio loop
```

### Priority Rules

1. Lower number = higher priority
2. Active priority source preempts all higher numbers
3. Equal priority → first in time wins
4. Priority 0 interrupts immediately (< 500ms)
5. Priority 1-2 fade out current (configurable fade time)
6. Priority 3-4 wait for natural transition

---

## Observability & Reliability

### Metrics (Prometheus)

**Planner Metrics:**
```
grimnir_planner_build_duration_seconds{station_id}
grimnir_planner_entries_generated_total{station_id}
grimnir_planner_smart_block_materialize_duration_seconds{block_id}
grimnir_planner_separation_violations_total{station_id}
```

**Executor Metrics:**
```
grimnir_executor_state{station_id, state}
grimnir_executor_transition_duration_seconds{station_id}
grimnir_executor_priority_changes_total{station_id, from_priority, to_priority}
```

**Media Engine Metrics:**
```
grimnir_media_buffer_depth_samples{station_id}
grimnir_media_dropouts_total{station_id}
grimnir_media_cpu_usage_percent{station_id}
grimnir_media_loudness_lufs{station_id}
grimnir_media_true_peak_dbtp{station_id}
grimnir_media_output_health{station_id, output_id}
```

**API Metrics:**
```
grimnir_api_request_duration_seconds{endpoint, method}
grimnir_api_requests_total{endpoint, method, status}
grimnir_api_active_websockets{event_type}
```

### Tracing (OpenTelemetry)

```bash
GRIMNIR_TRACING_ENABLED=true
GRIMNIR_OTLP_ENDPOINT=localhost:4317
GRIMNIR_TRACING_SAMPLE_RATE=0.1
```

### Logging

**Structured Logging (Zerolog):**
- JSON format in production
- Console format in development
- Fields: `timestamp`, `level`, `message`, `station_id`, `request_id`, `user_id`, `component`

### Failure Domains

| Component Fails | What Stops | What Continues |
|-----------------|------------|----------------|
| API Gateway | HTTP requests | Playout, executor, media engine |
| Scheduler | Schedule updates | Current playout, executor follows existing timeline |
| Executor (one station) | That station's playout | All other stations |
| Media Engine (one station) | That station's outputs | All other stations |
| Output (one stream) | That stream | All other outputs on same station |
| Database | Writes (reads from cache) | Playout from memory timeline |
| Redis/NATS | New event subscriptions | Existing subscriptions, playout |

---

## Configuration

### Key Environment Variables

```bash
GRIMNIR_DB_DSN="postgres://..."         # Database connection string
GRIMNIR_REDIS_ADDR=localhost:6379       # Redis for events/leadership
GRIMNIR_MEDIA_ENGINE_GRPC_ADDR=localhost:9091  # Media engine gRPC
GRIMNIR_MEDIA_ROOT=/var/lib/grimnir/media      # Media base directory
GRIMNIR_JWT_SIGNING_KEY=secret          # JWT signing secret
GRIMNIR_HTTP_PORT=8080                  # HTTP port
GRIMNIR_METRICS_BIND=127.0.0.1:9000    # Prometheus metrics endpoint
GRIMNIR_TRACING_ENABLED=true           # OpenTelemetry tracing
GRIMNIR_OTLP_ENDPOINT=localhost:4317   # OTLP collector
GRIMNIR_EVENT_BUS_BACKEND=redis        # redis | nats | memory
GRIMNIR_NATS_URL=nats://localhost:4222 # NATS (if selected)
```

`GRIMNIR_*` prefix is preferred; `RLM_*` variants accepted for backward compatibility.

---

## Technology Stack

**Core:**
- Go 1.24
- Chi v5 (HTTP router)
- GORM (ORM with PostgreSQL/MySQL/SQLite)
- Zerolog (structured logging)
- nhooyr.io/websocket (WebSocket)
- golang-jwt/jwt/v5 (JWT auth)
- google/uuid (UUID generation)
- golang.org/x/crypto (bcrypt)
- google.golang.org/grpc (media engine control)
- google.golang.org/protobuf (message serialization)
- github.com/go-redis/redis/v9 (event bus)
- github.com/nats-io/nats.go (alternative event bus)
- go.opentelemetry.io/otel (distributed tracing)
- github.com/prometheus/client_golang (metrics)

**External:**
- GStreamer 1.0 with plugins: base, good, bad, ugly (audio processing)
- PostgreSQL 12+ / MySQL 8+ / SQLite 3 (database)
- S3-compatible object storage (optional)
- Redis (event bus and leader election)
- NATS (alternative event bus)

---

## Security

**Implemented:**
- JWT-based authentication with 15-minute TTL
- RBAC with three roles: admin, manager, dj
- Route-level middleware for auth and role enforcement
- Bcrypt password hashing (cost 10)
- SQL injection protection via GORM parameterization
- Request context for auth claims propagation
- TLS via reverse proxy (nginx/caddy)
- Metrics endpoint localhost-only by default

---

## Non-Goals

Per the design brief, these are explicitly out of scope:

- No embedded audio scripting language - No Liquidsoap DSL, no Lua, no JavaScript audio scripting
- No dependency on Icecast — built-in HTTP stream relay handles all output
- No per-output encoders duplicating work - One decode/DSP chain, multiple encoder forks
- No CLI glue scripts - All control via API (HTTP or gRPC)
- No restart for schedule changes - Dynamic reconfiguration only

---

## Summary

Grimnir Radio v1.18.64 is a production-ready Go broadcast automation platform. The system implements the **"Go owns the control plane, a dedicated media engine owns real-time audio"** architecture with clean separation of concerns, isolated failure domains, 5-tier priority management, a built-in HTTP stream relay (no Icecast dependency), 12+ DSP node types, multi-instance horizontal scaling, migration tools for AzuraCast and LibreTime, and full OpenTelemetry/Prometheus observability.
