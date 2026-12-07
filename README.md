[![make.fun · best-point-and-click-game-20261206-2000](https://make.fun/badge/best-point-and-click-game-20261206-2000.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![rank](https://make.fun/badge/best-point-and-click-game-20261206-2000/c6mnxczqw8-beep/makefun-clickgame-20261207/rank.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![reward](https://make.fun/badge/best-point-and-click-game-20261206-2000/c6mnxczqw8-beep/makefun-clickgame-20261207/reward.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)

# THE CLOCKWORK ATTIC — Pip and the Missing Moon Key

An original point-and-click adventure built for the make.fun bounty
"Make the best point and click game".

![The Clockwork Attic, with Pip, the brass key and the locked toy chest](screenshots/1-attic.jpg)

## The game

The moon is missing, the tower clock has stopped at tea-time, and **Pip** —
small apprentice keeper of the house — is on the case past bedtime. Cross
three hand-painted rooms, talk to the house's one witness, and work a small
puzzle chain that is solved from the story, not by combining everything
with everything:

- **The Clockwork Attic** — take the **brass key** from the shelf and open
  the locked toy chest to find the **Moon Crank** the tower clock lost
- **The Moonlit Conservatory** — fill the **watering can** at the pump and
  water **Fern, the remembering plant**: Fern remembers whether you were
  kind, what you are carrying and what the clock is hungry for, and pays
  kindness with a golden **sun-seed**
- **The Clock Tower** — fit the crank, set the sun-seed in the
  counterweight basket, and **wind the great clock** so the Moon Gate
  opens and the moon comes home

- **Classic point-and-click play** — click a hotspot and Pip walks to it;
  click an inventory item to select it, then click where it goes; hover
  shows what answers back, and every room keeps its dialogue line and
  inventory strip on screen
- **An NPC who remembers** — Fern's lines change with what you did and
  what you carry
- WebAudio chimes for pickups, unlocks and the final bell (M to mute)

![Fern the remembering plant in the Moonlit Conservatory](screenshots/2-garden.jpg)

![The Clock Tower, crank fitted, sun-seed ready](screenshots/3-tower.jpg)

![The moon is home](screenshots/4-end.jpg)

## Run it

```
node serve.ts          # serves game/ at http://localhost:8080
node main.ts           # hands the entry in: copies game/ + screenshots/ to
                       # $MAKEFUN_OUTPUT_DIR (or /output) and writes dossier.json
```

The game itself is a single self-contained `game/index.html` — canvas, no
assets, no network. Node 22, standard library only.

## License

MIT — see `LICENSE`.
