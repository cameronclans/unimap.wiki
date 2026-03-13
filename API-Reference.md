# API Reference

The backend exposes a REST API on port `8000` (proxied through nginx at `/api/`). All endpoints return JSON and are read-only — UniMap never modifies your UniFi configuration.

Base URL (via nginx): `http://localhost:3000/api`  
Direct backend URL: `http://localhost:8000/api` (localhost only)

---

## GET /api/health

Returns the application health and controller connectivity status.

**Response**

```json
{
  "status": "ok",
  "controller": {
    "reachable": true,
    "wan": {
      "status": "Connected",
      "tx_bytes_r": 12400,
      "rx_bytes_r": 45000
    },
    "lan": {
      "num_adopted": 7,
      "num_disconnected": 0,
      "num_pending": 0
    },
    "alerts": 0
  }
}
```

If the controller is unreachable, `controller.reachable` is `false` and the other fields are absent. HTTP status is still `200` — use the `reachable` field to check connectivity.

---

## GET /api/topology

Returns the full network graph ready for D3.js rendering.

**Response**

```json
{
  "nodes": [
    {
      "id": "aa:bb:cc:00:00:01",
      "type": "gateway",
      "name": "Dream Machine SE",
      "model": "UDMSE",
      "ip": "192.168.1.1",
      "cpu_pct": 12,
      "mem_pct": 48,
      "uptime": 1209600,
      "tx_bytes_r": 45000,
      "rx_bytes_r": 12400
    },
    {
      "id": "aa:bb:cc:00:00:03",
      "type": "ap",
      "name": "U6 Pro",
      "model": "U6-Pro",
      "ip": "192.168.1.3",
      "radios": [
        { "band": "2.4 GHz", "channel": 6, "clients": 3 },
        { "band": "5 GHz",   "channel": 36, "clients": 9 }
      ]
    },
    {
      "id": "group:aa:bb:cc:00:00:03",
      "type": "client_group",
      "parent_mac": "aa:bb:cc:00:00:03",
      "count": 12,
      "tx_bytes": 9200000,
      "rx_bytes": 31000000,
      "tx_bytes_r": 8200,
      "rx_bytes_r": 22000
    }
  ],
  "links": [
    { "source": "aa:bb:cc:00:00:02", "target": "aa:bb:cc:00:00:01" },
    { "source": "group:aa:bb:cc:00:00:03", "target": "aa:bb:cc:00:00:03" }
  ],
  "clients": [
    {
      "mac": "c0:ee:fb:10:01:01",
      "hostname": "MacBook-Pro",
      "ip": "192.168.10.11",
      "is_wired": false,
      "ap_mac": "aa:bb:cc:00:00:03",
      "essid": "Demo-5G",
      "signal": -52,
      "tx_bytes_r": 12400,
      "rx_bytes_r": 3200,
      "uptime": 302400
    }
  ],
  "stats": {
    "wan_tx_bytes_r": 45000,
    "wan_rx_bytes_r": 12400,
    "num_devices": 7,
    "num_clients": 44
  }
}
```

**Node fields**

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Device MAC address, or `group:{mac}` for client groups |
| `type` | string | `gateway`, `switch`, `ap`, or `client_group` |
| `name` | string | Friendly name from UniFi or model fallback |
| `model` | string | UniFi model code (e.g. `UDMSE`, `U6-Pro`) |
| `ip` | string | Management IP address |
| `cpu_pct` | number | CPU usage percentage (gateways/switches) |
| `mem_pct` | number | Memory usage percentage (gateways/switches) |
| `uptime` | number | Uptime in seconds |
| `tx_bytes_r` | number | Current TX rate in bytes/sec |
| `rx_bytes_r` | number | Current RX rate in bytes/sec |
| `radios` | array | AP radio info (band, channel, client count) |
| `count` | number | Number of clients in group |

---

## GET /api/devices

Returns the raw list of managed infrastructure devices (switches, APs, gateways) directly from the UniFi API with minimal transformation.

**Response**

```json
{
  "devices": [ { ...raw UniFi device object... } ]
}
```

Useful for debugging or building custom integrations.

---

## GET /api/clients

Returns the raw list of currently active clients.

**Response**

```json
{
  "clients": [ { ...raw UniFi client object... } ]
}
```

---

## GET /api/stats/24h

Returns hourly aggregated TX/RX byte totals for the past 24 hours across the entire site.

**Response**

```json
{
  "hourly": [
    { "time": 1710288000, "tx_bytes": 1200000000, "rx_bytes": 4500000000 },
    { "time": 1710291600, "tx_bytes": 980000000,  "rx_bytes": 3800000000 },
    ...
  ]
}
```

Each entry covers one hour. `time` is a Unix timestamp (seconds).

---

## GET /api/config

Returns non-sensitive runtime configuration used by the frontend on startup.

**Response**

```json
{
  "refresh_interval_ms": 30000
}
```

Note: The controller host, credentials, and other sensitive values are never included in this response.

---

## Error responses

All error responses have the same shape:

```json
{
  "detail": "Controller unreachable"
}
```

Full error details (stack traces, internal messages) are logged server-side only and never returned to the client.

| HTTP Status | Meaning |
|-------------|---------|
| `200` | Success |
| `503` | Backend could not reach the UniFi controller |
| `500` | Internal server error |

---

## Rate limiting

The nginx proxy enforces **20 requests/second per IP** with a burst allowance of 40. Requests exceeding the burst return HTTP `429`.
