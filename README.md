# AeroSandbox

A 2D wind tunnel you can draw in. Paint any shape, draw a plane or wing outline, or drop in ready-made parts, and watch the air flow around it in real time, with lift, drag and lift/drag ratio.

![Car on a rolling road](screenshots/car.png)

| | |
|---|---|
| ![Vortex street behind a cylinder](screenshots/vortex-street.png) | ![Wing and tailplane, velocity view](screenshots/wing-velocity.png) |

## Download

Get the latest file from **[Releases](../../releases/latest)**.

| System | File | Status |
|---|---|---|
| Linux (x64) | `AeroSandbox-<version>-linux-x64` | Available |
| Windows | - | Coming later |

## Run on Linux

1. Download `AeroSandbox-<version>-linux-x64` from Releases.
2. Make it runnable (once): right-click the file → *Properties* → *Allow executing as program*, or in a terminal:

       chmod +x AeroSandbox-*-linux-x64

3. Double-click it, or run `./AeroSandbox-*-linux-x64`.

Nothing else to install: the file includes everything it needs. On first start it measures your PC for a couple of seconds and picks the best grid size, then shows a short tips panel.

## What you can do

- **Draw**: Paint and Line tools, Polygon tool for your own outlines, *Paint → Part* turns drawings into movable parts.
- **Parts**: aerofoil (adjustable camber and thickness), thin wing, flat plate, box, circle, fuselage. Move, rotate (drag the blue dot), duplicate, snap with Ctrl.
- **See the air**: smoke lines, velocity, pressure and vorticity views, moving particle streaks, force arrows and a Lift / Drag / L/D readout.
- **Wind tunnel**: wind speed, rolling-road floor for cars and ground effect, pause / slow / medium / fast.
- **Examples**: airfoil, biplane, wing + tailplane, car, vortex street, Venturi, stalled plate.
- Undo/redo everything, save and open scenes, export a PNG.
- Settings: grid size (Auto or 240x200 up to 720x600) and quality (Low / Medium / High).

## Controls

| Key | Action |
|---|---|
| T / P / L / G / E | Transform / Paint / Line / Polygon / Erase |
| 1-4 | Smoke lines / Velocity / Pressure / Vorticity |
| Space | Pause / resume |
| R | Reset the air |
| Mouse wheel | Rotate the selected part (Shift = 5°), or change brush size |
| Arrows | Nudge the selected part (Shift = 10) |
| Del | Delete the selected part |
| Ctrl+Z / Ctrl+Y | Undo / redo |
| Ctrl+D | Duplicate |
| Ctrl+S / Ctrl+O | Save / open a scene |
| Enter / Esc | Finish / cancel a polygon |

## Notes

The simulation is a real-time grid fluid solver (in the "Stable Fluids" family), not an engineering tool: it shows lift, stall, vortex shedding, ground effect and the Venturi effect, but the numbers are not accurate enough for real design work.

Settings are saved in `~/.config/AeroSandbox/settings.json`.

## License

Free to download and use. The source code is not public. See [LICENSE.txt](LICENSE.txt).
