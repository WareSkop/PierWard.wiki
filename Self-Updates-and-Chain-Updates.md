# Self-Updates & Chain Updates (`Hub → Proxy → Agents`)

PierWard includes an end-to-end release update orchestrator. By configuring **only your GitHub repository URL** in the Hub, the Hub detects new releases for **itself**, all **Proxy-Agents**, and all **Agents**, and updates the entire chain in strict order with automatic recovery.

---

## 1. Setup in the Hub

1. Open the Hub Web UI and go to **Updates**.
2. In **PierWard System-Updates (Hub, Proxy & Agents)**, enter only your repository URL:
   ```text
   https://github.com/WareSkop/PierWard
   ```
   *(Alternatively, pre-seed it via `--release-repo` / `PIERWARD_RELEASE_REPO`.)*
3. Click **Save & Check** (*Speichern & Prüfen*).

From the repository URL alone, the Hub automatically derives:
- GitHub Releases API endpoint (`/repos/<owner>/<repo>/releases/latest`)
- `checksums.txt` (SHA-256 verification for all binaries)
- GHCR container image references (`ghcr.io/<owner>/pierward-hub:<version>` and `pierward-agent:<version>`).

---

## 2. Chain Update Flow (`Hub → Proxy → Agents`)

```mermaid
sequenceDiagram
    participant Admin as "Admin / Web UI"
    participant Hub as "PierWard Hub"
    participant DB as "SQLite (system_update_jobs)"
    participant Proxy as "Proxy-Agent"
    participant Agent as "Container / Binary Agent"

    Admin->>Hub: Apply Chain Update
    Hub->>DB: Persist Job (phase: hub)
    Hub->>Hub: Verify SHA-256 & Swap Binary
    Hub->>Hub: Restart via systemd / Windows SCM
    Hub->>DB: Resume Active Job on Startup
    Hub->>Proxy: Wait for Reconnect, then agent.self_update
    Proxy->>Hub: Download Binary via /api/v1/system/release-assets/
    Proxy->>Proxy: Verify SHA-256, Swap Binary & Restart
    Hub->>Agent: Wait for Proxy + Agent Reconnect
    alt Container Agent
        Note over Hub,Agent: Hub-Push image if behind Proxy, then Variant A One-Shot Helper (--volumes-from)
    else Binary Agent
        Agent->>Hub: Download Binary (directly or via Proxy tunnel)
        Agent->>Agent: Verify SHA-256, Swap Binary & Restart
    end
    Hub->>DB: Mark Job Completed
```

### Why This Order Matters
1. **Hub updates first:** The job state is persisted in SQLite *before* the Hub restarts (`systemd` `Restart=always` or Windows `PierWardHub` Service). As soon as the new Hub boots, it marks the Hub step `updated`, waits for downstream Proxies/Agents to reconnect, and continues automatically.
2. **Proxies update second:** Proxies receive `agent.self_update` directly over their existing outbound WSS connection, download their platform binary from `/api/v1/system/release-assets/{name}` (authenticated with their Proxy token), verify SHA-256, swap atomically, and restart (`systemd` or `PierWardProxy`).
3. **Agents update last:**
   - **Container Agents (Variant A):** If behind a Proxy, the Hub first pushes the new `pierward-agent` image through the Proxy tunnel (`skip_pull: true`). The Agent then launches the new image as a temporary `--rm` helper container (`--volumes-from <agent-cid>`), renames the old container to `-rollback`, starts the replacement, and removes `-rollback` once `agent-ready.json` confirms Hub reconnect—otherwise it automatically rolls back.
   - **Binary Agents:** Download the verified binary from the Hub (directly or tunneled through their Proxy-Agent), swap atomically, and restart.

---

## 3. GitHub Actions Release Workflow

Every tag push (`git tag vX.Y.Z && git push origin vX.Y.Z`) triggers [.github/workflows/release.yml](https://github.com/WareSkop/PierWard/blob/main/.github/workflows/release.yml):

- **Static Cross-Platform Binaries (`CGO_ENABLED=0`):**
  - `pierward-hub-linux-amd64`, `pierward-hub-linux-arm64`, `pierward-hub-windows-amd64.exe`
  - `pierward-agent-linux-amd64`, `pierward-agent-linux-arm64`
  - `pierward-proxy-linux-amd64`, `pierward-proxy-linux-arm64`, `pierward-proxy-windows-amd64.exe`, `pierward-proxy-darwin-arm64`
  - `checksums.txt` (SHA-256)
- **Windows Inno Setup Installers:**
  - `pierward-hub-setup-windows-amd64.exe`
  - `pierward-proxy-setup-windows-amd64.exe`
- **Multi-Arch Container Images (`linux/amd64`, `linux/arm64`):**
  - `ghcr.io/<owner>/pierward-hub:<version>` & `:latest`
  - `ghcr.io/<owner>/pierward-agent:<version>` & `:latest`
