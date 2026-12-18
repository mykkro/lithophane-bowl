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
- Presets: built-in starting points, save/load in the browser, export/import as a .json file (optionally with the photo); they keep the mode and all lamp and print-block settings, including the block colours and print order
- English and Czech interface (EN/CS switch; Czech is picked automatically for Czech browsers)
- Built-in printing guide (filament, slicer, shape, photo, light)
- Download a watertight binary STL (mm, Z up)

## Print blocks mode

A second mode ("Print blocks" switch at the top) turns a picture with a few colours into 3D-printed printing blocks for multi-colour block printing, like a multi-colour linocut: one block per ink colour, all in identical square frames, plus a registration jig.

- Upload flat-colour artwork or an approximate JPEG/photo; the number of colours is found automatically (blended edge shades and JPEG noise are ignored), white or else the most common colour is the paper
- Or set 1–6 ink colours by hand; change colours, choose the paper colour and the print order
- Speck removal, smooth edges (pixel steps become clean curves, mesh edges follow them), round overlap (trap) under later colours
- Mirrored relief, corner notch + jig key for registration, engraved layer number
- Simulated print preview and 3D preview of all blocks and the jig
- One watertight STL per block, plus the jig
- Relief test strip: the same test pattern (solid patch with gaps, thin lines, dots) at 1, 1.5, 2, 2.5, 3 and 4 mm relief, to pick the relief height

## Printing

Print lamps in plain white PLA, walls filled with perimeters, about 0.12 mm layers. See the printing guide in the app.

Open `index.html` locally or via GitHub Pages.
