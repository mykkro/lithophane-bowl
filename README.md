# Lithophane lamp maker

Browser app that turns a photo into a lithophane lamp (round bowl, cylinder, tapered cup, vase or flat picture frame) with the picture as a lithophane in its wall: thick where the photo is dark, thin where it is light. Put a light inside and the image appears.

- Upload a photo; adjust levels, contrast, gamma, smoothing, framing
- Place the picture (width, height, oval or rectangular fade)
- Pick a shape and set its size: bowl, cylinder, tapered cup, vase (base, belly, neck, lip) or flat frame
- Set wall thicknesses, relief side, floor and cable hole
- Light-correct tone mapping with a material setting (k), so midtones survive
- Printable calibration strip (0.6–4.0 mm steps) to find your filament's thinnest and thickest values
- WebGL preview in daylight or "lamp on"
- Two-part print: a body with a window (any coloured PLA) plus a white lithophane insert that is glued on from outside, exported as two STLs
- Presets: built-in starting points, save/load in the browser, export/import as a .json file (optionally with the photo)
- English and Czech interface (EN/CS switch; Czech is picked automatically for Czech browsers)
- Built-in printing guide (filament, slicer, shape, photo, light)
- Download a watertight binary STL (mm, Z up)

Print in plain white PLA, walls filled with perimeters, about 0.12 mm layers. See the printing guide in the app.

Open `index.html` locally or via GitHub Pages.
