# Configuration

All configuration is done via environment variables in the `.env` file (never committed to git). Copy `.env.example` to get started:

```bash
cp .env.example .env
chmod 600 .env
```

---

## Required variables

These three must be set — UniMap exits immediately at startup if any are missing.

| Variable | Example | Description |
|----------|---------|-------------|
| `UNIFI_HOST` | `https://192.168.1.1` | Full URL of your UniFi OS controller, including `https://`. Use the IP address or hostname. |
| `UNIFI_USERNAME` | `admin` | Username of a local UniFi OS account. SSO/Ubiquiti cloud accounts are not supported. |
| `UNIFI_PASSWORD` | `s3cr3t` | Password for the above account. |

---

## Optional variables

| Variable | Default | Description |
|----------|---------|-------------|
| `UNIFI_SITE` | `default` | Site name in the UniFi Network Application. Almost always `default` unless you have a multi-site setup. |
| `UNIFI_VERIFY_SSL` | `false` | Set to `true` to verify the controller's TLS certificate. Leave `false` for Dream Machines using their default self-signed cert. |
| `REFRESH_INTERVAL_MS` | `30000` | How often (in milliseconds) the frontend polls the backend for topology updates. Minimum recommended: `10000`. |
| `ALLOWED_ORIGINS` | `http://localhost:3000,http://localhost:8080` | Comma-separated list of browser origins permitted to call the API (CORS). Only change this if serving UniMap from a custom domain. |

---

## Complete `.env` example

```dotenv
# ---------------------------------------------------------------
# UniFi controller credentials  (ALL REQUIRED)
# ---------------------------------------------------------------
UNIFI_HOST=https://192.168.1.1
UNIFI_USERNAME=admin
UNIFI_PASSWORD=your_password_here

# Site name — almost always "default"
UNIFI_SITE=default

# Set to true only if your controller has a valid (non-self-signed) TLS certificate
UNIFI_VERIFY_SSL=false

# Frontend polling interval in milliseconds
REFRESH_INTERVAL_MS=30000

# Comma-separated list of browser origins allowed to call the API
# WARNING: never set this to "*" in production
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:8080
```

---

## Finding your controller IP

- Open the UniFi mobile app → **Devices** — the Dream Machine IP is shown there.
- Check your router's DHCP leases for a device named `UniFi Dream Machine`.
- Default gateway IP is usually `192.168.1.1` or `192.168.0.1`.

## Using a hostname instead of an IP

If your Dream Machine has a stable hostname (e.g. via local DNS):

```dotenv
UNIFI_HOST=https://unifi.home.arpa
```

Make sure the hostname resolves from inside the Docker container (i.e. from the host's DNS).

---

## Multi-site setups

If you manage multiple sites, set `UNIFI_SITE` to the slug of the site you want to visualise. Site slugs are visible in the UniFi Network Application URL:

```
https://192.168.1.1/network/site/my-site-name/...
                                  ^^^^^^^^^^^^
```

---

## Credentials security

- Credentials are passed only to the **backend** container and never forwarded to the browser.
- They are never logged (the request logger masks the `/api/auth/login` body).
- Restrict the `.env` file permissions: `chmod 600 .env`.
- For production deployments consider Docker secrets instead of an env file.
