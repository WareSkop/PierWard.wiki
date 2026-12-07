# Architecture & Data Model

PierWard cleanly separates the **Control Plane (Hub)** from the **Data Plane (Agents)**, with an optional **Proxy-Agent** relay layer for segmented or air-gapped networks.

---

## 1. System Topology

```mermaid
flowchart LR
    Browser["Browser / Admin"] -->|"HTTPS + WSS"| Hub["PierWard Hub (Go + Embedded Svelte 5 UI)"]
    Hub -->|"SQLite (WAL)"| DB[("pierward.db")]
    Hub -->|"zstd Logfiles"| Logs[("data/logs/")]
    Hub -->|"Git + age Secrets"| GitRepo[("Git Repository")]
    Hub -.->|"Optional: /metrics / OTLP"| ExtObs["Prometheus / Grafana / Alloy"]

    AgentA["Agent A (Docker)"] -->|"Outbound WSS"| Hub
    AgentB["Agent B (Podman Rootless)"] -->|"Outbound WSS"| Hub

    subgraph IsolatedNet["Isolated / Air-Gapped Network"]
        AgentC["Agent C (Docker)"]
        AgentD["Agent D (Podman)"]
    end

    AgentC -->|"Outbound WSS + /v2/ Pull"| Proxy["Proxy-Agent (Relay)"]
    AgentD -->|"Outbound WSS + /v2/ Pull"| Proxy
    Proxy -->|"Multiplexed WSS"| Hub

    AgentA -->|"restic (SFTP / REST / Mount)"| BackupStore[("Network Storage / Restic Repo")]
    AgentB -->|"restic (SFTP / REST / Mount)"| BackupStore
    AgentC -->|"restic"| BackupStore
```

### Key Design Decisions
1. **Outbound-Only Connections:** Every Agent and Proxy-Agent initiates an outbound `wss://` connection to the Hub. Container hosts never need inbound firewall rules.
2. **Envelope Multiplexing:** All control RPCs, log streams, image chunk uploads, and HTTP tunnels use a unified `Envelope` framing protocol (`source_id`, `target_id`, `correlation_id`, `stream_id`, `hop_count`).
3. **Direct Backup Path:** Restic backup data flows directly from the Agent to the configured storage target (`rest`, `sftp`, `smb`, `nfs`, `local`), avoiding Hub bandwidth bottlenecks.

---

## 2. Components

### 2.1 Hub (`cmd/hub`)
- **HTTP/WSS Server & Embedded UI:** Serves the compiled Svelte 5 frontend (`go:embed`) and exposes `/api/v1/*` REST/WebSocket endpoints plus the read-only `/v2/` OCI pull-through registry proxy.
- **Agent Manager & Router:** Tracks connected Agents and Proxy-Agents, bridges proxied Agents over internal pipe transports, and routes RPCs by `target_id`.
- **SQLite State Store (`modernc.org/sqlite`):** Pure-Go SQLite in WAL mode (`PRAGMA journal_mode=WAL; PRAGMA foreign_keys=ON;`) with zero CGO dependencies.
- **Schedulers:** Runs cron-scheduled backups, Restic maintenance (`check`/`prune`), image digest checks, and periodic GitHub Release checks.
- **Git & `age` Secret Engine:** Commits stack definitions and encrypted `.env.age` files to Git and decrypts secrets in memory only when dispatching runtime operations.
- **Chain Update Orchestrator:** Persists update jobs in SQLite and executes **Hub → Proxies → Agents** updates across Hub restarts.

### 2.2 Agent (`cmd/agent`)
- **Persistent WSS Client:** Connects outbound to the Hub or a Proxy-Agent with exponential backoff + jitter and buffers telemetry in a bounded in-memory ring buffer during disconnects.
- **Runtime Adapter:** Wraps Docker and Podman sockets (Rootful and Rootless) as well as `docker compose` / `podman compose`, plus streaming `POST /images/load` archive imports.
- **Backup & DB Hook Runner:** Performs mandatory `/proc/self/mountinfo` checks, runs native database dumps (`pg_dump`, `mariadb-dump`, `mysqldump`, `sqlite3`, `mongodump`, `redis-cli`), and executes `restic`.
- **Self-Updater:** Supports **Variant A** ephemeral one-shot container replacement (`--volumes-from` + automatic rollback) as well as atomic binary replacement.

### 2.3 Proxy-Agent (`cmd/proxy`)
- Accepts outbound `wss://` connections from isolated Agents and relays `Envelope` frames to the Hub over a single multiplexed outbound `wss://` connection.
- Tunnels read-only `GET`/`HEAD` requests for `/v2/` (OCI pull-through registry) and `/api/v1/system/release-assets/` (binary self-updates) over its existing Hub WebSocket—requiring **no Docker daemon** and **no internet access** on the proxy host.
- Supports native self-update via `agent.self_update` RPC (`systemd` or Windows Service `PierWardProxy`).

```mermaid
sequenceDiagram
    participant DockerHost as "Isolated Docker Host"
    participant Proxy as "Proxy-Agent (:8443)"
    participant Hub as "PierWard Hub"
    participant Upstream as "GHCR / Upstream Registry"

    DockerHost->>Proxy: GET /v2/pierward-agent/manifests/latest
    Proxy->>Hub: Envelope (proxy.http.request, stream_id)
    Hub->>Upstream: Fetch manifest / blob
    Upstream-->>Hub: Stream response
    Hub-->>Proxy: Envelope (proxy.http.head + proxy.http.chunk + proxy.http.end)
    Proxy-->>DockerHost: HTTP 200 OCI manifest / layer stream
```

### 2.4 Standalone Mode (`--standalone`)
When started with `--standalone` (`PIERWARD_STANDALONE=true`), the Hub launches an embedded local Agent inside the same process over an in-memory `PipePair` transport. External Agents can still connect simultaneously.

---

## 3. SQLite Data Model

| Table | Purpose |
| :--- | :--- |
| `users`, `sessions` | Admin accounts (Argon2id password hashes) and signed session tokens |
| `agents`, `enrollment_tokens` | Registered Agents & Proxies (`os`, `arch`, `runtime_type`, `proxy_agent_id`, `capabilities_json`) and one-time 24h enrollment tokens |
| `stacks`, `stack_deployments` | Host-independent `compose.yaml`, `age`-encrypted `.env`, and current agent deployment mapping |
| `networks`, `ip_allocations` | Logical `bridge` / `macvlan` / `ipvlan` networks and collision-free IPAM allocations |
| `git_config` | Git remote URL, branch, encrypted credentials, sync status, and conflict tracking |
| `backup_targets`, `backup_policies`, `backup_runs` | Restic repositories, GFS schedules, DB hook overrides, and snapshot history |
| `notification_channels` | Alerting endpoints (`webhook`, `ntfy`, `discord`) |
| `update_policies`, `update_events`, `registries` | Per-stack image update rules (`agent_pull` / `hub_push`), digest history, and encrypted OCI credentials |
| `system_update_config`, `system_update_jobs` | GitHub repository URL, cached latest release metadata, and persistent `Hub → Proxy → Agents` update jobs |
| `metric_samples_raw`, `metric_samples_rollup`, `log_retention_policies` | Host/container telemetry samples, 5-minute rollups, and `.log.zst` retention policies |
| `audit_events` | Security audit trail of administrative actions |

---

## 4. Security Architecture

- **Transport:** TLS 1.3 / HTTPS and `wss://` via reverse proxy (or direct TLS on Proxy-Agent).
- **Authentication:** One-time 24h enrollment tokens are exchanged during initial `agent.hello` / `agent.welcome` for a persistent per-agent bearer token stored with `0600` permissions (`agent-state.json`).
- **Encryption at Rest:** Stack `.env` variables, backup credentials, notification secrets, Git credentials, and OCI registry tokens are encrypted with `filippo.io/age` before being stored in SQLite or pushed to Git.
- **No Plaintext Secrets in Git:** A pre-commit guard blocks accidental commits of unencrypted `.env` files or private keys.
