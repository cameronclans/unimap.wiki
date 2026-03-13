# Troubleshooting

## The page loads but the graph never appears

**Check backend logs:**

```bash
docker-compose logs backend
```

Look for:
- `UNIFI_HOST is not set` — missing credentials in `.env`
- `Login failed` — wrong username or password
- `Connection refused` or `Network unreachable` — controller IP is wrong or not reachable

**Verify controller connectivity from the host:**

```bash
curl -k https://192.168.1.1  # -k skips TLS verification
```

If this fails, the issue is network routing, not UniMap.

---

## "Controller unreachable" error in the UI

The backend cannot reach your UniFi controller. Common causes:

| Cause | Fix |
|-------|-----|
| Wrong `UNIFI_HOST` IP | Check the IP in UniFi app and update `.env` |
| Controller on a different VLAN | Ensure the Docker host has a route to the controller's subnet |
| Controller port blocked by firewall | Allow TCP 443 from Docker host to controller |
| Missing `https://` prefix | `UNIFI_HOST` must include the protocol: `https://192.168.1.1` |

---

## Login fails with correct credentials

UniFi OS uses **local accounts** for API authentication. Cloud/Ubiquiti SSO accounts are not supported.

1. In the UniFi Network Application, go to **Settings → Admins**
2. Create or identify a **local account** (not one linked to a Ubiquiti cloud account)
3. Use that account's username and password in `.env`

---

## "Invalid CSRF token" or 403 errors in backend logs

The session may have expired or been invalidated. The backend automatically re-authenticates on 401 responses, but some controller configurations may return 403 instead.

Try restarting the backend container:

```bash
docker-compose restart backend
```

---

## Graph appears but no clients are shown

Clients only appear if they are **currently active** (associated to an AP or with a recent DHCP lease). UniFi's `/stat/sta` endpoint returns only currently connected clients.

- Check the UniFi app to confirm clients are shown as connected there.
- Clients that are "known" but not currently active will not appear.

---

## Graph is very small or off-screen

Click the **fit** button (⊡ icon, top-left of the graph area) to animate the camera to fit all nodes into view.

If no fit button is visible, try zooming out with the scroll wheel.

---

## Graph keeps jumping/restarting every 30 seconds

This is the expected behaviour if the topology changes on each refresh (devices appear/disappear, client counts change). If it feels excessive, you can increase the refresh interval:

```dotenv
REFRESH_INTERVAL_MS=60000  # 60 seconds
```

The graph only does a full simulation restart when the topology structure changes. If the same devices are always present, only traffic rates update in-place.

---

## Labels overlapping or missing

This can happen if the browser window is very small. Try:
- Zooming out (scroll wheel) to give nodes more space
- Making the browser window larger
- Using the fit button to reset the view

---

## Docker build fails

**"No space left on device":**

```bash
docker system prune -f
```

**"Cannot connect to the Docker daemon":**

Make sure Docker Desktop is running.

**Base image pull fails:**

Check your internet connection. The build needs to pull `python:3.11-slim` and `nginxinc/nginx-unprivileged:1.27-alpine`.

---

## Port 3000 already in use

Something else is using port 3000. Either stop the other process or change the port in `docker-compose.yml`:

```yaml
frontend:
  ports:
    - "3001:8080"   # change 3000 to 3001
```

Then access UniMap at http://localhost:3001.

---

## Backend port 8000 is accessible from other machines

By default, port `8000` is bound to `127.0.0.1` only. If you see it bound to `0.0.0.0`, check your `docker-compose.yml`:

```yaml
ports:
  - "127.0.0.1:8000:8000"   # correct — localhost only
```

---

## SSL verification error in backend logs

If you set `UNIFI_VERIFY_SSL=true` but your controller uses a self-signed certificate, the backend will fail to connect with an SSL error.

Either:
- Set `UNIFI_VERIFY_SSL=false` (default — accepts self-signed certs), or
- Add a valid certificate to your UniFi OS controller via **Settings → System → Advanced → SSL Certificate**

---

## Demo page not working

The demo is a standalone HTML file — open it directly in a browser:

```bash
open frontend/demo.html
```

If opened via Docker (`http://localhost:3000/demo.html`), make sure the containers are running. No backend connection is needed for demo mode.

---

## Checking logs

```bash
# All logs
docker-compose logs -f

# Backend only
docker-compose logs -f backend

# Frontend (nginx access/error log)
docker-compose logs -f frontend
```

---

## Getting help

Open an issue at [github.com/cameronclans/unimap/issues](https://github.com/cameronclans/unimap/issues) and include:
- Your `docker-compose logs backend` output (redact credentials)
- Your controller model and firmware version
- What you see vs. what you expect
