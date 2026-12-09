# PierWard Wiki

**PierWard** is a lightweight, self-hosted management platform for **Docker** and **Podman Compose** stacks. It separates a central **Control Plane (Hub)** from lightweight **Host Agents** and optional **Proxy-Agent** relays for isolated or air-gapped networks—with **outbound-only WebSocket connections**, **GitOps versioning + `age`-encrypted secrets**, **database-consistent Restic backups**, **centralized IPAM**, **compressed logs & metrics**, and **1-click `Hub → Proxy → Agents` chain self-updates**.

---
<img width="1530" height="819" alt="image" src="https://github.com/user-attachments/assets/51c64779-b965-47ad-af2d-5e754e4ff2fb" />

---
## System Architecture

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

    AgentA -->|"restic (SFTP / REST / Mount)"| BackupStore[("Backup Storage")]
    AgentB -->|"restic (SFTP / REST / Mount)"| BackupStore
    AgentC -->|"restic"| BackupStore
```

---

## Key Capabilities

- **Outbound-Only Hub & Agent Topology:** Agents and Proxy-Agents open outbound `wss://` connections to the Hub. Zero inbound firewall ports are needed on container hosts or remote sites.
- **Docker & Podman (Rootful & Rootless):** Unified runtime adapter supporting `docker compose`, `podman compose`, and streaming offline `.tar` / `.tar.gz` / `.tar.zst` image uploads.
- **Proxy-Agent & Air-Gapped Support:** Static binary (`linux/amd64`, `linux/arm64`, `windows/amd64`, `darwin/arm64`) that relays agent RPCs and tunnels read-only `/v2/` OCI pulls and release-asset downloads over its outbound WSS tunnel—with no Docker daemon or internet access required on the proxy host.
- **GitOps & 1-Key Disaster Recovery:** Stack `compose.yaml` files, network definitions, and `age`-encrypted `.env.age` secrets are synced to Git. One `age` private key restores the entire platform.
- **Database-Consistent Backups:** Restic backups with mandatory mountpoint verification, native database dump hooks (`pg_dump`, `mariadb-dump`/`mysqldump`, `sqlite3`, `mongodump`, `redis-cli`), and GFS pruning.
- **1-Click Chain Self-Updates:** Configure only your GitHub repository URL in the Hub to check releases and update **Hub → Proxies → Agents** in order, with automatic rollback on failure.

---

## Documentation Guide

| Topic | Description |
| :--- | :--- |
| **[Architecture & Data Model](Architecture)** | Component responsibilities, Proxy-Agent tunneling, SQLite schema, security & failover |
| **[Hub Installation (Linux)](Hub-Installation-Linux)** | Native `systemd` binary (recommended for 1-click self-updates), Docker Compose, Standalone mode, CLI/Env reference |
| **[Hub Installation (Windows)](Hub-Installation-Windows)** | Windows Setup Installer (`pierward-hub-setup-windows-amd64.exe`), silent install, manual Windows Service (`PierWardHub`) |
| **[Proxy-Agent Installation](Proxy-Agent-Installation)** | Linux `systemd` & Windows Setup/Service installation for DMZs and air-gapped subnets |
| **[Agent Installation](Agent-Installation)** | Docker/Podman container (recommended), air-gapped proxy bootstrap, and native Linux `systemd` / Rootless Podman |
| **[Configuration & Operations](Configuration-and-Operations)** | Configuring Stacks, IPAM Networks, Backups, OCI Registries, Observability, and GitOps/`age` Secrets |
| **[Self-Updates & Chain Updates](Self-Updates-and-Chain-Updates)** | GitHub Release integration, Variant A container self-update, binary atomic swap, and GitHub Actions workflow |
