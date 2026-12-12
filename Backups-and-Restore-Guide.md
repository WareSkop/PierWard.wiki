# Backups & Restore Guide (Beginner-Friendly)

This guide explains **exactly what PierWard backs up**, how to set up **zero-config Hub backups** (without configuring SMB/NFS/SFTP or Restic on your Agents), how to manage **Backup Policies**, and how to **restore** a snapshot.

---

## 1. What Gets Backed Up (and What Does Not)

Understanding the boundary between **Stack Backups** and **Hub Configuration Backups** avoids surprises during disaster recovery:

| What? | Included in Stack Backup? | Where is it stored / backed up? |
| :--- | :--- | :--- |
| **Stack Directory** (`compose.yaml`, `compose.pierward.yaml`, `.env`, local config files) | **Yes** | Archived from the Agent's stack folder (`<stacks-dir>/<stack>/`) |
| **Bind-Mount Host Folders** (e.g. `./data/html`, `/srv/appdata`) | **Yes** | Archived from all container mounts attached to the stack |
| **Named Docker/Podman Volumes** | **Yes** | Read directly if accessible, or archived via a temporary helper container |
| **Databases** (Postgres, MariaDB/MySQL, SQLite, MongoDB, Redis) | **Yes** | Backed up consistently via native DB dump hooks (`pg_dump`, `mariadb-dump`, etc.) or coordinated cold-stop (`stop` → backup → `start`) |
| **Hub Database & Settings** (`pierward.db`, users, policies, audit log) | **No** (not part of individual stack backups) | Backed up automatically to Git via **[Git & Secrets](Git-Sync-and-Secrets-Guide)** (plus your Hub's `./data/` directory) |
| **Container Images** | **No** | Images are re-pulled from registries (or uploaded via **Agents → Images**) |

---

## 2. Step 1: Create a Backup Target

Open **Backups** in the sidebar. The view is organized into three sub-tabs: **Policies & Runs**, **Snapshots & Restore**, and **Backup Targets**.

Switch to the **Backup Targets** sub-tab and click **+ New Target** to add a destination:

![Backups — Targets](images/04-backups-targets.png)

### Option A: Zero-Config Hub Target (Recommended for Beginners)

Choose **Hub (Local on Hub — .tar.zst via WSS)** when you **do not want to configure anything on the Agent server** (no SMB shares, no NFS exports, no SFTP keys, and no `restic` binary on the Agent).

1. **Target Name:** Enter a friendly name, e.g. `hub-backups`.
2. **Target Type:** Select `Hub (Local on Hub — .tar.zst via WSS)`.
3. **Hub Backup Directory:** Enter the directory on the **Hub host** where archives should be stored (default: `./data/backups`).
4. Click **Create Target**.
5. Click **Test** on the created card to verify the Hub can write to that directory.

> **How it works (Direct & via Proxy-Agent):**
> When a backup runs, the Agent packs the stack directory, mounted host directories, database dumps, and named volumes into a `.tar.zst` archive and streams it in chunks with SHA-256 verification over the existing outbound WebSocket (`wss://`) connection straight to the Hub. This works **both for direct Agents and for Agents behind a Proxy-Agent** without opening any ports.
>
> Archives are stored on the Hub under `<Hub Backup Directory>/<agent-id>/<stack-name>/<snapshot-id>.tar.zst` together with `<snapshot-id>.meta.json`.

### Option B: Restic Targets (`rest`, `sftp`, `smb`, `nfs`, `local`)

Choose a Restic target if you want deduplicated, encrypted backups stored directly on a NAS, Restic REST Server, or SFTP server:
- **Restic Repo Password:** Required (encrypted with your Hub's `age` key).
- **Mount Root & Marker File** (for `smb`, `nfs`, `local`): PierWard verifies that the target directory is an active mountpoint containing your marker file (default `.pierward-backup-target`) before starting a backup, preventing accidental writes to the root disk.

---

## 3. Step 2: Create, Edit, Run & Delete Backup Policies

Switch to the **Policies & Runs** sub-tab and click **+ New Policy**:

![Backups — Policies and Runs](images/05-backups-policies.png)

1. **Stack:** Select the stack you want to protect (e.g. `nextcloud`).
2. **Backup Target:** Select your target (e.g. `hub-backups (hub)`).
3. **Schedule Preset / Cron Schedule:** Pick a preset (`Daily at 03:00`, `Daily at 00:00`, `Weekly (Sunday 04:00)`, `Every 6 hours`) or enter a custom 5-field cron schedule.
4. **Retention (GFS):**
   - **Keep Daily:** Number of daily snapshots to keep (e.g. `7`).
   - **Keep Weekly:** Number of weekly snapshots to keep (e.g. `4`).
   - **Keep Monthly:** Number of monthly snapshots to keep (e.g. `6`).
   - **Prune old snapshots:** Automatically deletes older snapshots outside the retention window.
   - **Enabled:** Uncheck to pause scheduled runs without deleting the policy.
5. Click **Create Policy**.

### Managing Configured Backup Policies

All policies appear in **Configured Backup Policies**:
- **Backup Now:** Runs the backup immediately and logs the result under **Recent Backup Runs**.
- **Edit:** Loads the policy back into the form so you can change the schedule, target, retention, or enabled state, then click **Update Policy**.
- **Delete:** Removes the policy.

---

## 4. Step 3: Browse Snapshots & Restore

Switch to the **Snapshots & Restore** sub-tab:
1. Choose **Restore to Folder** (extracts to a staging path on any Agent) or **Restore to Container / Stack** (stops containers, replaces stack files & volumes, and restarts containers with a live progress bar).
2. Select the **Backup Target** and optional **Stack Filter**, then click **Load Snapshots**.
3. Click **Select for Restore** on any snapshot (or type `latest` in **Snapshot ID**).
4. Choose the **Target Agent** / **Target Stack** (and **Target Path on Agent** for folder restores).
5. Click **Restore to Folder** or **Restore to Container**.
   - For `hub` targets, the Hub streams the `.tar.zst` archive back over WSS (or via Proxy-Agent), verifies its SHA-256 checksum, and safely extracts it into the target directory.

---

## 5. Failure Notifications (Alerts)

Under **Settings → Notifications**, you can add a **Webhook (JSON)**, **ntfy**, or **Discord** channel (with an optional **Secret / Token**) so you are notified immediately if a scheduled backup fails.
