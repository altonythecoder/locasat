# 🌌 locaSAT: Real-Time 3D Satellite Tracker & Ground Control Station

![locaSAT Interface](ui.png)

> *A real-time 3D satellite tracking and Ground Control Station (GCS) web application powered by FastAPI, WebSockets, Skyfield, SGP4, and CesiumJS.*

[![YouTube Demo](https://img.shields.io/badge/YouTube-Demo%20Video-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/Nw7Qy0h5A4c)

---

## 🎓 Project Overview

**locaSAT** is a real-time satellite tracking and Ground Control Station (GCS) application designed to visualize, monitor, and analyze satellite orbits in an interactive 3D environment.

The application combines high-performance orbital propagation algorithms with real-time WebSocket communication and CesiumJS-based 3D visualization. It supports both individual satellite tracking and large-scale constellation monitoring, including **Starlink, OneWeb, Iridium NEXT, Planet Labs, and space stations**.

Users can monitor satellite positions in real time, control simulation time, analyze satellite visibility from selected ground stations, and visualize orbital motion through an interactive 3D globe.

---

## 🚀 Key Features

### 🛰️ Orbital Propagation & Satellite Catalog Management

- **Vectorized SGP4 Propagation:** Utilizes `sgp4.api.SatrecArray` and Skyfield to efficiently propagate satellite orbital states and transform coordinates for visualization.
- **Individual Satellite Tracking:** Supports tracking individual satellites using their unique NORAD Catalog ID.
- **Constellation Monitoring:** Provides grouped tracking for major satellite constellations and orbital regimes:
  - Starlink
  - OneWeb
  - Iridium NEXT
  - Planet Labs
  - Space Stations
  - LEO (Low Earth Orbit)
  - MEO (Medium Earth Orbit)
  - GEO (Geostationary Earth Orbit)
  - All Satellites
- **TLE Data Management:** Retrieves Two-Line Element (TLE) data from external sources and maintains local backups.
- **Caching & Fallback Mechanism:** Implements a local TLE cache with a 12-hour TTL, automatically removing incomplete constellation cache files during startup.
- **Offline Fallback Support:** Uses cached orbital elements or built-in ISS TLE data when live data sources are unavailable.

### 🌍 CesiumJS Ground Control Station (GCS)

- **Interactive 3D Globe:** Hardware-accelerated 3D Earth visualization powered by CesiumJS.
- **Map Imagery Layers:** Supports multiple selectable basemaps:
  - ESRI World Imagery
  - ESRI Dark Gray
  - CartoDB Dark Matter
- **Satellite Visualization:** Displays individual satellites and large constellations on an interactive 3D Earth.
- **Ground Station Integration:** Includes predefined ground stations and observatories:
  - DAG
  - TÜBİTAK TUG
  - Kandilli
  - Ulupınar
  - Ege
  - Ahlatlıbel
  - Istanbul
  - Sakarya
- **Custom Ground Station Coordinates:** Allows users to enter custom latitude, longitude, and altitude values.
- **Browser Geolocation:** Supports GPS-based location detection through the browser.
- **Topocentric Look-Angle Calculations:** Computes:
  - Azimuth (°)
  - Elevation (°)
  - Slant Range (km)
- **Ground-Based Satellite Observation:** Determines satellite visibility and relative positioning from the selected ground station.

### ⏱️ Simulation Clock & Time Control

- **Real-Time Mode:** Synchronizes satellite visualization with the current simulation time.
- **Pause & Resume:** Allows users to pause and continue orbital simulations.
- **Time Reversal:** Supports backward orbital simulation.
- **Fast-Forward:** Allows accelerated orbital playback.
- **Variable Simulation Speed:** Supports simulation rates ranging from **-240x to +240x**.
- **Server Clock Synchronization:** Maintains synchronization between backend simulation time and frontend visualization.

### ⚡ Real-Time WebSocket Communication

- **Asynchronous Data Streaming:** Uses FastAPI WebSockets to deliver continuous orbital updates.
- **Single Satellite Streaming:** Provides individual satellite telemetry at approximately 0.2-second intervals.
- **Constellation Streaming:** Delivers constellation position frames at approximately 0.25-second intervals.
- **Client-Side Interpolation:** Uses consecutive orbital frames (`t0` and `t1`) to generate smooth satellite movement.
- **Bidirectional Communication:** Enables the frontend to send simulation control commands and ground station updates to the backend.

---

## 🏗️ System Architecture & Technology Stack

### Backend

- **Python 3.11**
- **FastAPI** – Asynchronous web framework and API management.
- **Uvicorn** – ASGI server.
- **WebSockets** – Real-time bidirectional communication.
- **Skyfield** – Astronomical and orbital coordinate transformations.
- **SGP4** – Satellite orbital propagation.
- **NumPy** – Numerical computation and vectorized operations.
- **Pydantic** – Data validation and structured schemas.

### Frontend

- **HTML5** – Application structure.
- **CSS3** – Interface styling and responsive layout.
- **JavaScript** – Client-side application logic.
- **CesiumJS v1.115** – Interactive 3D globe and satellite visualization.

### Deployment & Data Management

- **Docker**
- **Docker Compose**
- **Local TLE Cache (`tle_backup/`)**

---

## 💻 Installation & Usage

### Prerequisites

Before running locaSAT, make sure the following software is installed:

- Docker & Docker Compose (for containerized deployment).
- Python 3.11 or newer (for local installation).
- Git.

### Method 1: Docker Compose (Recommended)

**1. Clone the repository**

```bash
git clone https://github.com/altonythecoder/locasat-location.leosat.git
```

**2. Navigate to the project directory**

```bash
cd locasat-location.leosat
```

**3. Build and start the application**

```bash
docker compose up --build
```

**4. Open the application**

Navigate to the following address in your browser:

```text
http://localhost:8000
```

### Method 2: Local Python Setup

**1. Clone the repository**

```bash
git clone https://github.com/altonythecoder/locasat-location.leosat.git
```

**2. Navigate to the project directory**

```bash
cd locasat-location.leosat
```

**3. Create a virtual environment**

```bash
python -m venv .venv
```

**4. Activate the virtual environment**

Windows:

```bash
.venv\Scripts\activate
```

Linux / macOS:

```bash
source .venv/bin/activate
```

**5. Install dependencies**

```bash
pip install -r requirements.txt
```

**6. Start the FastAPI server**

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

**7. Access the application**

```text
http://localhost:8000
```

---

## 🔌 WebSocket API & Communication

locaSAT uses WebSocket endpoints to provide continuous satellite telemetry and constellation position updates.

### 1. Individual Satellite Tracking

**Endpoint:**

```text
/ws/orbit/{norad_id}
```

Streams real-time telemetry for an individual satellite relative to the currently selected ground station.

**Telemetry Data:**

| Parameter | Description |
|---|---|
| `timestamp_utc` | UTC timestamp of the orbital state |
| `latitude` | Satellite geodetic latitude |
| `longitude` | Satellite geodetic longitude |
| `altitude_km` | Satellite altitude in kilometers |
| `azimuth_deg` | Topocentric azimuth angle |
| `elevation_deg` | Topocentric elevation angle |
| `distance_km` | Ground station-to-satellite range |
| Next Position | Subsequent orbital position |

### 2. Constellation Tracking

**Endpoint:**

```text
/ws/constellation/{group_name}
```

Streams orbital position frames for selected satellite groups and constellations.

**Frame Structure:**

- `t0`: Initial simulation timestamp.
- `t1`: Subsequent simulation timestamp.
- `sats`: Satellite position arrays.
- `names`: Satellite names, provided in the initial frame.

Each satellite position contains:

```text
[lon0, lat0, alt0_km, lon1, lat1, alt1_km]
```

If a satellite position is unavailable, its corresponding entry may be `null`.

### 3. Client-to-Server Control Messages

**Simulation Time and Playback Control**

```json
{
  "sim_time": "2026-07-23T10:00:00.000Z",
  "rate": -240,
  "paused": false
}
```

**Return to Live Simulation Mode**

```json
{
  "sim_time": null
}
```

**Update Ground Station Coordinates**

```json
{
  "station": {
    "lat": 39.7788,
    "lon": 41.2281,
    "alt_m": 3170
  }
}
```

---

## ⚙️ Configuration

locaSAT supports optional environment variables for external data access, caching, and runtime configuration.

These variables can be defined in a `.env` file or directly in the container environment.

```env
SPACETRACK_USER=your_email@example.com
SPACETRACK_PASS=your_password

TLE_CACHE_DIR=tle_backup

PYTHONUNBUFFERED=1
```

**Configuration Parameters:**

| Variable | Description |
|---|---|
| `SPACETRACK_USER` | Space-Track account email |
| `SPACETRACK_PASS` | Space-Track account password |
| `TLE_CACHE_DIR` | Local directory for TLE caching |
| `PYTHONUNBUFFERED` | Enables unbuffered Python output |

---

## 📡 Supported Satellite Systems & Orbital Regimes

locaSAT is designed to support both individual satellite monitoring and large-scale orbital constellation visualization.

| Category | Description |
|---|---|
| Starlink | SpaceX broadband satellite constellation |
| OneWeb | Global broadband satellite constellation |
| Iridium NEXT | Global satellite communications constellation |
| Planet Labs | Earth observation satellite fleet |
| Space Stations | Orbital research and crewed platforms |
| LEO | Low Earth Orbit |
| MEO | Medium Earth Orbit |
| GEO | Geostationary Earth Orbit |

---

## ⚠️ Disclaimer & Copyright

### Intended Use

This project is developed for **educational, scientific research, and satellite visualization purposes**. It is not intended for operational flight dynamics, collision avoidance decisions, or safety-critical space operations.

### Data Sources & Accuracy

Orbital state calculations depend on externally provided Two-Line Element (TLE) datasets and the accuracy limitations of the SGP4 propagation model. Satellite position accuracy may also be affected by TLE age, external data availability, and client-server clock synchronization.

### Copyright

Copyright (c) 2026 Altay ÇAVUŞ. All rights reserved.

Unauthorized copying, modification, or distribution of this software is prohibited unless explicitly permitted by the copyright holder.

---

**Developed by Altay Cavus**  
*locaSAT — Real-Time 3D Satellite Tracking & Ground Control Station*
