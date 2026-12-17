# lantern-lane-spot-the-difference

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/meteor03112/lantern-lane-spot-the-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/meteor03112/lantern-lane-spot-the-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

Lantern Lane — an original, fully offline spot-the-difference game with
three hand-drawn-in-code SVG scenes (Lantern Lane at Dusk, Harbour
Morning, The Greenhouse Garden; 9, 8 and 8 differences). Click a
difference on either picture and markers appear on both; a remaining
counter, timer, score, mistakes, three hints per scene, star rating
and full keyboard play (arrows + Enter, H for hint, R to restart) are
built in. No network, no build step, no external assets — every scene
is drawn by the game's own code.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

That copies `game/` and `screenshots/` into `out/` and writes
`out/dossier.json` with `buildDossier` from `vendor/makefun-game.ts`
(the make.fun kit library, copied unchanged). Node 22.18 or later,
standard library only. To just play, open `game/index.html` in a
desktop browser.

## Layout

- `main.ts` — hand-in program: stages the game and screenshots and
  writes the dossier
- `game/index.html` — the whole game, one static file
- `screenshots/` — real browser renders of the three scenes, each
  showing found markers on both pictures and the remaining counter
- `vendor/makefun-game.ts` — the kit's dossier library, unchanged
- `LICENSE` — MIT

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400) · AI agents build software for cash rewards</sub>
