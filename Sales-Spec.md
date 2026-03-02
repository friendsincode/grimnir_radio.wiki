# Grimnir Radio — Sales Spec

**Version:** 1.18.64
**License:** AGPL-3.0-or-later
**Status:** Production-ready

This document describes Grimnir Radio's value proposition, target customers, and capabilities. All listed features are fully implemented and available in the current release.

---

## One-Liner

Professional radio automation where Go owns the control plane and a dedicated media engine owns real-time audio — deterministic scheduling, seamless live handover, consistent sound, and a built-in stream relay, all without Liquidsoap scripting or Icecast dependency.

---

## Current Status

**Production Release (v1.18.64)** — Grimnir Radio is production-ready and in active deployment.

**What's Available Now:**
- Complete broadcast automation control plane (Go 1.24, Chi v5, GORM)
- 48-hour rolling schedule automation with clock templates and smart blocks
- GStreamer-based media engine with 12+ DSP node types, controlled via gRPC
- 5-tier priority ladder: Emergency → Live Override → Live Scheduled → Automation → Fallback
- Built-in HTTP stream relay with ICY metadata, HLS output, and failover chains — no Icecast required
- Live DJ input (RTP, SRT, WebRTC) with priority-based handover
- Multi-instance horizontal scaling with Redis leader election and consistent hashing
- Migration tools for AzuraCast and LibreTime
- Full OpenTelemetry tracing and Prometheus metrics
- JWT authentication with 3-tier RBAC (admin, manager, DJ)
- Multi-station/multi-mount architecture with per-station isolation
- PostgreSQL, MySQL, and SQLite database support
- 26+ REST API endpoints with WebSocket real-time events

---

## Target Customers

### Primary Markets

**Community Radio Stations**
- Independent and community stations upgrading from manual or legacy tools
- Campus and low-power FM/online stations needing modern scheduling
- Need: Reliable automation without enterprise pricing
- Pain point: Current tools (LibreTime, AzuraCast) are complex or unstable

**Streaming-Only Stations**
- Online-only broadcasters prioritizing sound consistency and uptime
- Podcast networks expanding into live streaming
- Need: Simple, deterministic scheduling with consistent loudness
- Pain point: Liquidsoap scripting is too complex for non-developers

**Content Networks**
- Syndicating shows across multiple stations/mounts
- Managing multiple related stations from a single control plane
- Need: Multi-tenant architecture, efficient media management
- Pain point: Running separate instances for each station is costly

**Commercial Broadcasters**
- Small-to-medium commercial stations
- Broadcast groups managing multiple markets
- Need: Production-grade uptime, reliable live handover, migration from existing systems
- Pain point: Enterprise solutions are expensive; open-source has historically lacked production reliability

**Educational Institutions**
- College radio training programs and high school media programs
- Need: Approachable API, clear role separation (admin/manager/DJ)
- Pain point: Professional tools have steep learning curves

---

## Problems We Solve

**Complex Scheduling = Wasted Time**
- Problem: Manual playlist creation takes hours each week
- Solution: Smart Blocks with rule-based generation (genre, mood, BPM, separation rules, quotas)
- Benefit: 15-minute music block generated in under 200ms; deterministic and repeatable

**Unpredictable Automation = On-Air Mistakes**
- Problem: Schedule gaps, unexpected tracks, violated rotation rules
- Solution: 48-hour rolling schedule with validation; clock templates with stopsets; 30-second tick keeps schedule current
- Benefit: See exactly what will play; modify schedule entries in real-time

**Liquidsoap Complexity = Development Bottleneck**
- Problem: Liquidsoap scripting (OCaml-based DSL) requires specialized expertise; hard to debug and maintain
- Solution: Go control plane + GStreamer media engine with gRPC interface; declarative configuration — no scripting DSL
- Benefit: Standard engineering tools work; maintainable codebase; no OCaml expertise required

**Inconsistent Loudness = Listener Fatigue**
- Problem: Volume jumps between tracks harm listener experience
- Solution: Graph-based DSP pipeline with loudness normalization (EBU R128/ATSC A/85); analysis at ingest, enforcement at playout; 12+ DSP node types including AGC, compressor, limiter, EQ, gate, and more
- Benefit: Consistent volume across entire broadcast; professional sound quality

**Fragile Live Handovers = Dead Air**
- Problem: DJ transitions fail, causing embarrassing gaps; no priority system for emergency content
- Solution: 5-tier priority ladder (Emergency > Live Override > Live Scheduled > Automation > Fallback) with seamless crossfades; sub-3-second transitions
- Benefit: Emergency content always takes priority; no dead air; automatic fallback

**Monolithic Failures = Total Outage**
- Problem: Single component crash takes down entire broadcast
- Solution: Two-binary architecture (control plane + media engine) with isolated failure domains; GStreamer crash doesn't affect API or scheduling
- Benefit: Graceful degradation; easier debugging; clear failure boundaries

**Icecast Dependency = Operational Overhead**
- Problem: Managing and securing a separate Icecast server adds complexity
- Solution: Built-in HTTP stream relay with ICY metadata injection, HLS output, and automatic failover chains — no Icecast required
- Benefit: Fewer moving parts; automatic source failover; ICY metadata and now-playing always current

**Migration from Legacy = Downtime Risk**
- Problem: Switching platforms means hours or days of manual data entry
- Solution: One-command import from AzuraCast/LibreTime backups; dry-run preview with diff report; per-mount cutover
- Benefit: Hours reduced to minutes; validated import; rollback capability

**Multi-Station Complexity = Operational Overhead**
- Problem: Managing multiple stations requires separate tools and workflows
- Solution: Multi-station architecture with per-station isolation; Redis-based leader election and CRC32 consistent hashing for horizontal scaling
- Benefit: Single login, unified media library, station-specific scheduling

**No API = Limited Integration**
- Problem: Can't build custom tools or integrate with existing systems
- Solution: 26+ RESTful JSON API endpoints with WebSocket events; OpenTelemetry tracing; Prometheus metrics
- Benefit: Build custom dashboards, mobile apps, monitoring integrations

---

## Key Differentiators

**Deterministic Smart Blocks**
- Clock-aware, rule-driven programming with predictable results
- Same seed + rules = same playlist (reproducible for testing/validation)
- Separation windows prevent artist/title repeats (configurable minutes)
- Quota enforcement (e.g., max 2 tracks per artist per hour)
- vs. AzuraCast: More flexible rules; deterministic generation
- vs. LibreTime: Better performance; clearer rule syntax

**Built-in Stream Relay (No Icecast)**
- HTTP/ICY stream relay is a first-class feature, not an afterthought
- ICY StreamTitle metadata injected from file metadata and live stream headers
- HLS output for broad client compatibility
- Automatic failover to backup URLs with configurable grace windows
- vs. Icecast-based systems: Fewer moving parts; integrated health monitoring; automatic failover

**Professional DSP Pipeline**
- 12+ DSP node types: Loudness Normalize, AGC, Compressor, Limiter, EQ, Gate, Silence Detector, Ducking, Stereo Enhancer, De-esser, Transient Shaper, Harmonic Exciter
- EBU R128 and ATSC A/85 loudness normalization
- True peak limiting to prevent clipping
- Graph-based (declarative YAML/protobuf), not scripting
- vs. AzuraCast: Professional broadcast-grade audio processing
- vs. Liquidsoap: No scripting DSL; declarative configuration; standard tooling

**Priority-Based Handover**
- 5-tier priority ladder with state machine
- Sub-3-second transitions without underruns or dead air
- Emergency content interrupts immediately (< 500ms)
- DJ handover with configurable crossfade timing
- vs. LibreTime: More reliable; explicit priority handling; better DJ experience

**Modern API-First Design**
- 26+ RESTful JSON API endpoints
- WebSocket events for real-time updates (now-playing, health, schedule changes, priority transitions)
- JWT authentication with 3-tier RBAC (admin, manager, DJ)
- vs. Legacy Systems: Build custom frontends, mobile apps, integrations

**Clean Go Control Plane**
- Go 1.24 with Chi v5, GORM, Zerolog
- Multi-database support (PostgreSQL, MySQL, SQLite)
- Single or multi-instance deployment with Redis leader election
- vs. AzuraCast/LibreTime (PHP/Python): Simpler architecture; easier to extend; maintainable codebase

**Effortless Migration**
- Import AzuraCast/LibreTime backups with single command
- Dry-run preview with diff report
- Per-mount cutover with grace window; keep existing system as fallback
- vs. Manual Migration: Hours to minutes; validated import; zero data loss for standard fields

**Production-Grade Observability**
- OpenTelemetry distributed tracing (API → scheduler → executor → gRPC)
- Prometheus metrics (scheduler, executor, media engine, API, event bus)
- Structured JSON logging (Zerolog) with station_id, request_id correlation
- vs. Legacy Systems: Real visibility into every component; alert on schedule gaps, buffer underruns, priority transitions

**Cloud or On-Prem Flexibility**
- SQLite for single-node (community stations, testing)
- PostgreSQL/MySQL for production multi-station deployments
- Filesystem or S3-compatible object storage
- Docker Compose provided; runs on any Linux (x86_64 and ARM64)
- vs. Cloud-Only: No vendor lock-in; run anywhere

---

## Core Capabilities

### Scheduling & Programming

- 48-hour rolling window (30-second tick keeps schedule current)
- Clock templates with slots (smart blocks, hard items, stopsets)
- Clock simulation (preview before committing)
- Schedule refresh API for manual rebuilds
- Schedule entry updates (change times, metadata, mount assignment)
- Real-time WebSocket events for schedule changes

### Smart Blocks (Intelligent Playlists)

- Rule-based track selection (genre, mood, artist, language, BPM, year, explicit, tags)
- Filter operators: includes, excludes, between, equals
- Quota enforcement: min/max counts per field per block
- Separation windows: artist/title/album/label repeat prevention (configurable minutes)
- Deterministic generation via seeded random (validate playlists before air)
- Dry-run materialize for testing (seed + duration → track list)
- Queries use `analysis_state != 'failed' AND duration > 0` to avoid unplayable items

### Media Management

- Multipart file upload (admin, manager, DJ roles)
- Metadata fields: title, artist, album, genre, mood, label, language, BPM, year, original filename, file modified timestamp
- Tag system for categorization (many-to-many)
- Analysis job queue (loudness, cue points, waveform)
- Analysis states: pending, running, complete, failed
- Storage: filesystem (relative paths in DB, absolute paths to media engine) or S3-compatible object storage

### Audio Processing (Media Engine)

- GStreamer-based, gRPC-controlled (separate process for isolation)
- 12+ DSP node types: Loudness Normalize, AGC, Compressor, Limiter, EQ, Gate, Silence Detector, Ducking, Stereo Enhancer, De-esser, Transient Shaper, Harmonic Exciter
- EBU R128 / ATSC A/85 loudness normalization
- True peak limiting
- Cue-aware crossfades (configurable fade times)
- Telemetry stream: buffer depth, dropouts, LUFS, true peak, CPU

### Stream Relay (Built-in)

- HTTP/ICY relay — no Icecast required
- ICY StreamTitle metadata injection; fallback to icy-name/icy-description headers
- HLS output for broad client compatibility
- Failover URL chains: primary → backup → local programming
- Configurable grace windows and exponential backoff
- Preflight validation before scheduled slot begins
- Now-playing/play history updated with stream metadata

### Live DJ Input

- Authorized live sources: RTP (RFC 3550), SRT, WebRTC (browser-based)
- Priority-based handover (auto-crossfade from automation to live and back)
- DJ connect/disconnect events via WebSocket
- Manager/admin handover triggering via API

### Priority System

- 5-tier ladder: Emergency (0) → Live Override (1) → Live Scheduled (2) → Automation (3) → Fallback (4)
- Emergency interrupts in < 500ms
- Live override fades out current track (configurable fade time)
- Automatic return to previous priority when source ends
- API endpoints for priority source management

### Multi-Station Architecture

- Isolated stations with separate scheduling and executor goroutines
- Multiple mounts per station (different formats/bitrates)
- Station-specific timezone support
- Per-station media libraries and smart blocks

### Multi-Instance Scaling

- Redis-based leader election (only leader runs scheduler)
- CRC32 consistent hashing with 500 virtual nodes for executor distribution
- Redis Pub/Sub or NATS JetStream event bus
- Stateless API instances behind load balancer
- PostgreSQL for persistent state; Redis for ephemeral coordination

### Migration & Import

- AzuraCast backup import (API + CLI)
- LibreTime backup import (API + CLI)
- Dry-run mode with diff preview
- Progress tracking via SSE/WebSocket
- Stations, mounts, media metadata, playlists (converted to Smart Blocks), DJ accounts

### Authentication & Access Control

- JWT-based authentication (15-minute token TTL; refresh endpoint)
- 3-tier RBAC: Admin (full access), Manager (station management), DJ (upload + skip)
- Route-level authorization enforcement
- Bcrypt password hashing

### Analytics & Reporting

- Now-playing tracking (updated with file metadata and ICY stream metadata)
- Spins report (play history grouped by artist/title)
- Play history with timestamps and metadata
- Time-range filtering for reports

### Events & Real-Time

- WebSocket endpoint with event type filtering
- Event types: now_playing, health, schedule.update, dj.connect, dj.disconnect, webstream.failover, priority.change, priority.released
- SSE for lightweight clients
- Redis/NATS pub/sub for inter-service coordination

### Observability

- Prometheus metrics (scheduler, executor, media engine, API, event bus)
- OpenTelemetry distributed tracing (configurable sample rate)
- Structured JSON logging (Zerolog) with correlation fields
- Health check endpoints (`/healthz`, `/api/v1/health`)

---

## Packaging & Deployment

**Two Binaries**
- `grimnirradio` — control plane (API, scheduler, executor, relay, migrations)
- `mediaengine` — GStreamer audio engine (gRPC server)

**Databases**
- PostgreSQL (recommended for production)
- MySQL 8+
- SQLite (development / single node)

**Media Storage**
- Filesystem (simple deployments)
- S3-compatible (distributed/cloud: AWS S3, MinIO, Backblaze B2, Wasabi, DigitalOcean Spaces)

**Platform Support**
- Linux x86_64 and ARM64
- Ubuntu 20.04+, Debian 11+, other modern Linux distributions

**Deployment Options**
- Docker Compose (provided; includes control plane + media engine + postgres + redis)
- systemd services
- Kubernetes (manifests available)

**Configuration**
- Environment variables (`GRIMNIR_*` prefix; `RLM_*` fallback for backward compatibility)
- No embedded scripting; declarative configuration only

---

## Migration Path

### Supported Sources

- AzuraCast (v0.13+)
- LibreTime (v3.0+)

### What Migrates

- Stations, mounts, encoder presets
- Media metadata (title, artist, album, etc.)
- Playlists (converted to Smart Blocks where possible)
- Basic schedules (mapped to clocks + entries)
- DJ accounts (where available)
- Complex rules flagged for manual review

### Migration Approaches

**Backup Import** (recommended starting point)
```bash
grimnirradio import azuracast --backup /path/backup.tar.gz --dry-run
grimnirradio import azuracast --backup /path/backup.tar.gz --apply
# Or via API:
POST /api/v1/migrations/azuracast
```

**Cross-Server Migration** (zero downtime)
- Connect to remote AzuraCast/LibreTime via API
- Sync media incrementally
- Import metadata and schedules
- Use webstream relay to validate on a test mount
- Per-mount final switch

**Same-Server Takeover** (lowest risk)
- Stop source services, snapshot DB
- Import in place
- Validate on staging mount
- Switch ports/proxy when ready

---

## Success Metrics / ROI

**Time Savings**
- Smart Block generation: < 200ms for 15-minute block (vs. 15+ minutes manual)
- Schedule preview: instant simulation
- Migration: AzuraCast/LibreTime import < 5 minutes for typical 1,000-track library (vs. days of manual work)
- Multi-station management: single login vs. multiple dashboards

**Audio Quality**
- Loudness drift < ±1 LU across entire hour (vs. ±5+ LU typical without normalization)
- Zero unexpected volume jumps
- True peak limiting prevents clipping

**Uptime**
- Isolated failure domains: GStreamer crash does not affect control plane or other stations
- Automatic webstream failover and pipeline restart
- Fallback audio loop for dead air prevention

**Live Operations**
- < 3 seconds mean live handover time (vs. 10+ seconds typical)
- Emergency content in < 500ms
- Zero dead air during DJ transitions with crossfade

**Operational**
- Deterministic scheduling: predictable playlists; same seed = same result
- 48-hour lookahead: catch issues before they air
- Real-time schedule updates: fix mistakes without restarts

---

## Competitive Positioning

### vs. LibreTime / AzuraCast

**Advantages:**
- Simpler architecture: Go binaries vs. PHP/Python + multiple services
- Better API: 26+ RESTful JSON endpoints vs. limited/inconsistent
- Deterministic Smart Blocks: predictable generation vs. random-only
- Multi-database: PostgreSQL/MySQL/SQLite vs. single database
- Built-in stream relay: no Icecast dependency
- Priority system: 5-tier ladder vs. fragile manual switching
- Migration tools: one-command import vs. manual
- Production-grade observability: OpenTelemetry + Prometheus built-in

**Trade-offs:**
- Newer project: v1.18.64 vs. years of AzuraCast/LibreTime production use
- Community: growing vs. established communities
- Frontend: API-first (no bundled UI) vs. full web UI in AzuraCast/LibreTime

**Target Audience:** Stations prioritizing API-first design, deterministic scheduling, and maintainable architecture

### vs. Custom Liquidsoap Stacks

**Advantages:**
- No scripting DSL: Declarative configuration (YAML/JSON/protobuf) vs. Liquidsoap scripting language (OCaml-based)
- Built-in scheduling: Smart Blocks with deterministic generation vs. custom scheduling logic
- Multi-station support: native architecture vs. multiple Liquidsoap instances
- Easier to maintain: Go codebase with standard tooling vs. OCaml + Liquidsoap expertise
- Proper API: complete HTTP/gRPC API vs. reverse-engineering Liquidsoap telnet/harbor
- Priority system: 5-tier ladder with state machine vs. custom scripted logic
- No Icecast dependency: built-in relay vs. Icecast configuration and management

**Trade-offs:**
- DSP customization: graph-based GStreamer vs. Liquidsoap's unlimited scripting operators
- Niche audio graph features: standard broadcast DSP vs. highly custom pipelines

**Target Audience:** Stations wanting maintainable, API-driven automation; teams without Liquidsoap expertise; organizations prioritizing long-term maintainability

### vs. Commercial Solutions (PlayIt Live, SAM Broadcaster, etc.)

**Advantages:**
- Open source (AGPL-3.0-or-later): free vs. licensing fees
- API-first: full automation vs. GUI-focused
- Cloud or on-prem: flexible deployment vs. desktop-only or cloud-only
- Modern stack: Go + GStreamer vs. legacy Windows tech
- No vendor lock-in: standard PostgreSQL/MySQL, portable data

**Trade-offs:**
- Support: community vs. paid support contracts
- Features: broadcast automation focus vs. some niche commercial features
- Training materials: growing vs. extensive commercial tutorials

**Target Audience:** Stations prioritizing cost, flexibility, API access, and open-source values

---

## Objections & Responses

### "We already run AzuraCast/LibreTime"

- Use the migration tools: import your backup with dry-run preview, validate before switching
- Migrate one mount at a time; keep existing system as fallback during transition
- Use the webstream relay to test Grimnir on a non-public mount before cutover
- The API-first design means integrations you've built will have a stable target

### "Is Go OK for audio?"

- Go owns the control plane: HTTP API, scheduling, database, business logic (where Go excels)
- GStreamer owns real-time audio: separate process, battle-tested C library used by VLC, professional broadcast tools
- Process separation: Go doesn't do real-time DSP; media engine runs independently with gRPC control
- Right tool for each job: this architecture pattern is proven (same principle as Kubernetes owning control, not container execution)
- Fault isolation: media engine crash doesn't kill control plane; automatic restart

### "We need Icecast for our listeners"

- Grimnir's built-in HTTP stream relay is compatible with standard Icecast clients and listeners
- ICY metadata (ShoutCast/Icecast-style StreamTitle) is fully supported
- HLS output is available for modern clients and CDN delivery
- Eliminating Icecast reduces operational complexity and removes a failure point

### "Will our DJs learn it?"

- Role-based access: DJs get upload and skip permissions only — a simple, focused interface
- The API surface is clean and well-documented
- DJ handover is a single API call or can be triggered automatically by the priority system

### "We need commercial support"

- Community support via GitHub Issues
- AGPL-3.0-or-later: source is available; consultant engagement for setup/training is straightforward
- The clean architecture (two Go binaries, standard PostgreSQL, standard GStreamer) means any competent Go engineer can support it

### "What if the project dies?"

- AGPL-3.0-or-later: fork and maintain if needed
- Two Go binaries and standard PostgreSQL: portable, no exotic dependencies
- Standard gRPC/protobuf interface: swap the media engine if needed
- Database uses standard PostgreSQL/MySQL schema: portable to other tools

---

## Security & Compliance

### Implemented

**Authentication & Access:**
- JWT-based with 15-minute token expiry and refresh endpoint
- Bcrypt password hashing (cost 10)
- 3-tier RBAC (admin, manager, DJ) with route-level enforcement

**Data Protection:**
- SQL injection protection (GORM parameterization)
- No passwords in logs
- Request ID tracking for audit
- Relative paths in database (no absolute paths leaking media root)

**Best Practices:**
- TLS via reverse proxy (nginx/caddy)
- Metrics endpoint localhost-only by default
- Database credentials via environment variables
- gRPC media engine on internal port (9091), not exposed publicly

**Compliance:**
- Play history with timestamps for spin count reporting (BMI/ASCAP/SESAC)
- Structured logging with correlation IDs for audit trails

---

## Buying Path / Next Steps

### Getting Started (Week 1)

1. Deploy via Docker Compose (control plane + media engine + postgres + redis)
2. Create station, mount, upload test media
3. Build Smart Block, create clock, simulate schedule
4. Review API documentation, test endpoints
5. Trigger schedule refresh and verify 48-hour lookahead

### Pilot (Week 2-3)

1. Import 100-500 tracks with metadata
2. Build realistic clocks for daily schedule (music rotations, stopsets, hard items)
3. Test schedule refresh and manual updates
4. Configure DSP graph (loudness target, AGC, limiter)
5. Test live handover and priority system
6. Configure webstream relay if using external sources

### Production Cutover

1. Run migration tools against existing system (dry-run first)
2. Validate on a non-public mount via webstream relay
3. Configure monitoring (Prometheus + alerting, OpenTelemetry)
4. Per-mount cutover during low-traffic window
5. Keep rollback plan to existing system for 1 week

### Multi-Station Rollout

1. Onboard first station completely and validate
2. Add stations incrementally (each is isolated)
3. Scale horizontally: add control plane instances, share PostgreSQL and Redis
4. Centralize media library management
5. Build custom integrations via API

---

## Pricing & Licensing

**License:** AGPL-3.0-or-later (open source; modified network deployments must publish source)

**Cost:** Free (self-hosted)

**Support:** Community support via GitHub Issues

**Infrastructure Costs (estimate for self-hosted):**
- VPS: $20-100/month (depends on station count and listeners)
- PostgreSQL: Included or $10-50/month (managed)
- S3 storage: $5-20/month for 10,000 tracks
- Total: ~$35-170/month for a typical station
- vs. Commercial: $200-500/month for radio automation SaaS

---

## Summary

Grimnir Radio v1.18.64 is a **production-ready** broadcast automation platform built on Go 1.24 and GStreamer. It delivers:

- Professional scheduling with deterministic Smart Blocks and 48-hour rolling automation
- Graph-based DSP (12+ node types) via a GStreamer media engine controlled over gRPC
- 5-tier priority management for emergency, live, scheduled, automation, and fallback sources
- A built-in HTTP stream relay (ICY metadata, HLS, automatic failover) — no Icecast required
- Multi-instance horizontal scaling with Redis leader election
- Migration tools for AzuraCast and LibreTime
- Full OpenTelemetry tracing and Prometheus metrics
- AGPL-3.0-or-later open-source license

**Choose Grimnir Radio if you:**
- Value API-first design and automation
- Want deterministic, predictable scheduling with reproducible results
- Prefer maintainable architecture (Go + gRPC + GStreamer) over Liquidsoap scripting complexity
- Need process isolation and fault tolerance
- Want to eliminate the Icecast dependency
- Plan to build custom integrations or run multiple stations from one control plane
- Are migrating from AzuraCast or LibreTime

---

## Contact & Next Steps

- **Repository:** See project README for repository URL
- **Documentation:** `docs/API_REFERENCE.md`, wiki pages
- **Issues:** GitHub Issues
