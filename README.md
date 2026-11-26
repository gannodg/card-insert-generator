# Card Insert Studio v0.4.3
Static browser app. Deploy to Vercel (Framework Other, no build command, output directory `.`), or serve locally with `python3 -m http.server 8000`.

Opening compensation is a total dimensional adjustment in mm, split equally across opposite edges. It affects preview, STL and G-code. Existing JSON without compensation fields defaults to zero. Helmar and 1963 Topps Bazooka All-Time Greats presets use +0.25 mm horizontal and +0.50 mm vertical; other presets use zero. Bazooka card is 1.625 × 2.5 in, portrait, standard One-Touch, 1.4 mm thickness. Do not add compensation twice.

Alternating diagonal slicing, speeds and overlap are unchanged from v0.4.1; ironing remains optional and off by default. Slice & Preview before exporting. Experimental Ender-3 Pro PLA G-code: inspect and supervise printing. Run `npm test` for geometry and slicing tests. Compensation is provisional pending physical testing.

Built-in Card Templates are separate from design controls. Reset Defaults restores the selected template and Standard print profile after confirmation, invalidating any previous slice. Custom configurations can still be saved and loaded as JSON.
