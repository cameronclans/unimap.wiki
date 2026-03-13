# Visualization

UniMap uses **D3.js v7** to render an interactive force-directed graph of your network topology.

---

## Graph layout

The graph uses D3's `forceSimulation` with several forces working together:

| Force | Purpose |
|-------|---------|
| `forceLink` | Keeps connected nodes at a target distance |
| `forceManyBody` | Repels nodes from each other to prevent overlap |
| `forceCenter` | Pulls the whole graph toward the centre of the SVG |
| `forceY` (hierarchy) | Pushes nodes toward a Y position based on their role, creating a natural top-down hierarchy |
| `forceCollide` | Prevents nodes from overlapping (accounts for node radius + label space) |

### Hierarchy levels

Nodes settle into vertical bands based on their type:

```
Top        ──── Gateway (Dream Machine)
                      │
Middle     ──── Switches
                      │
Lower      ──── Access Points
                      │
Bottom     ──── Client Groups
```

This is achieved with `d3.forceY` targeting different Y values per type, allowing organic horizontal spread while maintaining a readable tree structure.

---

## Node types

| Type | Colour | Icon | Represents |
|------|--------|------|------------|
| `gateway` | Orange `#f97316` | ⬡ | Dream Machine / gateway router |
| `switch` | Yellow `#eab308` | ■ | Managed switches |
| `ap` | Green `#22c55e` | ▲ | Access points |
| `client_group` | Blue `#3b82f6` | ● | Group of clients on one device |
| `client` | Light blue `#93c5fd` | ● | Individual client (when group is expanded) |

---

## Client groups

To keep the graph readable with 50–200+ clients, all clients connected to the same AP or switch are collapsed into a single **client group** node. The group node shows:

- Number of clients (e.g. "12 clients")
- Combined current TX/RX rate
- Combined 24h traffic totals

**Expanding a group:** Click a client_group node to expand it into individual client nodes. Click the group node again (or click elsewhere) to collapse.

---

## Animated particles

Data flow is visualised as particles travelling along the graph edges. The particle system:

- Runs continuously via `d3.timer`
- Particle speed is proportional to the current traffic rate on that link
- Particles travel from child to parent (uplink direction) for TX traffic, and parent to child for RX
- Higher traffic = more particles, faster movement
- Colour matches the source node type

This gives an at-a-glance sense of which parts of the network are busy.

---

## Interaction

### Zoom and pan

- **Scroll / pinch:** Zoom in and out
- **Click and drag (background):** Pan the graph
- **Fit button:** Animates the camera to fit all nodes into view

### Node interaction

- **Hover:** Shows a tooltip with the node name and key stats
- **Click infrastructure node:** Opens the detail panel (right side) with full stats
- **Click client_group node:** Expands/collapses the group

### Detail panel

Clicking a device node opens a panel showing:

**Gateway:**
- WAN IP, uptime, firmware version
- CPU and memory usage
- Current WAN TX/RX rates
- 24h TX/RX totals (bar chart)

**Switch:**
- Port count, uptime
- CPU and memory usage
- Connected client count

**Access Point:**
- Radio table: band, channel, TX power, client count per radio
- Uptime, firmware
- Current TX/RX rates

**Client Group:**
- List of individual clients with hostname, IP, signal strength, SSID, and current rates
- Wired vs wireless indicator

---

## Smart refresh

On each polling cycle, `redraw()` compares the current topology signature (sorted list of node IDs) against the previous one:

- **Topology unchanged** (same devices, same groups): Traffic rates and particle speeds are patched in-place on the existing D3 simulation without restarting. The graph stays visually stable.
- **Topology changed** (device added/removed, client group count changed): Full simulation restart with new nodes and links.

This prevents the graph from jumping around on every 30-second refresh.

---

## Performance notes

- The simulation's `alphaDecay` is tuned so it settles within ~3 seconds after a full restart.
- `velocityDecay` is set high (0.45) to damp oscillation quickly.
- Client groups keep the node count in the graph small regardless of how many actual clients you have — a network with 200 clients and 5 APs produces only ~12 nodes in the graph.
