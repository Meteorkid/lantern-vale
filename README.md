# Lantern Vale

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/Meteorkid/lantern-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/Meteorkid/lantern-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

An original open-world errand game in one static page — no build step, no network.

Cross a whole valley on foot or by lantern-cart and hang five festival lanterns
before dark: Wheatwind Mill, Gullrest Light, Pine Shrine, River Market and the
Star Observatory. A gold route on the minimap (and the full map, `M`) always
points at the next landmark; roads suit the cart, meadows suit your feet.
Villagers wander their home landmarks, the mill sails turn, the lighthouse
sweeps its beam at dusk, and fireflies come out as the afternoon clock runs
toward festival night. Chat with 14 named villagers (E), gather 24 wish-stars
scattered along the roads, cross 3 plank bridges over the river, watch each
lit landmark string up its festival bunting — and when the fifth lantern is
hung, sixty sky lanterns rise over the vale.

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
