# ASCII tulip

A 3D tulip made of maths and drawn live in coloured text characters. It grows out of the grass, blooms, sways in the wind and drops petals.

## Run it

Open `index.html` in any modern browser. There is nothing to install.

## Play with it

- Drag to turn it.
- Tap or click to blow on it.
- Type words to draw the tulip out of those letters.
- Pick a colour, or add `#blue`, `#sunset`, `#violet` or `#white` to the address.

## How it works

The stem, leaves and petals are curved surfaces turned into a cloud of 3D points. Each frame bends the points in the wind, turns them, keeps the nearest one for each pixel, lights it, and picks a character by brightness. It is one HTML file with no libraries.
