# ORBIT-Beta-
# EPOCH ORBIT: Tactical Fire Response Simulator

A real-time 3D tactical command center and fire response simulator built to assist emergency dispatchers and first responders. 

##  Features
- **Live OpenStreetMap Integration:** Pulls real-time building footprints, road networks, and fire hydrant locations via the Overpass API.
- **A* Pathfinding:** Dynamically routes fire engines and emergency vehicles through real street networks.
- **Thermal & Wind Physics:** Simulates fire spread based on wind direction, structural integrity, and water supply proximity.
- **Multi-Agency Dispatch:** Manage fire crews, police, and medical units in a unified UI.
- **Tactical UI:** Gold/Black HUD designed for high-stress environments.

##  Tech Stack
- **Frontend:** Vanilla HTML, CSS, JavaScript
- **3D Rendering:** Three.js (WebGL)
- **Data Source:** OpenStreetMap / Overpass API

##  How to Run
1. Clone this repository.
2. Open `index.html` in your browser (Chrome, Edge, or Firefox).
3. Select a city (e.g., Wilmington, Delaware) from the dropdown and click **Refresh live data**.
4. Click on the highlighted incident building to dispatch units.

##  Roadmap
- [x] 3D City Generation from OSM
- [x] Vehicle Routing (A*)
- [x] Fire & Wind Physics
- [x] Fire Hydrant Tracking
- [ ] Integration with EPOCH ORBIT Holographic Command Center
- [ ] Real-time Drone Telemetry feed

---
*Built by the Founder of EPOCH. "A Safer, More Resilient World."*
