# Hub Installation (Linux)

The **PierWard Hub** bundles the Go backend and embedded Svelte 5 web UI into a single static binary (`CGO_ENABLED=0`) or container image.

> **Recommendation:** If you want **1-click self-updates** for the Hub from the Web UI, install the Hub as a **native `systemd` binary** (Option 1). Containerized Hubs without a mounted Docker socket cannot replace their own container from the inside and must be updated via `docker compose pull && docker compose up -d`.

---

## Option 1: Native Binary + `systemd` (Recommended for 1-Click Self-Updates)

### 1. Download the Binary
Replace `amd64` with `arm64` on ARM64 hosts:

```bash
mkdir -p /opt/pierward/bin /var/lib/pierward/hub /etc/pierward

curl -fL "https://github.com/WareSkop/PierWard/releases/latest/download/pierward-hub-linux-amd64" \
  -o /opt/pierward/bin/pierward-hub
chmod +x /opt/pierward/bin/pierward-hub
```

> **Permissions Note for Self-Update:** The user running `pierward-hub` must have write permissions on the binary directory (`/opt/pierward/bin`) so the Hub can stage `.new` and rotate `.prev` during an update. If you run the service as a dedicated `pierward` user instead of `root`, run:
> ```bash
> useradd -r -s /usr/sbin/nologin pierward
> chown -R pierward:pierward /opt/pierward/bin /var/lib/pierward/hub
> ```

### 2. Configure Environment (`/etc/pierward/hub.env`)

```bash
cat <<'EOF' > /etc/pierward/hub.env
PIERWARD_LISTEN=:8090
PIERWARD_DATA_DIR=/var/lib/pierward/hub
PIERWARD_PUBLIC_URL=https://hub.example.org
PIERWARD_RELEASE_REPO=https://github.com/WareSkop/PierWard
PIERWARD_LOG_LEVEL=info
EOF
```

*(If you access the Hub directly by IP without a reverse proxy, set `PIERWARD_PUBLIC_URL=http://<HUB_IP>:8090`.)*

### 3. Create the `systemd` Service

```bash
cat <<'EOF' > /etc/systemd/system/pierward-hub.service
[Unit]
Description=PierWard Control Plane Hub
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
# Uncomment User/Group if running as unprivileged user (requires chown on /opt/pierward/bin and /var/lib/pierward/hub):
# User=pierward
# Group=pierward
WorkingDirectory=/var/lib/pierward/hub
EnvironmentFile=-/etc/pierward/hub.env
ExecStart=/opt/pierward/bin/pierward-hub
Restart=always
RestartSec=5s
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now pierward-hub
systemctl status pierward-hub --no-pager
```

`Restart=always` is required so `systemd` automatically starts the newly replaced binary after a self-update.

---

## Option 2: Docker / Podman Compose

Create `compose.yaml` (or use `deploy/compose.hub.yaml` from the repository):

```yaml
services:
  pierward-hub:
    image: ghcr.io/wareskop/pierward-hub:latest
    container_name: pierward-hub
    restart: unless-stopped
    ports:
      - "8090:8090"
    environment:
      PIERWARD_LISTEN: ":8090"
      PIERWARD_DATA_DIR: "/data"
      PIERWARD_PUBLIC_URL: "https://hub.example.org"
      PIERWARD_RELEASE_REPO: "https://github.com/WareSkop/PierWard"
    volumes:
      - pierward_hub_data:/data

volumes:
  pierward_hub_data:
```

Start the Hub:

```bash
docker compose up -d
```

---

## Option 3: Standalone Mode (Hub + Local Agent in One Process)

For single-server setups without deploying a separate Agent container, add `--standalone` (or `PIERWARD_STANDALONE=true`) and `PIERWARD_STACKS_DIR=/opt/pierward/stacks` to `/etc/pierward/hub.env`:

```bash
PIERWARD_STANDALONE=true
PIERWARD_STACKS_DIR=/opt/pierward/stacks
```

If running the Hub inside Docker in Standalone mode, also mount `/var/run/docker.sock:/var/run/docker.sock` and `/opt/pierward/stacks:/opt/pierward/stacks`.

---

## Reverse Proxy (TLS / HTTPS & WSS)

Always terminate TLS in front of the Hub in production so WebSockets run over `wss://`.

### Caddy Example
```caddyfile
hub.example.org {
    reverse_proxy 127.0.0.1:8090
}
```

### Nginx Example
```nginx
server {
    listen 443 ssl http2;
    server_name hub.example.org;

    location / {
        proxy_pass http://127.0.0.1:8090;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 3600s;
        client_max_body_size 0;
    }
}
```

---

## Hub CLI Flags & Environment Variables

| Flag | Environment Variable | Default | Description |
| :--- | :--- | :--- | :--- |
| `--listen` | `PIERWARD_LISTEN` | `:8090` | HTTP/WebSocket listen address |
| `--data-dir` | `PIERWARD_DATA_DIR` | `./data` | Persistent SQLite DB (`pierward.db`), logs, `age.key`, Git clone, and release cache |
| `--public-url` | `PIERWARD_PUBLIC_URL` | `""` | External Hub URL used in generated Agent/Proxy enrollment snippets |
| `--agent-image` | `PIERWARD_AGENT_IMAGE` | `ghcr.io/wareskop/pierward-agent:latest` | Default container image for Agent enrollment commands |
| `--release-repo` | `PIERWARD_RELEASE_REPO` | `""` | Default GitHub repository URL for system self-updates |
| `--standalone` | `PIERWARD_STANDALONE` | `false` | Run an embedded local Agent in the same process |
| `--stacks-dir` | `PIERWARD_STACKS_DIR` | `<data-dir>/stacks` | Stacks directory when `--standalone` is enabled |
| `--socket` | `PIERWARD_SOCKET` | auto | Explicit Docker/Podman socket path for `--standalone` |
| `--registry-proxy-mode` | `PIERWARD_REGISTRY_PROXY_MODE` | `agent-only` | Built-in `/v2/` pull-through proxy mode (`agent-only`, `auth`, `open`, `off`) |
| `--max-image-upload-mb` | `PIERWARD_MAX_IMAGE_UPLOAD_MB` | `10240` | Maximum offline image archive upload size (MiB) |
| `--log-level` | `PIERWARD_LOG_LEVEL` | `info` | Log level (`debug`, `info`, `warn`, `error`) |
| `--log-file` | `PIERWARD_LOG_FILE` | `<data-dir>/hub.log` | Log file path (`none` disables file logging) |
| `--log-format` | `PIERWARD_LOG_FORMAT` | `text` | Log format (`text`, `json`) |
| `--prometheus` | `PIERWARD_PROMETHEUS` | `false` | Expose Prometheus `GET /metrics` endpoint |
| `--prometheus-token` | `PIERWARD_PROMETHEUS_TOKEN` | `""` | Optional Bearer token for `/metrics` |
| `--otlp-logs-url` | `PIERWARD_OTLP_LOGS_URL` | `""` | Optional OTLP/HTTP JSON logs forwarding endpoint |
| `--otlp-metrics-url` | `PIERWARD_OTLP_METRICS_URL` | `""` | Optional OTLP/HTTP JSON metrics forwarding endpoint |
