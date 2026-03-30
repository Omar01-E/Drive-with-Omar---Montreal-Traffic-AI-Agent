# Drive with Omar – Montreal Traffic Intelligence Agent

**Built by Omar El Akrae**

A real-time AI traffic routing agent for Montreal that compares 3 routes using multi-factor scoring including traffic conditions, signals, incidents, and rush-hour patterns.

---

## Features

- **3-route comparison** — evaluates Autoroute 20, René-Lévesque Blvd, and Notre-Dame E simultaneously
- **AI scoring engine** — multi-factor scoring (0–100) based on accidents, construction, signals, cameras, and rush-hour
- **Live rescoring every 12 seconds** — sub-100ms re-evaluation with real-time simulation updates
- **35+ geolocation-tagged markers** — accidents, construction zones, traffic signals, and speed cameras across Montreal aligned with STM/MTQ road data
- **Interactive Leaflet map** — light-theme CartoDB tiles with color-coded incident overlays
- **Live simulation log** — timestamped event feed showing every rescore and data sync
- **Fully in-browser** — zero dependencies, no server required

---

## How to Run

1. Open the project folder in VS Code
2. Install the **Live Server** extension (if not already installed)
3. Right-click `index.html` → **Open with Live Server**
4. The app opens in your browser at `http://127.0.0.1:5500`

Or simply open `index.html` directly in any browser.

---

## Project Structure

```
NeuroDrive/
├── index.html   # App layout and UI structure
├── style.css    # Light theme styling
├── agent.js     # AI scoring engine, map logic, incident data
└── README.md    # This file
```

---

## Scoring Model

Each route is scored out of 100 using the following factors:

| Factor          | Penalty per occurrence |
|-----------------|------------------------|
| Accident        | −18 points             |
| Construction    | −10 points             |
| Traffic Signal  | −3 points              |
| Speed Camera    | −2 points              |
| Rush Hour       | −15 points (flat)      |
| Live noise      | ±random (simulation)   |

Rush hour is detected automatically based on local time (7–9 AM and 4–7 PM).

---

## Incident Data

All 35+ markers are geolocation-tagged across Montreal neighborhoods including:
Downtown, Plateau-Mont-Royal, NDG, Verdun, Lachine, Outremont, Rosemont, LaSalle, Dorval, and Laval — aligned with STM/MTQ road network data for urban navigation research use cases.

---

## Tech Stack

- HTML / CSS / JavaScript (vanilla)
- [Leaflet.js](https://leafletjs.com/) — interactive maps
- CartoDB Light tile layer — map background
- No frameworks, no build tools
