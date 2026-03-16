# NATS JetStream

Docker Compose setup for running a [NATS](https://nats.io/) server with [JetStream](https://docs.nats.io/nats-concepts/jetstream) enabled.

## Quick Start

```bash
docker compose up -d
```

This starts a NATS server with:

- **Port 4222** — client connections
- **Port 8222** — HTTP monitoring endpoint
- **JetStream** enabled with persistent storage via a named volume

## Verify

Check the server is running:

```bash
curl http://localhost:8222/healthz
```

Check JetStream is enabled:

```bash
curl http://localhost:8222/jsz
```

## Monitoring

The NATS server exposes a monitoring endpoint on port 8222. You can query it directly for server stats:

| Endpoint | Description |
|----------|-------------|
| `/varz` | General server info |
| `/connz` | Connection details |
| `/routez` | Route info |
| `/subsz` | Subscription stats |
| `/jsz` | JetStream info |

For more advanced monitoring, consider the following options:

- **[Prometheus NATS Exporter](https://github.com/nats-io/prometheus-nats-exporter) + [Grafana](https://grafana.com/grafana/dashboards/2279-nats-servers/)** — the standard production setup for metrics history and alerting
- **[NATS Dashboard](https://github.com/mdawar/nats-dashboard)** — a zero-backend static web app you can point at the monitoring port (try it at [natsdashboard.com](https://natsdashboard.com))
- **[Qaze](https://qaze.app/)** — a desktop GUI for full JetStream and KV management, stream CRUD, and microservice metrics
- **[NATS CLI](https://github.com/nats-io/natscli)** — the official CLI for managing streams, consumers, and inspecting server state (`nats server info`, `nats stream ls`, etc.)
