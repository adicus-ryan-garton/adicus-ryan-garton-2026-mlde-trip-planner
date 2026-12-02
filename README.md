# Band Tour Planner v1.0

_Updated 2026.12.01_

Band Tour Planner is designed to assist touring musicians and crews with long-distance travel planning. 
The application calculates routes, estimates travel times, schedules recommended breaks, and provides 
turn-by-turn directions divided into manageable driving sections.

Version 1.0 focuses on routing, maps, directions, and break planning.

Created by Adicus Ryan Garton (with a little bitta lotta bitta help by MS Copilot)

---

# Features

- Plan routes between two locations
- Interactive route maps using Folium
- Automatic route calculation using OSRM
- Configurable driving break intervals
- Automatic route segmentation into multiple driving legs
- Turn-by-turn driving directions
  - (This feature is meant for research and planning. It is not suitable for real-time driving instructions.)
- Interactive map for each leg of the journey
- Cached route and geocoding requests for improved performance

---

# Prerequisites

- Python 3.12 or newer
- Internet connection (required for route calculation and geocoding)
- A modern web browser

---

# Required Python Modules

The application uses the following Python packages:

- streamlit
- folium
- streamlit-folium
- geopy
- requests

---

# Installation

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

Linux/macOS:

```bash
source .venv/bin/activate
```

Install the project requirements:

```bash
pip install -r requirements.txt
```

---

# Running the Application

From the project root directory:

```bash
streamlit run src/0_Home.py
```

Streamlit will automatically launch the application in your default web browser.

---

# Pages, Screenshots & Demonstrations

## Home

The Home page introduces the project and provides a brief overview of its purpose and capabilities.

## Trip Planner

![Trip Planner Demo](assets/trip-planner-1.0-demo.gif)

The Trip Planner page allows users to:

- Enter a starting location
- Enter a destination
- Choose how long between breaks
- Generate a route & stats
- See an interactive map of the total route

## Directions

![Directions Demo](assets/directions-1.0-demo.gif)

The Directions page displays:

- Individual route segments (legs)
- Driving times for each leg
- Distance information
- Interactive leg maps
- Turn-by-turn driving instructions

---

# Performance Optimizations

Band Tour Planner uses Streamlit caching to reduce repeated API calls.

The following functions are cached:

- Route calculation
- Geocoding
- Reverse geocoding

This improves application responsiveness and reduces unnecessary requests to third-party services.

---

# Tested Environments

Band Tour Planner v1.0 has been tested on the following platforms:

| Operating System | Python Version | Status |
|------------------|---------------|---------|
| Windows 11 | Python 3.12 | ✅ Working |
| Windows 10 | Python 3.15 | ✅ Working |
| macOS Catalina (10.15) | Python 3.11 | ❌ Not working |
| macOS Golden Gate 27 | Python 3.12 | ✅ Working |
| Lubuntu | Python 3.14 | ✅ Working |
| Linux Mint | Python 3.12 | ✅ Working |

Internet access is required for route calculation and geocoding services.

# Future Development

Planned enhancements for Version 1.1 and beyond include:

- Saving and exporting tour plans
- Multi-day tour planning
- Arrival-time scheduling
- Daily driving limits
- Cruising speed limits (for safety, fuel efficiency or emissions control) 
- Route timeline view
- Exporting trip legs for use in navigation software (Google Maps, Apple Maps, etc.)

---

# License

Released under CC0 1.0 Universal (Public Domain).

You may copy, modify, distribute, and use this project for any purpose without permission.
