# Homelab Wiki (`homelab-wiki`)

Self-hosted static runbook and architecture documentation served via Nginx in Docker and restricted exclusively to private Tailscale HTTPS (`tailscale serve`).

> **Privacy Note:** The live HTML documentation (`html/index.html`) is excluded from Git tracking via `.gitignore` and remains strictly on the local host.

---

## Repository Layout

```text
homelab-wiki/
├── docker-compose.yml      # Localhost-bound Nginx container definition
├── .gitignore              # Blocks private html/index.html from being committed
├── README.md               # Repository setup and operations guide
└── html/
    └── .gitkeep            # Preserves directory structure in Git (index.html stays local)
```

---

## Quick Start

1. **Place your private wiki file locally:**
   Save your static HTML file to `html/index.html` (ignored by Git).

2. **Start the Nginx container (bound to `127.0.0.1:8088` only):**
   ```bash
   docker compose up -d
   ```

3. **Expose privately over Tailscale HTTPS (Tailnet-only, no public internet exposure):**
   ```bash
   sudo tailscale serve --bg --https=8443 http://127.0.0.1:8088
   tailscale serve status
   ```
   *(Never run `tailscale funnel` on this port if you want it restricted to your tailnet.)*

---

## Updating Content

Because `.html` -is bind-mounted read-only into `/usr/share/nginx/html`, editing `html/index.html` updates the live site immediately without restarting the container.
