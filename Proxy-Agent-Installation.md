# Proxy-Agent Installation (Linux & Windows)

The **Proxy-Agent** (`cmd/proxy`) is a lightweight relay for DMZs, branch offices, and isolated or air-gapped VLANs.

```mermaid
flowchart LR
    Agent1["Isolated Agent A"] -->|"Outbound WSS + /v2/"| Proxy["Proxy-Agent (:8443)"]
    Agent2["Isolated Agent B"] -->|"Outbound WSS + /v2/"| Proxy
    Proxy -->|"Single Outbound WSS"| Hub["PierWard Hub (:8090 / 443)"]
```

- **Zero dependencies:** Single static Go binary (`CGO_ENABLED=0`). No Docker daemon or internet access is needed on the Proxy host.
- **Outbound-only to Hub:** Opens one outbound `wss://` connection to the Hub.
- **End-to-end authentication:** Downstream Agents still authenticate against the Hub; the Proxy forwards `Envelope` frames and tunnels read-only `/v2/` OCI pulls and `/api/v1/system/release-assets/` downloads.

---

## Step 1: Generate a Proxy Enrollment Token in the Hub

1. Open the Hub Web UI and go to **Agents**.
2. Enter a name (e.g., `dmz-proxy-01`) and click **Generate Enrollment Command** (*Enrollment-Befehl erzeugen*).
3. Select the **Proxy** tab to copy the generated `--proxy-id`, `--token`, and `--hub-url` (`wss://<HUB_HOST>/api/v1/proxy/ws`).

---

## Linux Installation (`systemd`)

### 1. Download Binary
*(Replace `amd64` with `arm64` if needed.)*

```bash
mkdir -p /opt/pierward/bin /var/lib/pierward/proxy /etc/pierward

curl -fL "https://github.com/WareSkop/PierWard/releases/latest/download/pierward-proxy-linux-amd64" \
  -o /opt/pierward/bin/pierward-proxy
chmod +x /opt/pierward/bin/pierward-proxy
```

### 2. Configure `/etc/pierward/proxy.env`

```bash
cat <<'EOF' > /etc/pierward/proxy.env
PIERWARD_HUB_URL=wss://hub.example.org/api/v1/proxy/ws
PIERWARD_PROXY_ID=<GENERATED_ID>
PIERWARD_PROXY_NAME=dmz-proxy-01
PIERWARD_TOKEN=<GENERATED_TOKEN>
PIERWARD_LISTEN=:8443
PIERWARD_DATA_DIR=/var/lib/pierward/proxy
# Optional TLS for downstream agents:
# PIERWARD_TLS_CERT=/etc/pierward/proxy.crt
# PIERWARD_TLS_KEY=/etc/pierward/proxy.key
EOF
```

### 3. Create `systemd` Service

```bash
cat <<'EOF' > /etc/systemd/system/pierward-proxy.service
[Unit]
Description=PierWard Proxy-/Relay-Agent
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
WorkingDirectory=/var/lib/pierward/proxy
EnvironmentFile=-/etc/pierward/proxy.env
ExecStart=/opt/pierward/bin/pierward-proxy
Restart=always
RestartSec=5s
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now pierward-proxy
systemctl status pierward-proxy --no-pager
```

*(If you run the service under an unprivileged `pierward` user, ensure `chown -R pierward:pierward /opt/pierward/bin /var/lib/pierward/proxy` so remote 1-click self-updates from the Hub can replace the binary.)*

---

## Windows Installation

### Option A: Automated Windows Setup Installer (Recommended)
1. Download [`pierward-proxy-setup-windows-amd64.exe`](https://github.com/WareSkop/PierWard/releases/latest/download/pierward-proxy-setup-windows-amd64.exe).
2. Run the installer as Administrator and enter your Hub URL (`wss://hub.example.org/api/v1/proxy/ws`), Proxy ID/Name, Enrollment Token, and Listen Address (`:8443`).
3. Or install silently:

```powershell
.\pierward-proxy-setup-windows-amd64.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART `
  /HUBURL="wss://hub.example.org/api/v1/proxy/ws" `
  /PROXYID="proxy-dmz-01" `
  /PROXYNAME="dmz-proxy-01" `
  /TOKEN="<ENROLLMENT_TOKEN>" `
  /LISTEN=":8443" `
  /DATADIR="C:\ProgramData\PierWard\Proxy"
```

### Option B: Manual Windows Service (`pierward-proxy.exe`)
From an elevated PowerShell prompt:

```powershell
cd "C:\Program Files\PierWard\Proxy"
.\pierward-proxy.exe service install `
  --hub-url wss://hub.example.org/api/v1/proxy/ws `
  --proxy-id proxy-dmz-01 `
  --proxy-name dmz-proxy-01 `
  --token <ENROLLMENT_TOKEN> `
  --listen :8443 `
  --data-dir C:\ProgramData\PierWard\Proxy

Start-Service PierWardProxy
```

To uninstall:

```powershell
Stop-Service PierWardProxy
.\pierward-proxy.exe service uninstall
```

---

## Proxy-Agent CLI Flags & Environment Variables

| Flag | Environment Variable | Default | Description |
| :--- | :--- | :--- | :--- |
| `--hub-url` | `PIERWARD_HUB_URL` | `""` | Hub Proxy WebSocket URL (`wss://<hub>/api/v1/proxy/ws`) |
| `--token` | `PIERWARD_TOKEN` / `PIERWARD_ENROLL_TOKEN` | `""` | Proxy enrollment or authentication token |
| `--proxy-id` | `PIERWARD_PROXY_ID` | `proxy-<hostname>` | Unique Proxy-Agent ID |
| `--proxy-name` | `PIERWARD_PROXY_NAME` | hostname | Human-readable display name |
| `--listen` | `PIERWARD_LISTEN` | `:8443` | Listen address for downstream Agents and `/v2/` pulls |
| `--tls-cert` | `PIERWARD_TLS_CERT` | `""` | Optional TLS certificate for downstream connections |
| `--tls-key` | `PIERWARD_TLS_KEY` | `""` | Optional TLS private key for downstream connections |
| `--data-dir` | `PIERWARD_DATA_DIR` | `~/.local/share/pierward/proxy` | Log and state directory |
| `--log-level` | `PIERWARD_LOG_LEVEL` | `info` | Log level (`debug`, `info`, `warn`, `error`) |
| `--log-file` | `PIERWARD_LOG_FILE` | `<data-dir>/proxy.log` | Log file path (`none` disables file logging) |
| `--log-format` | `PIERWARD_LOG_FORMAT` | `text` | Log format (`text`, `json`) |
