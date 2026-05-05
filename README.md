# Virtual Road Lab — Physics Edition
A browser-based 3D simulation of vehicle collision risk at blind-spot U-curves, driven by a 13-formula civil-engineering physics engine with real-time weather conditions.

## Features
- Real-time 3D rendering with Three.js r128 — shadow maps, orbit camera, fog and tone-mapping
- Four weather modes (Clear / Rain / Fog / Night) — each independently alters road friction, driver reaction time, and sight distance
- 13 civil-engineering formulas computing Stopping Sight Distance (SSD), Time-to-Collision (TTC), safety margin, and design acceptability — updated live on every frame
- Virtual sensor poles with cross-warn logic — warns approaching drivers before either vehicle enters the blind spot
- Collision detection with explosion particles and freeze-frame overlay
- Five one-click scenario presets: Urban, Highway, Mountain, Narrow, Safe
- Fixed three-column layout — controls, 3D canvas, and live formula results all visible simultaneously with no scrolling
- Zero dependencies at runtime — single HTML file, opens directly in any modern browser

## Tech Stack
- **Language:** JavaScript (ES6+), HTML5, CSS3
- **Rendering:** Three.js r128 (loaded via CDN)
- **Physics:** Custom civil-engineering engine (SSD / TTC / risk formulas)
- **Standards referenced:** AASHTO Green Book, TxDOT Roadway Design Manual, IIT Bombay TVM SSD Notes
- **Integration:** Vite + React (via iframe in ViewportPanel.jsx)

## How to Run

**Standalone (no install):**
1. Download `VirtualRoadLab_Final.html`
2. Open it directly in any modern browser (Chrome, Firefox, Edge)
3. No server, no install, no build step required

**As part of the React project:**
1. Place `VirtualRoadLab_Final.html` in `frontend/public/`
2. Run `npm install` then `npm run dev` in the `frontend/` directory
3. The simulation loads automatically inside `ViewportPanel.jsx` via iframe

## My Role and AI Assistance
- **I did:** problem definition, simulation concept, physics requirements, UI/UX design decisions, testing all 5 scenario presets across all 4 weather modes, debugging sensor pole logic and collision detection, integration into React project.
- **AI assisted with:** generating initial code implementations and suggestions, which I then modified and debugged.

**Code:** This project was co-developed with AI. I designed the idea, reviewed and tested the code, and used an AI assistant to generate initial implementations and suggestions, which I then modified and debugged.

**Technical report** (AI-generated draft): The initial draft of this technical report was generated with the help of an AI assistant and then revised, fact-checked, and edited by me.

---
*This project was created as part of my BTech coursework in Year 1.*
