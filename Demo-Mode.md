# Demo Mode

UniMap includes a fully self-contained demo page that runs entirely in the browser with no backend or controller required. It's useful for:

- Trying out the UI before setting up a controller connection
- Sharing screenshots or walkthroughs
- Frontend development and testing

---

## Running the demo

Open `frontend/demo.html` directly in your browser — no server needed:

```bash
open frontend/demo.html          # macOS
xdg-open frontend/demo.html      # Linux
# or just drag the file into your browser
```

Or, if the Docker stack is running, navigate to:

```
http://localhost:3000/demo.html
```

---

## What the demo contains

The demo simulates a realistic home network with:

**Infrastructure (7 devices)**

| Device | Type | Model |
|--------|------|-------|
| Dream Machine SE | Gateway | UDMSE |
| Switch 24 PoE | Switch | US-24-250W |
| Switch 8 | Switch | US-8-60W |
| U6 Pro (living room) | AP | U6-Pro |
| U6 Lite (bedroom) | AP | U6-Lite |
| U6 Mesh (garden) | AP | U6-Mesh |
| U6 LR (office) | AP | U6-LR |

**Clients (44 devices)**

Clients are spread across three SSIDs:
- `Demo-5G` — primary 5 GHz network
- `Demo-IoT` — IoT devices on a separate SSID
- `Demo-Guest` — guest network

Device types include MacBooks, iPhones, iPads, smart TVs, smart speakers, home automation hubs, game consoles, and more.

**Traffic simulation**

Traffic rates vary sinusoidally over time so the particle animation stays lively. Each device has a base rate with a phase offset, simulating natural network activity patterns throughout the day.

---

## How demo mode works

`demo.html` is a copy of `index.html` with two additions at the top:

```html
<script>
  window.DEMO_MODE = true;
</script>
```

And a `window.DEMO_DATA()` function that returns a topology object in the same format as the real `/api/topology` response.

In `app.js`, the `IS_DEMO` flag checks for `window.DEMO_MODE`:

```js
const IS_DEMO = !!window.DEMO_MODE;
```

When `IS_DEMO` is true:
- `loadConfig()` skips the API call and sets `REFRESH_MS = 5000` (5 second refresh for livelier traffic animation)
- `fetchAndRender()` calls `window.DEMO_DATA()` instead of fetching from the backend
- The demo badge is shown in the header

---

## Demo badge

A `DEMO` badge appears in the top-right corner of the header when running in demo mode, so it's always clear the data is not live.

---

## Customising the demo data

The demo data is defined in `frontend/demo.html`. To modify it:

1. Find the `RAW_CLIENTS` array — each entry is one client device
2. Find the infrastructure `DEVICES` array — each entry is a switch, AP, or gateway
3. Modify the `wave(base, phase, amp)` calls in `window.DEMO_DATA()` to adjust traffic patterns

The `wave` function generates a sinusoidal value:

```js
function wave(base, phase, amp) {
  return Math.round(base + amp * Math.sin(Date.now() / 30000 + phase));
}
```

- `base` — average rate in bytes/sec
- `phase` — offset so different devices peak at different times
- `amp` — how much the rate varies up/down
