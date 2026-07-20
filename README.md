⚡ Educational Circuit Simulator
 
*A browser-based series-circuit lab. Adjust the source voltage, add or remove resistors, and watch the formulas solve themselves live — every number substituted in real time, plus an animated circuit showing current actually flowing. Click a resistor to zoom in and watch its electrons collide with the atomic lattice in real time.*
 
## What is this?
 
A tool for building a simple series circuit and seeing exactly how the underlying formulas produce every number on screen. Drag the voltage slider, add up to six resistors, tweak each one's resistance, and the schematic redraws itself with little dots flowing around the loop — faster or slower depending on how much current the circuit is actually carrying. No black box: every value in the formula panel is generated live from the exact numbers you set. Click on any resistor and the whole view smoothly zooms into it, showing the actual electrons drifting through its atomic lattice — this is the part that makes it different from most circuit simulators, which stop at the circuit level and never show what's happening inside a single component.
 
## Features
 
- **Adjustable source voltage** — slider from 1V to 24V
- **Add/remove resistors** — up to 6, down to a minimum of 1
- **Per-resistor sliders** — each resistor adjustable from 10Ω to 2000Ω independently
- **Live schematic** — battery, resistors, and wiring drawn on canvas, redrawn every frame
- **Animated current flow** — dots travel around the circuit loop, and their speed scales with the actual calculated current
- **Click-to-zoom electron view** — click a resistor to smoothly zoom into it and watch electrons drift, scatter off the atomic lattice, and release heat with every collision
- **Live formula panel** — total resistance, current, and power dissipation, all recalculated instantly as you move any slider
- Single HTML file, zero dependencies, zero build step
## How to use it
 
1. Open the file — double-click it, no install needed
2. Drag the **Source (V)** slider to set your battery voltage
3. Click **+ Add resistor** to add another resistor to the series loop (up to 6)
4. Drag any resistor's slider to change its resistance (10Ω–2000Ω)
5. Click the **×** button next to a resistor to remove it (you always need at least one)
6. Watch the formula panel on the right update instantly, and the dots on the schematic speed up or slow down with the current
7. **Click directly on a resistor** to zoom into it — watch its electrons drift and collide with the lattice, then click **← Zoom out** to return. While zoomed in, dragging that resistor's slider updates the lattice density live.
## The physics behind it
 
**Total resistance** — resistors in series sit one after another in the same loop, so current has to fight through all of them in sequence:
```
R_total = R1 + R2 + ... + Rn
```
 
**Current — Ohm's Law** — with total resistance known, the current is determined directly by the source voltage:
```
I = V / R_total
```
Because it's a series loop with no branches, this same current value flows through every resistor — there's nowhere else for it to go.
 
**Power dissipated per resistor** — each resistor converts some of that electrical energy into heat, and the rate depends on both the current running through it and its own resistance:
```
P = I² × R
```
This is computed separately for every resistor, since each one can have a different resistance and therefore dissipates a different amount of power even though the current through all of them is identical.
 
**Electron drift and collision (the zoomed-in view)** — resistance isn't abstract, it's electrons constantly colliding with a material's atomic lattice and scattering in random directions. Every collision releases a small amount of energy as heat, which is exactly where the P = I²R above actually comes from. Since it's a series circuit, drift speed stays identical across every resistor you zoom into — only the lattice density (and therefore collision frequency) changes with resistance.
 
## Details
 
- Circuit is drawn on an HTML5 canvas, redrawn every animation frame
- Resistor count: 1–6, each independently adjustable from 10Ω to 2000Ω
- Current-flow dot speed is directly proportional to the calculated current — a visual, not just a number
- Clicking a resistor triggers a smooth scale/fade transition into a second canvas showing the electron-lattice view; zooming out reverses it
- All formulas above are recalculated on every slider movement, not just on page load
- No external libraries — vanilla JavaScript and the Canvas 2D API
## Why I built it this way
 
I wanted a circuit simulator where the formulas aren't hidden behind the interface — where you can watch R_total, I, and P update in real time as you change values, with the exact numbers plugged into the equation rather than just a final answer. The zoom feature pushes that same idea one level deeper: instead of stopping at "resistance causes heat," you can actually watch why, one electron collision at a time. It's meant to work as a study tool as much as a simulator.
