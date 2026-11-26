# Card Insert Studio v0.4.1
Static browser application. Deploy to Vercel (Framework Other, no build command, output directory `.`), or serve locally using `python3 -m http.server 8000`.

All layers use alternating 45°/135° diagonal solid infill. Concentric infill and the transition control are removed; older JSON transition settings are ignored. Nominal geometry, perimeter offsets, infill inset, extrusion and speeds are unchanged from v0.4. Ironing remains optional and off by default. Fixed an undefined layer reference in the design statistics display.

Select a preset, click Slice & Preview, inspect layers, then export G-code. Experimental Ender-3 Pro PLA slicer, 0.4 mm nozzle. Estimates are approximate. Physical fit and gap-free coverage require a new print. Supervise printing. Run `npm test` for automated smoke tests.
