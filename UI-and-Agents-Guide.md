# Web UI & Agents Guide

This guide gives beginners a visual tour of the PierWard Web UI, explains how to navigate using the sidebar and `Ctrl+K` Quick Jump, and shows how to manage the Topology Dashboard, Stacks, Agents, and Volumes.

---

## 1. Navigation, Themes & Quick Jump

PierWard uses a **collapsible left sidebar** organized into logical groups (**Overview**, **Workloads**, **Infrastructure**, **Operations**, **System**):
- **Dark / Light Theme:** Switch between Dark Mode and Light Mode anytime using the theme toggle in the sidebar footer or topbar (your choice is saved in the browser).
- **Quick Jump (`Ctrl+K` / `Cmd+K`):** Press `Ctrl+K` anywhere in the app to jump directly to any page, Agent, or Stack.

---

## 2. Infrastructure Overview (Dashboard & Topology)

PierWard opens on the **Dashboard**, giving you an immediate view of your entire infrastructure:
- **KPI Summary Strip:** Clickable cards for **Agents**, **Stacks**, **Backups**, **Updates**, and **Git & Secrets**.
- **Infrastructure Topology (`Node Graph` / `Compact Matrix`):** Visualizes `Hub → Proxy-Agents → Runtime Agents → Stacks` with live CPU/RAM bars, stack status dots, and compact badges for recent backups (`B:✓/✗`) and updates (`U:✓/!`). Click any Agent or Stack node to open the **Inspector** on the right with quick actions (**Open in Stacks**, **Restart**, **Logs**, **Manage Agent**).
- **Attention Required & Recent Activity:** Surfaces offline agents, failed backups, update rollbacks, Git conflicts, or locked `age` keys with 1-click jump buttons, alongside a chronological activity feed.

![Infrastructure Overview & Topology](images/00-dashboard-topology.png)

---

## 3. Stacks View

On the **Stacks** page:
- The **left panel** switches cleanly between **Managed** stacks and **External** (unmanaged) containers, with search, agent filter, and sort controls (`Name`, `Agent`, `Status`, `Updated`), plus a `+ Stack` button.
- The **right panel** organizes each selected stack into 4 focused sub-tabs:
  - **Overview:** Weblinks (including Proxy-Tunnel links) and live **Containers** with CPU/RAM mini-charts, **Console**, **Live-Logs**, and **Restart**.
  - **Volumes:** Declared named volumes and bind mounts with direct **Open Volume →** links.
  - **Configuration:** Portability warnings and editors for `compose.yaml`, `.env`, and **Effective Compose Preview**.
  - **Network & Migration:** Centralized IPAM assignments plus **Pre-Flight (Dry-Run)**, **Migrate**, and **1-Click Failover**.

![Stacks Overview](images/01-stacks-overview.png)

> **Tip:** PierWard never rewrites your `compose.yaml`. Any IPAM or network overrides are stored separately in `compose.pierward.yaml`.

---

## 4. Agents List & Enrollment

Open **Agents** in the sidebar to enroll new servers or manage existing ones:

1. **Enroll Agent (`+ Enroll Agent`):** Click **+ Enroll Agent** in the top-right corner to open the enrollment wizard. Enter an **Agent Name** (and optionally a **Proxy URL** and **Target Platform**), then click **Generate Enrollment Command**. Copy the ready-to-run command for Docker, Via Proxy (Air-Gapped), Docker Compose, Native Binary, or Proxy-Agent.
2. **Filterable Agents List:** All Agents and Proxy-Agents are shown immediately:
   - **Search (Name, IP, Description):** Type any part of an agent's name, IP address, description, hostname, or ID to filter the list instantly.
   - **Status & Type:** Filter by `All` / `Online` / `Offline` and `All` / `Runtime Agents` / `Proxy Agents`.
3. **Details:** Click **Details** on any agent row to expand host network interfaces, cached container images, offline `.tar`/`.tar.gz`/`.tar.zst` image upload, metadata editing, self-update, or removal.

![Agents List and Filters](images/02-agents-list.png)

---

## 5. Volumes Management & File Browser

Open **Volumes** in the sidebar to inspect Docker or Podman named volumes on any online runtime Agent:
- Click **+ New Volume** to create an external named volume with optional driver options (`key=value`).
- Filter volumes by **name**, **stack**, **container**, or **mountpoint**, or use the segmented usage pills (**All** / **In Use** / **Unused**).
- Click **Open Files** on any volume to browse directories, edit configuration files in the built-in editor, upload/download files or `.tar.gz` folders, and jump back to the originating stack.

![Volumes List](images/03-volumes-list.png)
