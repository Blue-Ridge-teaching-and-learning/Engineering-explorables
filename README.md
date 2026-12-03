# Engineering Explorables

Small interactive lessons for Blue Ridge Community College engineering and trades courses. Each one teaches a single idea: you predict what will happen, test it, then read why.

They run in a web browser on a laptop or classroom smart board, and in a Meta Quest headset through a WebXR link.

Open `index.html` for the start page. The five stations, in order:

1. `beam-scale/` Same question, three sizes: a board on edge is far stiffer than the same board flat.
2. `levers/` Move the boulder: a lever trades distance for force.
3. `rigging/` Sling angles: the flatter the legs, the harder each one pulls.
4. `gcode/` Where does the tool go?: the same G-code numbers mean a place or a step, depending on the mode.
5. `robot-arm/` Where is the hand?: one joint moves everything after it.

Each station is a single `index.html` using A-Frame 1.6.0 (loaded from jsDelivr), with no build step, no login, and nothing saved. `design-system/` holds the tokens, component styles, logo files and written guidelines the stations use.

The pages are served with GitHub Pages from the main branch.
