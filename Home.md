# UniMap Wiki

**UniMap** is an interactive network topology visualiser for UniFi Dream Machine and UniFi OS controllers. It connects to your local controller, pulls live device and client data, and renders a force-directed graph in the browser — complete with animated data-flow particles, per-device stats, and client grouping.

---

## Quick navigation

| Topic | Description |
|-------|-------------|
| [Installation](Installation) | Prerequisites, Docker setup, first run |
| [Configuration](Configuration) | All environment variables explained |
| [Architecture](Architecture) | How the system is designed and how data flows |
| [API Reference](API-Reference) | Backend REST endpoints with request/response details |
| [Visualization](Visualization) | How the D3.js graph works — nodes, links, particles |
| [Demo Mode](Demo-Mode) | Running UniMap without a live controller |
| [Security](Security) | Security model, hardening guide, known trade-offs |
| [Development](Development) | Local dev setup, project structure, contributing |
| [Troubleshooting](Troubleshooting) | Common problems and fixes |

---

## What it looks like

![UniMap screenshot](https://raw.githubusercontent.com/cameronclans/unimap/main/docs/screenshot.png)

---

## At a glance

- **Backend:** Python 3.11 + FastAPI + httpx (async UniFi API client)
- **Frontend:** D3.js v7 force-directed graph, vanilla JS, nginx
- **Deployment:** Single `docker-compose up --build` command
- **Target:** UniFi Dream Machine SE and any UniFi OS device running Network Application v7+
- **Scale:** Designed for 50–200 clients; groups clients by parent AP/switch to keep the graph readable

---

## Getting started in 60 seconds

```bash
git clone https://github.com/cameronclans/unimap.git
cd unimap
cp .env.example .env
# edit .env with your controller IP and credentials
docker-compose up --build
```

Open **http://localhost:3000** in your browser.

See [Installation](Installation) for a full walkthrough.
