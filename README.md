# Emberfall Duel

[![make.fun competition](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/azozopavo62-byte/makefun-emberfall-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/azozopavo62-byte/makefun-emberfall-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

An original tactical card battler built for the
[make.fun "Make the best card game" bounty](https://make.fun/bounty/best-card-game-20261218-0000).

The Ashen Court has seized the last ember of the old world. Build your board,
spend your mana wisely, and burn Seraphelle, Champion of the Ashen Court,
down to cinders — before she does the same to you.

## Play

Open `game/index.html` in a desktop browser (fully offline, no build step),
or serve the repository with `node serve.ts` and open http://localhost:8080.

- Three difficulties: Squire, Knight, Champion.
- 17 original cards: minions with Taunt, Rush, Shield and Drain, plus spells.
- Growing mana, a 4-minion board, targeted spells, an AI opponent that
  trades, removes threats and heals, fatigue when a deck runs out,
  and full win/loss screens with match statistics.

## Layout

- `game/` — the game itself, plain static files.
- `screenshots/` — 4 screenshots (battle, title, victory, defeat), 1280×800.
- `main.ts` — hands the game in: copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json`.
- `vendor/makefun-game.ts` — the kit's library, unchanged.
