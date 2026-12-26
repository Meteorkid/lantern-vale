# Night Walks — Lantern Vale

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/Meteorkid/lantern-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/Meteorkid/lantern-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

An original open-world errand game in one static page — no build step, no network.

The night itself walks in: a living wall of dusk with a crescent-moon face
sweeps the valley west to east, and only lit landmarks hold it back, each
throwing a light-dome refuge. Every landmark you light ignites its arc of
the sky-lantern route — a chain of glowing arcs across the sky with paper
lanterns drifting along the lit spans, mirrored by a route spine in the HUD
so your progress reads from anywhere in the vale. Race the front on
foot or by lantern-cart and hang five festival lanterns — Wheatwind Mill,
Gullrest Light, Pine Shrine, River Market, Star Observatory — before it takes
your flame. In the dark you slow and your flame drains, but wish-stars count
double; wind gusts shove you east; the minimap tracks the front live. Chat
with 14 named villagers (E), gather 24 wish-stars and 90 fireflies, cross 3
plank bridges, and follow Ember the fox — she trots at your heel and sniffs
out the nearest wish-star with a dotted scent trail. Six villagers offer
favors along the route (quests.js) — a jar of fireflies, plums for the
mill, fallen stars, a wandering flock — rewarding permanent upgrades:
Flame Guard, Swift Cart, Star Magnet and Bright Dome, tracked in the HUD
with favor progress and upgrade badges. Gathering wish-stars and fireflies
in quick succession builds a star-chain combo (up to x5 bonus); a flock of
nine sheep grazes the meadow roads and scatters from a fast cart; and
Ferryman Cole poles a lantern ferry across the river bend by the market —
press E at either dock to ride to the far bank. Long dusk shadows rake
east from every tree and the river sparkles in the low sun. A parallax horizon of snow peaks,
drifting cloud shadows and a foreground canopy give the vale its depth.
The vale itself is
patchwork fields, grassy hills, river cliffs, a waterfall and a snow-capped
mountain wall along the north, and when the fifth lantern is hung, sixty sky lanterns rise
over the vale and you get an S-grade score receipt.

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
