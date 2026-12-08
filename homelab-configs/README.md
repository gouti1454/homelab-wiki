# Homelab Infrastructure & Configurations (`homelab-configs`)

Multi-node Docker Compose stacks, observability rules, SIEM policies, and automation scripts (**37 containers + native host services across 4 nodes**).

> **Security Notice:** Live `.env` files, API tokens, cryptographic keys, `.htpasswd` credentials, and internal/Tailscale IPs are excluded via the repository `.gitignore`. Copy each stack's `example.env` to `.env` locally before starting containers.

---

## Node Directory & Workload Overview

| Node Folder | Hostname & OS | Wazuh ID | Services & Stacks |
| :--- | :--- | :---: | :--- |
| `pve/` | `pve` (Proxmox VE / Debian 13) | — | USB NFS export (`exports`), `storage.cfg`, `autoaspm.service` |
| `vm001-pc001/` | `VM001` / `PC001` (Ubuntu 26.04.1 LTS) | `000` | Smart Home (`homeassistant`, `matter-server`, `otbr`, `zigbee2mqtt`), Media (`plex`, `jellyfin`, `navidrome-navidrome-1`), DNS (`pihole`), Utilities (`convertx`, `NetAlertX`, `portainer`, `redis`, `BOOKMARK-DOC_APP`), Dashboard (`homepage`), Exporters (`blackbox_exporter`, `cadvisor`), Native SIEM/Observability (`wazuh-*`, `prometheus`, `alertmanager`, `grafana`, `vncserver@:1`) |
| `ind-serv1454/` | `IND-serv1454` (Ubuntu 26.04.1 LTS) | `006` | AI Gateway (`litellm_proxy`, `litellm-proxy-db-1`, `presidio_analyzer`, `presidio_anonymizer`), Smart Home (`homeassistant`), Cameras (`go2rtc`), Remote Support (`hbbs`, `hbbr`), Node Ops (`homepage`, `NetAlertX`, `portainer`, `cadvisor`, `redis`, `BOOKMARK-DOC_APP`), Native Proxy (`nginx`) |
| `raspi/` | `raspi` (Raspberry Pi / Debian 12) | `003` | Smart Home (`homeassistant`), Broker (`mqtt`), Speedtest (`speedtest-tracker`, `speedtest-tracker-db-1`), Node Ops (`homepage`, `NetAlertX`, `portainer`) |

---

## Directory Tree

```text
homelab-wiki/
├── docker-compose.yml                 # Nginx container for local private wiki
├── .gitignore                         # Ignores html/index.html, *.env, keys, and databases
├── README.md                          # Wiki deployment guide
├── html/
│   └── .gitkeep
└── homelab-configs/
    ├── README.md                      # This file (per-node setup & deployment guide)
    ├── pve/
    │   ├── storage/                   # exports, storage.cfg
    │   └── systemd/                   # autoaspm.service
    ├── vm001-pc001/                   # 16 Docker containers + native SIEM/telemetry
    │   ├── homepage/                  # docker-compose.yml, services.yaml, settings.yaml, widgets.yaml, example.env
    │   ├── smart-home/                # docker-compose.yml (Home Assistant, Matter, OTBR, Zigbee2MQTT)
    │   ├── media/                     # docker-compose.yml (Plex, Jellyfin, Navidrome)
    │   ├── pihole/                    # docker-compose.yml, pihole-FTL.conf
    │   ├── utilities/                 # docker-compose.yml (ConvertX, NetAlertX, Portainer, Redis, BOOKMARK-DOC_APP)
    │   ├── telemetry-exporters/       # docker-compose.yml (blackbox_exporter, cadvisor)
    │   ├── prometheus/                # prometheus.yml, alert_rules.yml, blackbox.yml
    │   ├── alertmanager/              # alertmanager.yml
    │   ├── grafana/                   # Dashboard & datasource provisioning templates
    │   ├── wazuh/                     # ossec.conf, jvm.options, local_rules.xml
    │   ├── vnc/                       # vncserver@.service, xstartup
    │   └── scripts/                   # cron_agent.sh, cleanup_space.sh, homelab_backup.sh, sys_watchdog.sh, wazuh-*.py
    ├── ind-serv1454/                  # 14 Docker containers + native Nginx proxy
    │   ├── ai-gateway/                # docker-compose.yml, config.yaml, example.env (LiteLLM, Postgres 15, Presidio)
    │   ├── homeassistant/             # docker-compose.yml, configuration.yaml
    │   ├── go2rtc/                    # docker-compose.yml, go2rtc.yaml
    │   ├── rustdesk/                  # docker-compose.yml (hbbs, hbbr)
    │   ├── node-ops/                  # docker-compose.yml, example.env (Homepage, NetAlertX, Portainer, cAdvisor, Redis, BOOKMARK-DOC_APP)
    │   └── nginx/                     # app_proxy.conf
    └── raspi/                         # 7 Docker containers
        ├── homeassistant/             # docker-compose.yml
        ├── mosquitto/                 # docker-compose.yml, mosquitto.conf
        ├── speedtest-tracker/         # docker-compose.yml, example.env (Speedtest Tracker + MariaDB 11)
        └── node-ops/                  # docker-compose.yml, example.env (Homepage, NetAlertX, Portainer)
```

---

## Complete Service & Container Matrix

### 1. `vm001-pc001` (16 Containers + Native Host Services)

| Container / Service | Image / Type | Network / Ports | Purpose |
| :--- | :--- | :--- | :--- |
| `homeassistant` | `ghcr.io/home-assistant/home-assistant:stable` | Host (`8123`) | Primary smart home automation hub |
| `matter-server` | `ghcr.io/home-assistant-libs/python-matter-server:stable` | Host | Matter protocol fabric controller |
| `otbr` | `ghcr.io/ownbee/hass-otbr-docker:latest` | Host | OpenThread Border Router for Thread devices |
| `zigbee2mqtt` | `koenkk/zigbee2mqtt:latest` | `8085:8080` | Zigbee coordinator bridge to MQTT |
| `plex` | `lscr.io/linuxserver/plex:latest` | Host (`32400`) | Plex Media Server |
| `jellyfin` | `jellyfin/jellyfin` | Host (`8096`) | Open-source media streaming server |
| `navidrome-navidrome-1` | `deluan/navidrome:latest` | `4533:4533` | Self-hosted music streaming server |
| `pihole` | `pihole/pihole:latest` | `53, 67, 123, 81:80, 8443:443` | Network-wide DNS sinkhole & local DNS |
| `homepage` | `ghcr.io/gethomepage/homepage:latest` | `3001:3000` | Unified homelab dashboard |
| `portainer` | `portainer/portainer-ce:lts` | `8000, 9000, 9443` | Docker container management UI |
| `blackbox_exporter` | `prom/blackbox-exporter:latest` | `9115:9115` | HTTP/TCP/ICMP endpoint probing |
| `cadvisor` | `gcr.io/cadvisor/cadvisor:latest` | `8082:8080` | Container resource metrics exporter |
| `redis` | `redis:latest` | `6379:6379` | In-memory cache & state store |
| `NetAlertX` | `ghcr.io/jokob-sk/netalertx:latest` | Host | LAN device discovery & presence scanner |
| `convertx` | `ghcr.io/c4illin/convertx` | `4000:3000` | Self-hosted universal file converter |
| `BOOKMARK-DOC_APP` | `bookmark-doc-app:latest` | `127.0.0.1:5000` | Internal bookmark & documentation app |
| `wazuh-*` *(Native)* | Manager, Indexer & Dashboard | `443, 1514, 1515` | SIEM monitoring, AI triage & ISO 27001 audits |
| `prometheus` / `grafana` *(Native)* | Monitoring & Alertmanager | `9090, 9093, 3000` | Metrics collection, dashboards & alerts |
| `vncserver@:1` *(Native)* | TigerVNC + XFCE4 | `5901` | Headless remote desktop session |

### 2. `ind-serv1454` (14 Containers + Native Proxy)

| Container / Service | Image / Type | Network / Ports | Purpose |
| :--- | :--- | :--- | :--- |
| `litellm_proxy` | `litellm-proxy-litellm` | `4000:4000` | Unified LLM API gateway & routing proxy |
| `litellm-proxy-db-1` | `postgres:15` | `5432:5432` | PostgreSQL database for LiteLLM keys & logs |
| `presidio_analyzer` | `mcr.microsoft.com/presidio-analyzer:latest` | `3000/tcp` (Internal) | PII entity recognition engine |
| `presidio_anonymizer` | `mcr.microsoft.com/presidio-anonymizer:latest` | `3000/tcp` (Internal) | PII redaction & masking service |
| `homeassistant` | `ghcr.io/home-assistant/home-assistant:stable` | Host (`8123`) | Secondary node Home Assistant instance |
| `go2rtc` | `alexxit/go2rtc:latest` | Host (`1984, 8554, 8555`) | Low-latency RTSP/WebRTC camera stream proxy |
| `hbbs` | `rustdesk/rustdesk-server:latest` | Host | RustDesk ID & rendezvous server |
| `hbbr` | `rustdesk/rustdesk-server:latest` | Host | RustDesk encrypted relay server |
| `homepage` | `ghcr.io/gethomepage/homepage:latest` | `3001:3000` | Node dashboard |
| `portainer` | `portainer/portainer-ce:lts` | `8000, 9000, 9443` | Container management UI |
| `cadvisor` | `gcr.io/cadvisor/cadvisor:latest` | `8082:8080` | Container metrics exporter |
| `redis` | `redis:latest` | `6379:6379` | In-memory cache store |
| `NetAlertX` | `ghcr.io/jokob-sk/netalertx:latest` | Host | LAN device discovery & monitoring |
| `BOOKMARK-DOC_APP` | `bookmark-doc-app:latest` | `127.0.0.1:5000` | Internal bookmark & documentation app |
| `nginx` *(Native)* | `nginx` (`systemd`) | `9000` | Basic Auth reverse proxy (`app_proxy.conf`) |

### 3. `raspi` (7 Containers)

| Container | Image | Network / Ports | Purpose |
| :--- | :--- | :--- | :--- |
| `homeassistant` | `ghcr.io/home-assistant/home-assistant:stable` | Host (`8123`) | Raspberry Pi Home Assistant instance |
| `mqtt` | `eclipse-mosquitto` | Host (`1883`) | IoT MQTT message broker |
| `speedtest-tracker` | `lscr.io/linuxserver/speedtest-tracker:latest` | `8091:80, 8444:443` | Automated ISP bandwidth & latency tracker |
| `speedtest-tracker-db-1` | `mariadb:11` | `3306/tcp` (Internal) | MariaDB database for Speedtest Tracker |
| `homepage` | `ghcr.io/gethomepage/homepage:latest` | `3000:3000` | Pi node dashboard |
| `NetAlertX` | `ghcr.io/jokob-sk/netalertx:latest` | Host | Local network scanner |
| `portainer` | `portainer/portainer-ce:latest` | `9000:9000` | Container management UI |

---

## Executing Per Node (Server)

Clone the repository once on any target server, then navigate to that server's folder:

```bash
git clone git@github.com:gouti1454/homelab-wiki.git ~/homelab-wiki
cd ~/homelab-wiki/homelab-configs/<NODE_FOLDER>
```

### Run All Compose Stacks on a Single Node

From inside `homelab-configs/<NODE_FOLDER>` (`vm001-pc001`, `ind-serv1454`, or `raspi`):

```bash
# 1. Populate local .env files from templates (first-time setup)
for f in */example.env; do [ -f "$f" ] && cp -n "$f" "${f%example.env}.env"; done

# 2. Start every Docker Compose stack belonging to this node
for dir in */; do
  if [ -f "${dir}docker-compose.yml" ]; then
    echo "Starting stack: ${dir}"
    (cd "$dir" && docker compose up -d)
  fi
done
```

### Run a Single Stack on a Node

```bash
cd ~/homelab-wiki/homelab-configs/ind-serv1454/ai-gateway
cp -n example.env .env
docker compose up -d
```
