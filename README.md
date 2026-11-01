## 👋 Welcome to LibreSpeed 🚀

Self-hosted internet speed test server

## 📋 Description

LibreSpeed is a self-hosted internet speed test server. It measures download
and upload bandwidth between the browser and the host, along with ping and
jitter, using the same technique as the well known public speed test sites.
This stack runs the LibreSpeed container behind the host nginx proxy.

The server runs in standalone mode, so the web UI and the speed test endpoint
are the same container on port 8080. No result database is involved, but the
image keeps its uploaded test files under `/data`.

## 🚀 Services

- **app**: adolfintel/speedtest:latest

## 📦 Installation

### Option 1: Quick Install
```bash
curl -q -LSsf "https://raw.githubusercontent.com/composemgr/speedtest/main/docker-compose.yaml" -o compose.yml
```

### Option 2: Git Clone
```bash
git clone "https://github.com/composemgr/speedtest" ~/.local/srv/docker/speedtest
cd ~/.local/srv/docker/speedtest
cp default.env .env
docker compose --env-file .env up -d
```

### Option 3: Using composemgr
```bash
composemgr install speedtest
```

## 🔧 Configuration

### Environment Variables

```shell
TZ=America/New_York
SPEEDTEST_MODE=standalone
SPEEDTEST_TITLE=LibreSpeed
SPEEDTEST_TELEMETRY=false
```

See `docker-compose.yaml` for complete list of configurable options.

### Environment Files

`default.env.sample` holds the full set of variables and is copied to `.env`
before starting the stack:

```bash
cp default.env .env
docker compose --env-file .env up -d
```

`app.env.sample` holds the app-specific overrides and is copied to `app.env`:

```bash
cp app.env.sample app.env
```

`composemgr up` applies `app.env` and `default.env` automatically. Raw
`docker compose` commands need `--env-file .env` to pick up the same values.

### Reverse Proxy

Three standalone compose files ship in this repo:

| File | Use |
|------|-----|
| `docker-compose.yaml` | Default, published on `172.17.0.1:64350` |
| `docker-compose.traefik.yaml` | Behind an existing external `traefik` network |
| `docker-compose.tunnel.yaml` | Behind an existing external `cloudflare` tunnel network |

```bash
docker compose -f docker-compose.traefik.yaml --env-file .env up -d
```

## 🌐 Access

- **Web Interface**: http://172.17.0.1:64350

## 📂 Volumes

- `./volumes/data/speedtest` - Uploaded and temporary test files

## 🔐 Security

- Keep `SPEEDTEST_TELEMETRY` set to `false` unless you want the server sending
  anonymous usage data upstream
- Do not expose the UI to the open internet, anyone who can reach it can
  saturate your uplink and your host's CPU
- Use HTTPS via the reverse proxy in production, plain HTTP will report
  inaccurate results for most clients
- The container is published only on the dockerhost address `172.17.0.1`
- Regularly update Docker images for security patches

## 🔍 Logging

```shell
docker compose --env-file .env logs -f app
```

## 🛠️ Management

```bash
# Start services
docker compose --env-file .env up -d

# Stop services
docker compose --env-file .env down

# Update to latest images
docker compose --env-file .env pull && docker compose --env-file .env up -d

# View logs
docker compose --env-file .env logs -f

# Restart services
docker compose --env-file .env restart
```

## 📋 Requirements

- Docker Engine 20.10+
- Docker Compose V2+

## 🤝 Author

🤖 casjay: [Github](https://github.com/casjay) 🤖  
🦄 composemgr: [Github](https://github.com/composemgr) 🦄
