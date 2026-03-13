# Development

## Project structure

```
unimap/
├── backend/
│   ├── Dockerfile          # python:3.11-slim, non-root appuser
│   ├── requirements.txt    # fastapi, uvicorn, httpx, python-dotenv
│   ├── main.py             # FastAPI app, routes, middleware
│   ├── unifi_client.py     # Async UniFi OS API client
│   └── topology.py         # Raw API → D3 graph transformer
├── frontend/
│   ├── Dockerfile          # nginxinc/nginx-unprivileged:1.27-alpine
│   ├── nginx.conf          # Reverse proxy, security headers, rate limiting
│   ├── index.html          # App shell
│   ├── app.js              # D3.js visualization (~1100 lines)
│   ├── style.css           # Dark theme, glassmorphism panels
│   └── demo.html           # Self-contained demo (no backend needed)
├── docs/
│   ├── screenshot.png
│   └── screenshot-detail.png
├── .github/
│   └── dependabot.yml      # Weekly dependency updates
├── .env.example            # Environment variable template
├── docker-compose.yml
├── SECURITY.md
└── README.md
```

---

## Local development setup

### Backend

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Create a .env with your controller credentials
cp ../.env.example .env
# edit .env

uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

The `--reload` flag restarts the server on file changes.

### Frontend

The frontend is plain HTML/JS with no build step. Serve it with any static file server:

```bash
cd frontend
python3 -m http.server 3000
```

Open http://localhost:3000. Requests to `/api/*` will fail unless you either:
- Also have the backend running and configure a proxy, or
- Use `demo.html` which needs no backend

### With Docker (recommended)

For end-to-end testing with the full nginx proxy:

```bash
docker-compose up --build
```

Changes to `frontend/` files require a rebuild (`docker-compose up --build`). Backend changes with `--reload` via uvicorn would require a custom dev compose override.

---

## Key files explained

### `backend/unifi_client.py`

The async HTTP client for the UniFi OS API. Key design decisions:

- **Session management:** Stores the `TOKEN` cookie and `X-CSRF-Token` header after login. Both are required for authenticated requests.
- **Auto-retry:** On a `401` response, the client re-authenticates and retries the original request exactly once before propagating the error.
- **Self-signed TLS:** `verify=False` in the httpx client when `UNIFI_VERIFY_SSL=false`. A startup warning is logged.
- **Parallel fetches:** `get_all()` uses `asyncio.gather` to fetch devices, clients, and health in parallel.

### `backend/topology.py`

Transforms raw UniFi API responses into a D3-ready graph.

- **Model name mapping:** 57+ UniFi model codes mapped to friendly display names.
- **Device classification:** `model_type` field normalised to `gateway`, `switch`, `ap`, or `unknown`.
- **Uplink links:** Built from `device.uplink_mac` fields. Devices with no known uplink are linked to the gateway.
- **Client groups:** Clients are aggregated by `ap_mac` (wireless) or `sw_mac` (wired) into `client_group` nodes. The group carries summed `tx_bytes`, `rx_bytes`, `tx_bytes_r`, `rx_bytes_r`.

### `frontend/app.js`

The visualization engine. Major sections:

| Lines | Section |
|-------|---------|
| 1–80 | Constants: colours, radii, hierarchy levels, icons |
| 81–150 | Utility functions: `fmtBytes`, `fmtRate`, `fmtUptime`, `fmtSignal` |
| 151–220 | `buildGraph()`: expands/collapses client groups, constructs D3 nodes+links |
| 221–350 | `setupSimulation()`: D3 force simulation, drag handlers |
| 351–480 | `renderNodes()`, `renderLinks()`, `renderLabels()`: D3 enter/update/exit |
| 481–620 | Particle animation system (`d3.timer`, particle lifecycle) |
| 621–780 | Detail panel: `buildDevicePanel()`, `buildGroupPanel()`, `buildClientPanel()` |
| 781–900 | `redraw()`: smart topology update with signature diffing |
| 901–1000 | `fetchAndRender()`, `loadConfig()`, `updateHeader()` |
| 1001–1081 | Boot sequence, event listeners, auto-refresh timer |

---

## Adding a new UniFi device model

If UniMap shows a model code instead of a friendly name (e.g. `U7-Pro` instead of `UniFi AP U7 Pro`), add an entry to the `FRIENDLY_MODELS` dict in `backend/topology.py`:

```python
FRIENDLY_MODELS = {
    ...
    "U7-Pro": "UniFi AP U7 Pro",
    ...
}
```

---

## Adding a new API endpoint

1. Add a new route in `backend/main.py`:

```python
@app.get("/api/my-endpoint")
async def my_endpoint():
    try:
        data = await _client.get_something()
        return {"data": data}
    except Exception as e:
        return _controller_error(e)
```

2. Add the corresponding method to `UniFiClient` in `unifi_client.py` if it requires a new UniFi API call.

3. Update `frontend/app.js` to consume the new endpoint.

---

## Running the demo standalone

```bash
open frontend/demo.html
```

No server, no Docker, no credentials needed.

---

## Dependencies

### Backend

| Package | Version | Purpose |
|---------|---------|---------|
| `fastapi` | 0.111.0 | Web framework |
| `uvicorn[standard]` | 0.30.0 | ASGI server |
| `httpx` | 0.27.0 | Async HTTP client |
| `python-dotenv` | 1.0.1 | Load `.env` files |

### Frontend

| Library | Source | Purpose |
|---------|--------|---------|
| D3.js v7 | CDN (`d3js.org`) | Force simulation, SVG rendering, scales |

No npm, no bundler, no build step.

---

## Code style

- **Python:** Standard library style, type hints where helpful, async throughout.
- **JavaScript:** Vanilla ES6+, no framework, no bundler. D3 idioms (enter/update/exit pattern).
- **No tests currently** — contributions welcome, especially for `topology.py` transformation logic.
