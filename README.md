# SUPARNA — Autonomous Surveillance Path Optimization & 3D Mission Visualizer

**Live Demo:** https://404avinash.github.io/suparna_beta_/

SUPARNA is a swift-inspired autonomous UAV surveillance path planning and 3D mission visualization platform. It plans optimal coverage missions over flat or rugged terrain (including LAC Ladakh border sectors) and visualizes them in real time with Three.js.

## Features
- **3D Mission Visualizer** — Interactive Three.js terrain, drone flight path, loiter patterns, coverage tracking, and HUD telemetry deployed on GitHub Pages.
- **Path Planning Algorithms** — Greedy Set Cover, Dubins Curves, A\* Search, Bug2 Obstacle Avoidance, and TSP Heuristic ordering.
- **Terrain & Scenario Generation** — Supports both random obstacle maps and LAC border heightmap sectors with landmarks.
- **Pygame 2D Simulation** — Interactive local simulation runner (`main.py`).
- **Mission Export** — Exports planned missions to `web/mission.json` for the 3D web visualizer (`export_mission.py`).

## Quick Start

```bash
pip install -r requirements.txt

# Run the 2D Pygame demo
python main.py

# Generate and export a new mission for the 3D visualizer
python export_mission.py              # Random map
python export_mission.py --map lac    # LAC border terrain
```

## Tech Stack
- **Planner & Simulation:** Python, NumPy, Shapely, NetworkX, Pygame, Matplotlib
- **3D Web Visualizer:** HTML5, JavaScript, Three.js (`OrbitControls`)
- **Deployment:** GitHub Pages (automated via GitHub Actions)

## License
MIT © 2025 Avinash Jha
