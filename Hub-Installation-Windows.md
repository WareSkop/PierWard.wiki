# Hub Installation (Windows)

The **PierWard Hub** runs natively on Windows (`windows/amd64`) as a **Windows Service** (`PierWardHub`) with zero external dependencies.

---

## Option 1: Automated Windows Setup Installer (Recommended)

Every GitHub Release includes a signed-structure Inno Setup installer:

* **Download:** [`pierward-hub-setup-windows-amd64.exe`](https://github.com/WareSkop/PierWard/releases/latest/download/pierward-hub-setup-windows-amd64.exe)

### Interactive Installation
1. Run `pierward-hub-setup-windows-amd64.exe` as Administrator.
2. Configure:
   - **Listen Address** (default `:8090`)
   - **Data Directory** (default `C:\ProgramData\PierWard\Hub`)
   - **Public URL** (e.g. `https://hub.example.org` or `http://<SERVER_IP>:8090`)
   - **GitHub Release Repo** (e.g. `https://github.com/WareSkop/PierWard`)
   - **Log Level** (`info`)
3. The installer:
   - Installs `pierward-hub.exe` into `C:\Program Files\PierWard\Hub`
   - Registers and starts the **`PierWardHub`** Windows Service with automatic restart recovery
   - Adds a Windows Firewall inbound rule for the configured port.
4. Open `http://localhost:8090` (or your configured URL) in a browser to create the initial admin account.

### Silent / Unattended Installation

```powershell
.\pierward-hub-setup-windows-amd64.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART `
  /LISTEN=":8090" `
  /DATADIR="C:\ProgramData\PierWard\Hub" `
  /PUBLICURL="https://hub.example.org" `
  /RELEASEREPO="https://github.com/WareSkop/PierWard" `
  /LOGLEVEL="info"
```

### In-Place Upgrades
Running a newer `pierward-hub-setup-windows-amd64.exe` automatically stops `PierWardHub`, replaces the binary, preserves all data in `C:\ProgramData\PierWard\Hub`, and restarts the service. You can also trigger **1-click self-updates** directly from the Hub Web UI (**Updates → PierWard System-Updates**).

---

## Option 2: Manual Binary & Windows Service

1. Download `pierward-hub-windows-amd64.exe` from the [GitHub Releases](https://github.com/WareSkop/PierWard/releases/latest) page and place it in e.g. `C:\Program Files\PierWard\Hub\pierward-hub.exe`.
2. Create the data directory `C:\ProgramData\PierWard\Hub`.
3. Install the Windows Service from an **elevated PowerShell / Command Prompt** (pass service arguments after `install`):

```powershell
cd "C:\Program Files\PierWard\Hub"
.\pierward-hub.exe service install `
  --listen :8090 `
  --data-dir C:\ProgramData\PierWard\Hub `
  --public-url https://hub.example.org `
  --release-repo https://github.com/WareSkop/PierWard
```

4. Start the service:

```powershell
Start-Service PierWardHub
Get-Service PierWardHub
```

To uninstall the service later:

```powershell
Stop-Service PierWardHub
.\pierward-hub.exe service uninstall
```

---

## Self-Updates on Windows

When `PierWardHub` updates itself from the Web UI:
1. It verifies the SHA-256 checksum of the downloaded `pierward-hub-windows-amd64.exe`.
2. It renames the locked running `.exe` to `.prev` and moves `.new` into place.
3. It triggers an orderly Windows Service restart via Service Control Manager (`sc stop` / `sc start`).
4. On startup, the new binary automatically cleans up leftover `.prev` files and resumes any pending Proxy/Agent chain updates.

> **Firewall & Reverse Proxy:** For production exposure over HTTPS/WSS, place Caddy, Nginx, IIS ARR, or Traefik in front of `127.0.0.1:8090` with WebSocket proxying enabled.
