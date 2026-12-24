# Nautilus Gyroscope
A single-screen HTML5 Canvas platformer set in abyssal trench vents. Rotate chamber-ballast gyroscope rings to stabilize tilting platforms, dodge vent jolts, and escape before the pressure gauge reaches redline.

## Play
Open [the GitHub Pages build](https://pranaavkumar1289.github.io/Nautilus-Gyroscope/) or run locally with any static server:
`python -m http.server 8000` then visit `http://localhost:8000`.

## Controls
- **A / D** or **← / →** — move
- **Space / W / ↑** — jump
- **Q / E** — precess the selected gyroscope
- **Tab** — switch gyroscope
- **Mouse click** — select a visible gyroscope and rotate it clockwise
- **R** — restart the current sector; **M** — toggle sound

## Three sectors
1. **The Quiet Vent:** two gyroscope nodes; no crushing gradients.
2. **Crushing Descent:** three nodes, timed vent shocks, rising pressure.
3. **The Abyssal Heart:** four nodes, faster pressure rise, demanding platform chain.

No build step or external game engine is required. The game uses native Canvas 2D and ES modules.