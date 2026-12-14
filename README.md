# Emberwood Ambush

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/oraybora-source/emberwood-ambush/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/oraybora-source/emberwood-ambush/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

Entry for [Make the best turn-based tactics game](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600) on make.fun.

An isometric tactics ambush in a lantern-lit forest camp. Four heroes —
Mira the spearwoman, Wren the archer, Bram the shield knight and Luma the
lantern healer — hold a clearing against six bandits and their boar brute.

![Emberwood Ambush](screenshots/1-emberwood-ambush-cover-v10.jpg)

## Play

Open `game/index.html` in a desktop browser — static files, no network.

- Click a hero, then a **blue** tile to move (up to their MOVE)
- **Red** tiles are attack range — click an enemy there to strike;
  Luma heals allies in red tiles instead
- MOVE / ATTACK / WAIT buttons, then END TURN: the bandits move and
  attack in turn order. Defeat all 6 to win; lose if every hero falls
- Keys: Tab next hero, arrows + Enter aim/confirm, M/A/W actions,
  E end turn, R restart, H help

Every unit shows numeric HP; the panel, bars and damage numbers all read
from the same state. One white path arrow previews the selected move.

## Build

`main.ts` (Node 22) copies `game/` and `screenshots/` to `/output` and
writes the dossier with `vendor/makefun-game.ts`.

Art: hybrid assets generated in-session for this game (forest plate,
hero and bandit sprites), animated and composed by the game code; the
isometric grid, HUD and effects are drawn in code. Design contract in
`DESIGN-CONTRACT.md`.

MIT licensed — see `LICENSE`.
