# Web UI & Agents Guide

This guide gives beginners a visual tour of the PierWard Web UI, explains how to manage Stacks and Volumes, and shows how to filter and inspect connected Agents.

---

## 1. Full-Width Stacks View

PierWard uses the full width of your browser window across every tab. On the **Stacks** tab:
- The **left sidebar** lists all stacks across your connected Agents, with search, agent filter, and sort controls (`Name`, `Agent`, `Status`, `Updated`).
- The **main area** shows the selected stack's `compose.yaml` (plus `.env` and `compose.pierward.yaml` overrides), **Weblinks**, and live **Containers** with quick actions (**Deploy**, **Pull & Deploy**, **Restart**, **Stop**, **Delete**).

![Stacks Overview](images/01-stacks-overview.png)

> **Tip:** PierWard never rewrites your `compose.yaml`. Any IPAM or network overrides are stored separately in `compose.pierward.yaml`.

---

## 2. Agents List & Filtering

Open the **Agents** tab to enroll new servers or manage existing ones:

1. **Connect New Server Agent:** Enter an **Agent Name** (and optionally a **Proxy URL** and **Target Platform**), then click **Generate Enrollment Command**. Copy the ready-to-run command for Docker, Docker Compose, Native Binary, or Proxy-Agent.
2. **Filterable Agents List:** Below the enrollment card, all Agents and Proxy-Agents are shown in a full-width list:
   - **Search (Name, IP, Description):** Type any part of an agent's name, IP address, description, hostname, or ID to filter the list instantly.
   - **Status:** Filter by `All`, `Online`, or `Offline`.
   - **Agent Type:** Filter by `All`, `Runtime Agents`, or `Proxy Agents`.
3. **Details:** Click **Details** on any agent row to expand host network interfaces, cached container images, offline image upload, metadata editing (name & description), self-update, or removal.

![Agents List and Filters](images/02-agents-list.png)

---

## 3. Volumes Management

Open the **Volumes** tab to inspect Docker or Podman named volumes on any online runtime Agent:
- Filter volumes by **name**, **stack**, **container**, or **mountpoint**, or by **Usage Status** (`In Use` / `Unused`).
- Create external named volumes with optional driver options (`key=value`), or safely remove/prune unused volumes.

![Volumes List](images/03-volumes-list.png)
