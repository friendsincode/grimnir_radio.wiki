# Grimnir Radio Wiki

Welcome to the Grimnir Radio documentation. Grimnir Radio is a modern, production-ready broadcast automation system built in Go with multi-instance scaling, comprehensive observability, and flexible deployment options.

## 🚀 Quick Links

- **[Getting Started](Getting-Started)** - Install and run Grimnir Radio in minutes
- **[Installation Guide](Installation)** - Docker, Nix, and source installation
- **[Architecture Overview](Architecture)** - System design and components
- **[API Reference](API-Reference)** - Complete REST API documentation
- **[Configuration Guide](Configuration)** - Configure Grimnir Radio
- **[Production Deployment](Production-Deployment)** - Deploy to production
- **[Migration Guide](Migration-Guide)** - Migrate from AzuraCast/LibreTime

## 📋 Features

### Core Features
- **Smart Blocks** - Rule-based playlist generation with criteria filtering and artist separation
- **Clock Scheduling** - Hour templates with slot-based repeating patterns
- **Live Broadcasting** - DJ handover with priority system and graceful fallback
- **Webstream Relay** - Built-in HTTP stream relay with ICY metadata, HLS support, and automatic failover
- **Multi-Mount Support** - Multiple output streams per station
- **Media Management** - Local filesystem or S3-compatible storage

### Enterprise Features
- **Multi-Instance Scaling** - Horizontal scaling with Redis/NATS
- **Leader Election** - Automatic leader election for scheduler
- **Health Monitoring** - Prometheus metrics and OpenTelemetry tracing
- **Event Bus** - Distributed events with Redis or NATS JetStream
- **5-Tier Priority System** - Emergency, Live Override, Live Scheduled, Automation, Fallback

## 🏗️ Architecture

Grimnir Radio uses a two-binary architecture. The control plane handles scheduling, the REST API, and stream relay. The media engine handles all audio processing via GStreamer and exposes its own HTTP stream output.

```
┌─────────────────┐     ┌──────────────────────────────┐
│  Control Plane  │────▶│        Media Engine          │
│   (REST API)    │gRPC │  (GStreamer + HTTP output)   │
│  Webstream Relay│     └──────────────────────────────┘
└─────────────────┘
         │
         ├──────────────┐
         ▼              ▼
    ┌────────┐    ┌──────────┐
    │  RDBMS │    │  Redis   │
    └────────┘    └──────────┘
```

- **Control Plane** (`cmd/grimnirradio`): Go HTTP API, scheduler, executor, authentication, webstream relay
- **Media Engine** (`cmd/mediaengine`): GStreamer-based audio processing with built-in HTTP stream output; controlled via gRPC
- **Storage**: PostgreSQL/MySQL/SQLite for metadata, filesystem/S3 for media files
- **Event Bus**: Redis or NATS for multi-instance coordination

The media engine provides its own HTTP stream output directly — there is no Icecast dependency. The control plane's webstream relay can additionally proxy and rebroadcast external streams with automatic failover, ICY metadata forwarding, and HLS support.

## 📚 Documentation Sections

### Getting Started
- [Quick Start Guide](Getting-Started)
- [Docker Quick Start](Docker-Quick-Start)
- [Installation Methods](Installation)
- [Development Environment](Development)

### Core Concepts
- [Architecture Overview](Architecture)
- [Scheduling Guide](Scheduling-Guide)
- [Smart Blocks](Smart-Blocks)
- [Clock Scheduling](Clock-Scheduling)
- [Priority System](Priority-System)
- [Live Broadcasting](Live-Broadcasting)

### Administration
- [Configuration Reference](Configuration)
- [Production Deployment](Production-Deployment)
- [Docker Deployment](Docker-Deployment)
- [Multi-Instance Setup](Multi-Instance)
- [Monitoring & Observability](Observability)
- [Database Optimization](Database-Optimization)

### Integration
- [API Reference](API-Reference)
- [WebSocket Events](WebSocket-Events)
- [Migration Guide](Migration-Guide)
- [Output Encoding](Output-Encoding)
- [Telemetry Streaming](Telemetry-Streaming)

### Operations
- [Troubleshooting](Troubleshooting)
- [Alerting](Alerting)
- [Crossfade Implementation](Crossfade-Implementation)

### Reference
- [Engineering Spec](Engineering-Spec)
- [GStreamer Process Management](GStreamer-Process-Management)
- [CHANGELOG](CHANGELOG)
- [Roadmap](Roadmap)

## 🤝 Community

- **GitHub**: [friendsincode/grimnir_radio](https://github.com/friendsincode/grimnir_radio)
- **Issues**: [Report bugs or request features](https://github.com/friendsincode/grimnir_radio/issues)
- **License**: AGPL-3.0-or-later

## 📝 Version Information

- **Current Version**: 1.18.64
- **Latest Update**: 2026-03-02
- **Status**: Production Ready ✅
- **OpenAPI Spec**: [api/openapi.yaml](https://github.com/friendsincode/grimnir_radio/blob/main/api/openapi.yaml)
- **Python Client**: [grimnir_client.py](https://github.com/friendsincode/grimnir_radio/blob/main/docs/api/examples/python/grimnir_client.py)

See [CHANGELOG](CHANGELOG) for version history and [Roadmap](Roadmap) for upcoming features.

## 🛠️ Technology Stack

- **Language**: Go 1.24+
- **Media Processing**: GStreamer 1.0 (built-in HTTP stream output, no Icecast required)
- **Database**: PostgreSQL 12+ (or MySQL 8+, SQLite 3.35+)
- **Event Bus**: Redis 6+ or NATS 2.9+
- **Object Storage**: S3-compatible (AWS S3, MinIO, Spaces, B2)
- **Stream Relay**: Built-in ICY + HLS support with auto-detection (added HLS metadata polling in v1.18.62)
- **Observability**: Prometheus, OpenTelemetry

## 📖 Additional Resources

- [API Reference](API-Reference) - Complete REST API documentation
- [Engineering Spec](Engineering-Spec) - Detailed technical specification
- [Sales Spec](Sales-Spec) - Feature comparison and positioning
- [CHANGELOG](CHANGELOG) - Version history and release notes
