# Lantern Vale

An original open-world errand game in one static page — no build step, no network.

Cross a whole valley on foot or by lantern-cart and hang five festival lanterns
before dark: Wheatwind Mill, Gullrest Light, Pine Shrine, River Market and the
Star Observatory. A gold route on the minimap (and the full map, `M`) always
points at the next landmark; roads suit the cart, meadows suit your feet.
Villagers wander their home landmarks, the mill sails turn, the lighthouse
sweeps its beam at dusk, and fireflies come out as the afternoon clock runs
toward festival night.

## Play

Open `game/index.html` in a desktop browser, or `node serve.ts` and visit
http://localhost:8080.

- WASD / arrows — walk (Shift to run)
- E — talk, deliver a lantern, climb into / out of the cart
- W/S + A/D in the cart — drive and steer
- M — full map of the valley

## Entry

`main.ts` (Node 22+) copies `game/` and `screenshots/` to the output directory
and writes the dossier with the vendored make.fun library:

    mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts

MIT licensed. All art is drawn in code; all names and places are invented.
