# Security

## Intended deployment model

UniMap is designed to run **inside a trusted private LAN** alongside a UniFi Dream Machine or other UniFi OS device. It is **not** hardened for direct internet exposure.

The attack surface it is designed to defend against:
- Accidental exposure to other LAN segments (e.g. an IoT VLAN)
- Browser-based attacks against users who have the dashboard open
- Credential leakage through misconfiguration

For deployments beyond a home LAN, see [Additional hardening](#additional-hardening) below.

---

## Security measures in place

### Credentials

- UniFi credentials (`UNIFI_HOST`, `UNIFI_USERNAME`, `UNIFI_PASSWORD`) are stored **only** in environment variables on the backend container.
- They are **never** sent to the browser and **never** logged.
- The `/api/config` endpoint does not expose the controller host or any credentials.
- Use a `.env` file not committed to git: `chmod 600 .env`

### CORS

- The `ALLOWED_ORIGINS` environment variable restricts which browser origins can call the API.
- Defaults to localhost only.
- **Never set `ALLOWED_ORIGINS=*` in production.**

```dotenv
ALLOWED_ORIGINS=https://dashboard.example.com
```

### HTTP security headers (nginx)

All responses include:

| Header | Value |
|--------|-------|
| `X-Frame-Options` | `SAMEORIGIN` |
| `X-Content-Type-Options` | `nosniff` |
| `X-XSS-Protection` | `1; mode=block` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Content-Security-Policy` | Scripts: self + D3 CDN only; styles: self + inline (required by D3); images: self |

### Rate limiting

nginx rate-limits `/api/` to **20 requests/second per IP** with a burst of 40. Requests over the burst return HTTP `429`.

### Non-root containers

- **Backend** runs as `appuser` (UID 1000) — not root.
- **Frontend** uses `nginxinc/nginx-unprivileged` which runs as a non-root user on port `8080` by default.

### Network isolation

- The backend port `8000` is bound to `127.0.0.1` only — not accessible from other machines on the network.
- Both containers share an isolated Docker bridge network (`unimap`). The backend is not reachable from outside this network except via the nginx proxy.

### Error handling

- All `/api/*` routes catch exceptions and return generic error messages to clients.
- Full exception details are logged server-side only and never returned to the browser.

### Startup validation

- The app exits immediately at startup with a clear error if `UNIFI_HOST`, `UNIFI_USERNAME`, or `UNIFI_PASSWORD` are not set.

### TLS to controller

- UniFi Dream Machines ship with self-signed certificates. UniMap accepts these by default (`UNIFI_VERIFY_SSL=false`).
- A warning is logged at startup when verification is disabled.
- Set `UNIFI_VERIFY_SSL=true` if you add a valid certificate to your controller.

---

## Known trade-offs

| Item | Status | Notes |
|------|--------|-------|
| SSL verification disabled | ⚠️ By design | Necessary for UniFi self-signed certs. Set `UNIFI_VERIFY_SSL=true` if you have a valid cert. |
| No API authentication | ⚠️ Acceptable for LAN | All `/api/*` endpoints are unauthenticated. See [API authentication](#api-authentication) below if needed. |
| No frontend TLS | ⚠️ By design for LAN | Use a reverse proxy for HTTPS — see [Enabling HTTPS](#enabling-https). |

---

## Enabling HTTPS

The simplest approach for a home lab is a **reverse proxy** in front of UniMap:

```
Browser → Caddy / Traefik (TLS termination) → UniMap :3000
```

[Caddy](https://caddyserver.com) auto-provisions a TLS certificate with a single config line:

```
your.domain.local {
    reverse_proxy localhost:3000
}
```

---

## API authentication

If you need to restrict who can access the API (e.g. exposing UniMap on a semi-trusted VLAN), add an API key check to the backend:

```python
# backend/main.py
from fastapi.security import APIKeyHeader
from fastapi import Security

API_KEY = os.getenv("API_KEY", "")
_key_header = APIKeyHeader(name="X-API-Key", auto_error=False)

async def require_api_key(key: str = Security(_key_header)):
    if API_KEY and key != API_KEY:
        raise HTTPException(403, "Invalid API key")
```

Then set `API_KEY=<random-secret>` in your `.env` and pass `X-API-Key: <secret>` from the frontend by adding it to the `fetch` headers in `app.js`.

---

## Additional hardening

For deployments beyond a home LAN:

1. **Put a TLS-terminating reverse proxy in front** (Caddy, Traefik, or nginx)
2. **Add API key authentication** (see above)
3. **Restrict network access** — place UniMap on its own VLAN or Docker network
4. **Enable `UNIFI_VERIFY_SSL=true`** after adding a valid certificate to your UniFi controller
5. **Set `ALLOWED_ORIGINS`** to your specific domain
6. **Review Dependabot PRs** weekly to keep base images and Python packages current

---

## Automated dependency updates

[Dependabot](https://github.com/cameronclans/unimap/blob/main/.github/dependabot.yml) is configured to open weekly PRs (every Monday) for:

- Python packages (`backend/requirements.txt`)
- Docker base images (`backend/Dockerfile`, `frontend/Dockerfile`)

---

## Reporting a vulnerability

Open a [GitHub issue](https://github.com/cameronclans/unimap/issues) marked **[SECURITY]**. For sensitive findings, include only enough detail to describe the class of vulnerability and contact via the profile for a private channel.
