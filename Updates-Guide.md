# Updates Guide (System Updates vs. Container Image Updates)

PierWard separates **updating PierWard itself** from **updating the Docker/Podman images of your Stacks**. This guide explains the difference and walks you through both workflows on the **Updates** tab.

---

## 1. What Gets Updated? (System vs. Stacks)

| Update Type | What is updated? | Does it touch your app containers? | Source |
| :--- | :--- | :--- | :--- |
| **PierWard System Updates** | **Hub**, **Proxy-Agents**, and **PierWard Agents** | **No** — only PierWard binaries/containers are updated in order (`Hub → Proxies → Agents`) | GitHub Releases (`WareSkop/PierWard`) |
| **Container Image Updates** | The **Docker/Podman images** inside your **Stacks** (e.g. `nextcloud:29-apache`, `grafana/grafana:latest`) | **Yes** — pulls newer images and redeploys the stack (with optional Pre-Update Backup & Auto-Rollback) | OCI Registries (Docker Hub, GHCR, private registries) |

![Updates View](images/06-updates-view.png)

---

## 2. PierWard System Updates (Hub → Proxy → Agents)

At the top of the **Updates** page (**System Updates** sub-tab), you can manage PierWard's own version:

1. **GitHub Repository URL:** Enter `https://github.com/WareSkop/PierWard` and click **Save & Check**.
2. Click **Check Now** to compare the latest release against your Hub, Proxy-Agents, and Agents.
3. Click **Update Entire Chain (Hub → Proxy → Agents)** (or update individual components):
   - **Step 1:** Hub updates itself and restarts.
   - **Step 2:** Proxy-Agents update via the Hub's `/api/v1/system/release-assets/` relay.
   - **Step 3:** Agents update (through the Proxy-Agent if isolated).

> For full details on container vs. `systemd` self-updates, see [Self-Updates & Chain Updates](Self-Updates-and-Chain-Updates).

---

## 3. Container Image Updates for Your Stacks

Switch to the **Stack Images & Policies** sub-tab and click **+ Add / Edit Policy** to configure automatic or notification-only image updates per Stack:

### Step-by-Step Setup

1. **Stack:** Select the stack you want to monitor (e.g. `nextcloud`).
2. **Update Mode:**
   - `Off (off)`: Do not check this stack.
   - `Notify (notify)`: Check for newer image digests on schedule and show available updates in the UI (recommended to start with).
   - `Automatic (auto)`: Automatically apply updates when a newer image is found.
3. **Image Delivery:**
   - `Agent Pull (agent_pull)`: The Agent checks and pulls images directly from the internet/registry.
   - `Hub Push (hub_push)`: **For air-gapped or proxied hosts.** The Hub checks and pulls the image, then streams it chunked over WSS (and through any Proxy-Agent) into the Agent's Docker/Podman daemon.
4. **Cron Schedule:** How often to check (e.g. `0 4 * * *` for 04:00 daily).
5. **Tag Strategy:**
   - `Same Tag`: Checks if the current tag (e.g. `:latest` or `:29-apache`) has a newer registry digest.
   - `Semver Patch` / `Semver Minor`: Upgrades semantic version tags safely within patch or minor bounds.
6. **Safety Options:**
   - **Pre-update backup:** Automatically runs a backup before applying an update.
   - **Auto-rollback on healthcheck failure:** If containers fail healthchecks within **Healthcheck Timeout (s)** (e.g. `120` seconds), PierWard automatically rolls back to the previous image digests.
   - **Excluded Services:** Comma-separated list of services to skip during automatic updates (e.g. `db, postgres, mariadb, mysql, redis`) so databases are never unexpectedly upgraded.
7. Click **Save Policy**.

### Checking & Applying Updates Manually

- Click **Check All Stacks** to run an immediate `HEAD` digest check across all configured stacks without downloading image layers.
- Under **Configured Update Policies**, you can **Edit** or **Delete** any stack's policy at any time.
- Under **Settings → OCI Registries** (also linked via the **OCI Registries** button), you can store credentials (`age`-encrypted) for private registries like GHCR, Harbor, or Docker Hub.
