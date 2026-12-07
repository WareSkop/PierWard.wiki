# Configuration & Operations

This guide covers day-to-day configuration of every subsystem inside the PierWard Hub Web UI.

---

## 1. Initial Setup
1. Open the Hub URL in your browser (e.g. `https://hub.example.org` or `http://<HUB_IP>:8090`).
2. Create the initial administrator account (passwords are hashed with Argon2id).
3. Go to **Git & Secrets** and click **Generate `age` Key** before storing encrypted `.env` secrets, backup credentials, or OCI registry tokens.

---

## 2. Stacks & Compose Management
- Create stacks from raw `compose.yaml`, the visual wizard, or the built-in `docker run` → Compose converter.
- Assign each stack to any online Agent and optionally bind services to centrally managed IPAM networks.
- PierWard **never rewrites your `compose.yaml`**—IPAM, network, and routing overrides are written to a separate deterministic `compose.pierward.yaml` file.
- Use **Migrate** or **Failover** to move a stack cleanly from one Agent to another using Restic snapshots.

---

## 3. Networking & Centralized IPAM
- Define logical `bridge`, `macvlan`, and `ipvlan` networks with CIDR subnets, gateways, IP ranges, and VLAN IDs.
- Bind each network to the real host NIC on each Agent (e.g., `eth0`, `enp3s0`).
- Allocate collision-free static IPv4 addresses (and optional MAC addresses) per stack service.

---

## 4. Backups, Database Hooks & Alerts
- Configure **Backup Targets** (`rest`, `sftp`, `smb`, `nfs`, `local`). For mounted shares (`smb`/`nfs`/`local`), enable **Require Mountpoint** + a marker file so PierWard never backs up into an unmounted directory.
- Attach **Backup Policies** to stacks with cron schedules and GFS retention (`keep_daily`, `keep_weekly`, `keep_monthly`, `prune`).
- Configure per-service strategies (`dump` for Postgres/MariaDB/MySQL/SQLite/Mongo/Redis, `stop` for cold backups, or `none`).
- Add **Notification Channels** (`webhook`, `ntfy`, `discord`) for backup failures, healthcheck rollbacks, and offline alerts.

---

## 5. Image Updates, OCI Registries & Hub-Push
- Set per-stack **Update Policies** (`off`, `notify`, `auto`) with `same_tag`, `semver_patch`, or `semver_minor` strategies, optional pre-update Restic backup, and automatic healthcheck rollback.
- Choose **Image Delivery**:
  - `agent_pull`: The Agent checks and pulls directly from upstream registries.
  - `hub_push`: Ideal for air-gapped or proxied Agents—the Hub checks digests, pulls images, and streams them chunked over the WSS/Proxy tunnel into Docker/Podman.
- Add private **OCI Registries** (`age`-encrypted credentials) and test connectivity directly from the Hub.

---

## 6. Logs, Metrics, Prometheus & OTLP
- Stream **live container logs** over WebSocket or query historical `.log.zst` archives by Agent, Stack, Container, Stream, and time range (plus raw download).
- Inspect real-time **Host & Container Metrics** (CPU, Load, Memory, Disk, Network RX/TX, Block I/O, PIDs) with raw 24h and 5-minute rollup views.
- Enable `--prometheus` (`GET /metrics`) or `--otlp-logs-url` / `--otlp-metrics-url` on the Hub to export telemetry to Prometheus, Grafana Alloy, or OpenTelemetry collectors.

---

## 7. GitOps Sync, `age` Secrets & 1-Key Disaster Recovery
- Connect any Git repository (`none`, HTTPS PAT, or SSH key) and enable **Auto-Push** so every stack, network, and policy change is committed automatically.
- Secrets (`.env`, backup passwords, registry tokens) are encrypted with your `age` public key before hitting SQLite or Git.
- Keep a backup of your `age` private key (`AGE-SECRET-KEY-...`). On a fresh Hub, a single **Recover from Git** operation restores all stacks, networks, agents, and encrypted secrets.
