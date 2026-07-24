# highlyfruititarian

A clean, drag-and-drop **logic gate emulator** in the browser. Drag parts onto a
grid, wire gates port-to-port, and watch signals flow live. Ships as a single
self-contained `index.html` — no build step, no dependencies to install.

**Live:** https://highlyfruititarian.onrender.com

## Features
- Drag-and-drop palette: switches, buttons, clock, constants, all basic gates, and an LED output
- Grid-snapping placement and clean orthogonal wiring
- Live simulation with animated "hot" wires and momentary push buttons
- Built-in examples: Half Adder, 2:1 MUX, SR Latch
- In-app **Settings** for theme (Light / Slate / Blueprint), wire routing, and signal color

## Deploy on Render
This repo is a Render **Static Site**. Two ways to ship it:

**Blueprint (recommended)** — the included `render.yaml` defines the service.
In Render: *New → Blueprint*, point it at this repo, and deploy.

**Manual** — *New → Static Site*, connect this repo, and set:
- **Build Command:** *(leave empty)*
- **Publish Directory:** `.`

That's it — `index.html` is served at the root.

## Editing
`index.html` is a compiled bundle; don't hand-edit it. The source design lives
upstream — regenerate the bundle and commit the new `index.html`.
