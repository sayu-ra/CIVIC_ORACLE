# CIVIC ORACLE v2.0 — Smart City Sentinel Ecosystem

A fully self-contained, single-file smart city command dashboard.

## 🚀 How to Run

**Simply open `index.html` in any modern browser.** No server, no build tools, no API keys required.

```
double-click index.html
```

Or serve locally:
```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

## 📦 What's Inside

All functionality is embedded in a single `index.html` file:
- **Leaflet.js** (CDN) — Dark city map with CartoDB tiles (no API key needed)
- **Leaflet.heat** (CDN) — Accident density heatmap layer
- **Chart.js** (CDN) — Line graph + bar chart for traffic analytics
- **Google Fonts** (CDN) — Orbitron, Rajdhani, Share Tech Mono

## 🗂 Modules

| Module | Description |
|--------|-------------|
| 🗺 **Command Center** | Live Leaflet map with threat markers, accident markers, sensor nodes, heatmap toggle |
| 🔊 **Acoustic Feed** | Real-time log of gunshot / explosion / scream / crash events with dB + confidence score |
| 🚦 **Traffic Analytics** | 24hr line chart, category bar chart, incident log |
| 🗳 **Civic Planning** | Quadratic Voting (cost = votes²) with live funding progress bars |
| 📡 **City News Hub** | Categorized local intelligence feed |
| 🆘 **Emergency Help** | One-click dispatch buttons, emergency contacts, evacuation routes |

## ⚙️ Simulation Engine

Events auto-generate every **30–60 seconds**:
- Acoustic anomalies trigger a full-screen flashing alert banner
- Accidents populate the map and update all charts in real time
- News ticker dynamically updates with latest incident data

## 🎮 Features

- **Quadratic Voting Math** — `cost = votes²` strictly enforced with live credit tracking
- **Heatmap Toggle** — Accident density visualization on the map
- **Sensor Node Toggle** — Show/hide 12 acoustic sensor locations
- **Drone Dispatch** — Clicking "Launch Drone Scout" places an animated 🚁 on the map
- **Alert Overlay** — Full-screen red flash + banner on acoustic event detection
- **Live Ticker** — Scrolling news feed at bottom, dynamically updated

## 🎨 Design

Military command center aesthetic: dark navy background, cyan/amber/red accent system,
scanline overlay, grid background, Orbitron display font, Share Tech Mono data font.
