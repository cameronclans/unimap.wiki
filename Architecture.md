# Architecture

## Overview

UniMap is a two-container application that sits alongside your UniFi controller on a private LAN.

```
Browser
  └── Frontend container  (nginx, port 3000)
        ├── Serves static files: index.html, app.js, style.css
        └── Proxies  /api/*  →  Backend container (FastAPI, port 8000)
                                    └── Authenticates & polls UniFi OS controller
                                               (HTTPS, self-signed TLS supported)
```

---

## Components

### Backend — FastAPI (`backend/`)

A Python 3.11 + FastAPI application that acts as a secure proxy between the browser and the UniFi controller.

**Responsibilities:**
- Authenticates with the UniFi OS API (cookie + CSRF token)
- Fetches device, client, health, and traffic data
- Transforms raw API responses into a clean D3-ready topology graph
- Exposes a simple REST API consumed by the frontend
- Handles re-authentication automatically when sessions expire

**Key files:**

| File | Purpose |
|------|---------|
| `main.py` | FastAPI app, routes, CORS, startup validation, request logging |
| `unifi_client.py` | Async UniFi OS API client (auth, retry, data fetching) |
| `topology.py` | Transforms raw API data into graph nodes/links |

### Frontend — nginx + D3.js (`frontend/`)

A static single-page application served by nginx. No build step required.

**Responsibilities:**
- Renders a D3.js v7 force-directed graph
- Animates data-flow particles along edges proportional to live traffic rates
- Polls the backend every 30 seconds (configurable) for updated topology
- Shows a detail panel on node click with device/client statistics

**Key files:**

| File | Purpose |
|------|---------|
| `index.html` | App shell — loads D3 from CDN, links CSS and JS |
| `app.js` | All visualization logic (~1100 lines) |
| `style.css` | Dark theme, glassmorphism panels, responsive layout |
| `demo.html` | Self-contained demo with mock data (no controller needed) |
| `nginx.conf` | Reverse proxy, security headers, rate limiting |

---

## Data flow

```
1. Browser loads index.html from nginx
2. app.js calls GET /api/config  →  backend returns refresh interval
3. app.js calls GET /api/topology
4. nginx proxies request to backend:8000
5. backend checks if UniFiClient session is alive
   └── if not: POST /api/auth/login to controller, stores TOKEN cookie + CSRF token
6. backend calls (in parallel via asyncio.gather):
   ├── GET /proxy/network/api/s/{site}/stat/device   (infrastructure)
   ├── GET /proxy/network/api/s/{site}/stat/sta       (active clients)
   └── GET /proxy/network/api/s/{site}/stat/health    (WAN/LAN health)
7. topology.py transforms raw data:
   ├── Classifies devices: gateway / switch / ap
   ├── Builds uplink links from device.uplink_mac fields
   ├── Aggregates clients into client_group nodes (one per AP/switch)
   └── Attaches 24h TX/RX totals to each group
8. JSON response returned to browser
9. app.js calls buildGraph() to expand client groups if needed
10. D3 simulation updates nodes/links
    └── If topology unchanged: patches traffic rates in-place (no restart)
    └── If nodes added/removed: full simulation restart
11. Particle animation runs continuously via d3.timer
12. Steps 3-11 repeat every REFRESH_INTERVAL_MS milliseconds
```

---

## UniFi OS API

UniMap uses the **UniFi Network Application API** (not the cloud API). All requests go directly to your local controller.

### Authentication

```
POST https://{controller}/api/auth/login
Body: { "username": "...", "password": "..." }
Response sets: TOKEN cookie + X-CSRF-Token header
```

Subsequent requests include both the cookie and the CSRF header. On a 401 response, UniMap re-authenticates automatically and retries the original request once.

### Endpoints used

| Endpoint | Data |
|----------|------|
| `POST /api/auth/login` | Authentication |
| `GET /proxy/network/api/s/{site}/stat/device` | All managed devices |
| `GET /proxy/network/api/s/{site}/stat/sta` | Active clients |
| `GET /proxy/network/api/s/{site}/stat/health` | WAN/LAN health |
| `GET /proxy/network/api/s/{site}/stat/user` | Known client names |
| `GET /proxy/network/api/s/{site}/stat/report/hourly.site` | 24h traffic stats |

---

## Docker network

Both containers share a Docker bridge network named `unimap`. The backend is not exposed to the host network (port `8000` is bound to `127.0.0.1` only). Only the frontend port `3000` is accessible from the LAN.

```
Host
 └── 127.0.0.1:8000  ←  backend  (not externally accessible)
 └── 0.0.0.0:3000    ←  frontend nginx

Docker bridge network "unimap"
 ├── frontend  → backend:8000   (via nginx proxy_pass)
 └── backend   → controller:443 (via httpx)
```

---

## Topology graph model

The graph returned by `/api/topology` has this shape:

```json
{
  "nodes": [
    { "id": "aa:bb:cc:00:00:01", "type": "gateway", "name": "Dream Machine SE", ... },
    { "id": "aa:bb:cc:00:00:02", "type": "switch",  "name": "Switch 24 PoE", ... },
    { "id": "aa:bb:cc:00:00:03", "type": "ap",      "name": "U6 Pro", ... },
    { "id": "group:aa:bb:cc:00:00:03", "type": "client_group", "count": 12, ... }
  ],
  "links": [
    { "source": "aa:bb:cc:00:00:02", "target": "aa:bb:cc:00:00:01" },
    { "source": "aa:bb:cc:00:00:03", "target": "aa:bb:cc:00:00:02" },
    { "source": "group:aa:bb:cc:00:00:03", "target": "aa:bb:cc:00:00:03" }
  ],
  "clients": [ ... ],
  "stats": { "wan_tx_bytes_r": 12400, "wan_rx_bytes_r": 45000, ... }
}
```

Node types and their roles:

| Type | Represents |
|------|------------|
| `gateway` | Dream Machine / gateway router |
| `switch` | Managed switches |
| `ap` | Wireless access points |
| `client_group` | Collapsed group of clients connected to one AP or switch |
| `client` | Individual client (shown when a group is expanded) |
