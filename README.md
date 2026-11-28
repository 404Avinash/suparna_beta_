# SUPARNA — Autonomous Surveillance Path Optimization & 3D Mission Visualizer

> **Note (Early Prototype / Beta):** This is a very basic, early-stage proof-of-concept built to experiment with UAV coverage path planning and 3D mission visualization. It is a lightweight simulation prototype — not a production flight stack.

**Live Demo:** https://404avinash.github.io/suparna_beta_/

SUPARNA is a simple, swift-inspired autonomous UAV surveillance path planning and 3D mission visualization prototype. It generates basic coverage missions over flat or terrain-based maps (including an LAC Ladakh sector demo) and visualizes them in the browser with Three.js.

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

## Status & Limitations
- Basic prototype / learning project — simplified 2D/3D kinematics, static pre-exported mission JSON (`web/mission.json`), and no live hardware or MAVLink integration.

## License
MIT © 2025 Avinash Jha
