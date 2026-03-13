# Installation

## Prerequisites

| Requirement | Notes |
|-------------|-------|
| Docker | v24+ recommended |
| Docker Compose | v2 (included with Docker Desktop) |
| UniFi OS controller | Dream Machine SE, Dream Router, Cloud Key Gen2+, or any device running UniFi Network Application v7+ |
| Network access | UniMap must be able to reach your controller's IP over HTTPS (port 443) |

No Python or Node.js installation required on the host — everything runs inside containers.

---

## 1. Clone the repository

```bash
git clone https://github.com/cameronclans/unimap.git
cd unimap
```

---

## 2. Configure credentials

Copy the example env file and fill in your controller details:

```bash
cp .env.example .env
chmod 600 .env
```

Open `.env` in your editor and set the three required values:

```dotenv
UNIFI_HOST=https://192.168.1.1     # IP or hostname of your Dream Machine
UNIFI_USERNAME=admin                # UniFi OS local account username
UNIFI_PASSWORD=your_password_here   # UniFi OS local account password
```

> **Tip:** Use a read-only local account if your controller supports it — UniMap only ever reads data, it never makes changes.

See [Configuration](Configuration) for all available options.

---

## 3. Build and start

```bash
docker-compose up --build
```

The first build takes 1–2 minutes to download base images and install dependencies. Subsequent starts are fast.

```
✔ Container unimap-backend-1   Started
✔ Container unimap-frontend-1  Started
```

---

## 4. Open in browser

Navigate to **http://localhost:3000**

The diagram appears within a few seconds as the backend authenticates with your controller and fetches topology data. The graph auto-refreshes every 30 seconds by default.

---

## Running in the background

```bash
docker-compose up -d --build
```

To stop:

```bash
docker-compose down
```

---

## Updating

```bash
git pull
docker-compose up --build -d
```

---

## Firewall / network notes

- UniMap connects **outbound** from the backend container to your controller on port `443`.
- The frontend serves on port `3000` (host) → `8080` (container).
- The backend port `8000` is bound to `127.0.0.1` only and is not directly accessible from other machines.
- If your controller is on a separate VLAN, ensure routing allows the Docker host to reach it.

---

## Running without Docker

Not officially supported, but straightforward if needed:

```bash
# Backend
cd backend
pip install -r requirements.txt
cp ../.env.example .env   # fill in values
uvicorn main:app --host 0.0.0.0 --port 8000

# Frontend (in another terminal) — requires any static file server
cd frontend
python3 -m http.server 3000
```

Note: without Docker the nginx proxy is absent, so the frontend will call `http://localhost:8000/api` directly. You may need to update `ALLOWED_ORIGINS` accordingly.
