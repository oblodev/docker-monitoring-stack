# Docker Monitoring Stack

A complete server monitoring setup using Docker Compose — Prometheus, Grafana, and Node Exporter in three containers, one command.

## Quick Start

```bash
git clone https://github.com/oblodev/docker-monitoring-stack.git
cd docker-monitoring-stack
docker compose up -d
```

Then open:
- **Grafana**: http://localhost:3001 (admin / admin)
- **Prometheus**: http://localhost:9091

## Architecture

```
Node Exporter (:9101) → Prometheus (:9091) → Grafana (:3001)
```

All containers communicate through a Docker bridge network using service names.

## What's Inside

- **Node Exporter** — collects host metrics (CPU, RAM, disk, network)
- **Prometheus** — scrapes metrics every 15 seconds, stores time-series data
- **Grafana** — dashboard visualization (import Dashboard ID `1860` for full view)

## Files

- `docker-compose.yml` — defines all three services, volumes, and ports
- `prometheus.yml` — Prometheus scrape configuration

## Skills Demonstrated

- Docker & Docker Compose
- Container networking (service discovery by name)
- Persistent storage with Docker volumes
- Monitoring stack deployment
- Infrastructure as Code

## Related

See also: [linux-monitoring-stack](https://github.com/oblodev/linux-monitoring-stack) — the same stack installed manually on bare metal, demonstrating Linux administration skills (systemd, UFW, Fail2Ban, SSH hardening).


## Author

Dawid Kostka — aspiring Linux System Administrator / DevOps Engineer based in Vienna, Austria.
