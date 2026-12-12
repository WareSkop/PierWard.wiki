# PierWard Wiki

**PierWard** is a lightweight, self-hosted management platform for **Docker** and **Podman Compose** stacks. It separates a central **Control Plane (Hub)** from lightweight **Host Agents** and optional **Proxy-Agent** relays for isolated or air-gapped networks—with **outbound-only WebSocket connections**, **GitOps versioning + `age`-encrypted secrets**, **zero-config Hub `.tar.zst` & database-consistent Restic backups**, **centralized IPAM**, **compressed logs & metrics**, and **1-click `Hub → Proxy → Agents` chain self-updates**.

---

![PierWard Infrastructure Overview](images/00-dashboard-topology.png)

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

    AgentA -->|"Hub Pull (.tar.zst) or restic"| BackupStore[("Hub / Backup Storage")]
    AgentB -->|"Hub Pull (.tar.zst) or restic"| BackupStore
    AgentC -->|"Hub Pull via Proxy or restic"| BackupStore
```

---

## Key Capabilities

- **Outbound-Only Hub & Agent Topology:** Agents and Proxy-Agents open outbound `wss://` connections to the Hub. Zero inbound firewall ports are needed on container hosts or remote sites.
- **Infrastructure Topology Dashboard:** Live overview of `Hub → Proxy-Agents → Runtime Agents → Stacks` (Node Graph & Compact Matrix), KPI health cards, Attention Required action center, and a live Node Inspector.
- **Collapsible Sidebar, `Ctrl+K` Quick Jump & Dark/Light Themes:** Grouped navigation sidebar, instant `Ctrl+K` command palette to jump to any page, agent, or stack, and a persistent Dark/Light theme toggle.
- **Unified Settings Hub:** Consolidated **Settings** area for **Git & Secrets**, **OCI Registries**, and **Notifications**.
- **Zero-Config Hub Backups (`.tar.zst` over WSS) & Restic:** Pull complete stack directories, mounted host paths, DB dumps, and named volumes directly onto the Hub (direct or via Proxy-Agent) with no Agent-side SMB/FTP/restic setup—or use Restic targets (`rest`, `sftp`, `smb`, `nfs`, `local`).
- **Docker & Podman (Rootful & Rootless):** Unified runtime adapter supporting `docker compose`, `podman compose`, and streaming offline `.tar` / `.tar.gz` / `.tar.zst` image uploads.
- **Proxy-Agent & Air-Gapped Support:** Static binary (`linux/amd64`, `linux/arm64`, `windows/amd64`, `darwin/arm64`) that relays agent RPCs, Hub-pull backups, and `/v2/` OCI pulls over its outbound WSS tunnel.
- **GitOps & 1-Key Disaster Recovery:** Stack `compose.yaml` files, network definitions, and `age`-encrypted `.env.age` secrets are synced to Git. One `age` private key restores the entire platform.
- **1-Click Chain Self-Updates & Image Updates:** Update PierWard itself (`Hub → Proxies → Agents`) or automate container image updates per stack with pre-update backups and automatic healthcheck rollbacks.

---

## Beginner Guides & Documentation

| Topic | Description |
| :--- | :--- |
| **[Web UI & Agents Guide](UI-and-Agents-Guide)** | Topology Dashboard, collapsible sidebar, Dark/Light themes, Stacks, Agents, and Volumes + File Editor |
| **[Backups & Restore Guide](Backups-and-Restore-Guide)** | What gets backed up, Zero-Config Hub `.tar.zst` backups vs. Restic, Policies (Create/Edit/Delete), and Restore |
| **[Updates Guide (System & Images)](Updates-Guide)** | PierWard System Updates vs. Container Image Updates, `agent_pull` vs. `hub_push`, Pre-Update Backups & Rollback |
| **[Git Sync & `age` Secrets Guide](Git-Sync-and-Secrets-Guide)** | What is stored in Git, creating & backing up your `age` key, encrypting `.env`, and 1-Key Recovery |
| **[Architecture & Data Model](Architecture)** | Component responsibilities, Proxy-Agent tunneling, SQLite schema, security & failover |
| **[Hub Installation (Linux)](Hub-Installation-Linux)** | Native `systemd` binary (recommended for 1-click self-updates), Docker Compose, Standalone mode, CLI/Env reference |
| **[Hub Installation (Windows)](Hub-Installation-Windows)** | Windows Setup Installer (`pierward-hub-setup-windows-amd64.exe`), silent install, manual Windows Service (`PierWardHub`) |
| **[Proxy-Agent Installation](Proxy-Agent-Installation)** | Linux `systemd` & Windows Setup/Service installation for DMZs and air-gapped subnets |
| **[Agent Installation](Agent-Installation)** | Docker/Podman container (recommended), air-gapped proxy bootstrap, and native Linux `systemd` / Rootless Podman |
| **[Configuration & Operations](Configuration-and-Operations)** | Quick reference for all subsystems in the PierWard Hub Web UI |
| **[Self-Updates & Chain Updates](Self-Updates-and-Chain-Updates)** | Deep dive into GitHub Release integration, container/binary self-updates, and CI/CD |
