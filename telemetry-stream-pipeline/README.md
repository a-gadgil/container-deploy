# Event-Driven Telemetry & Anomaly Detection Pipeline (Containerized)

Asynchronous 6-container telemetry ingestion and anomaly alerting stack packaged with hardened multi-stage images (`distroless/static:nonroot` for Go, `python:3.12-slim` nonroot for the headless worker, `node:22-bookworm-slim` nonroot for Fastify), read-only root filesystems, dropped Linux capabilities, and segmented Docker networks.

## Architecture & Network Segmentation

| Tier | Container | Image | Network(s) | Hardening |
| :--- | :--- | :--- | :--- | :--- |
| Tier 1 (Edge) | `telemetry-caddy` | `caddy:2-alpine` | `frontend` (`0.0.0.0:80`) | `read_only`, `cap_drop ALL` + `NET_BIND_SERVICE`, `1MB` max body |
| Tier 2A (Ingestion) | `telemetry-go-ingest` | `telemetry-go-ingest:1.0.0` | `frontend`, `backend` | `distroless/static:nonroot`, `read_only`, `cap_drop ALL` |
| Tier 2B (Worker) | `telemetry-python-worker` | `telemetry-python-worker:1.0.0` | `backend` (isolated, 0 ports) | `python:3.12-slim` nonroot (`10001`), `read_only`, `cap_drop ALL` |
| Tier 2C (Query API) | `telemetry-node-api` | `telemetry-node-api:1.0.0` | `frontend`, `backend` | `node:22-slim` nonroot (`1000`), `read_only`, `cap_drop ALL` |
| Tier 3A (Record Store) | `telemetry-postgres` | `postgres:16-bookworm` | `backend` (`internal`) | Isolated internal bridge, auto-init schema + seed |
| Tier 3B (Broker) | `telemetry-redis` | `redis:7-bookworm` | `backend` (`internal`) | Isolated internal bridge, AOF persistence |

## Quick Start

1. Copy environment template and launch the pipeline:
   `cp .env.example .env && docker compose up -d --build`
2. Tear down (preserving volumes):
   `docker compose down`
