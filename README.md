# Aether Clash — Elemental Card Duel Tower

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/qingzhao-li2/makefun-aether-clash/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/qingzhao-li2/makefun-aether-clash/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

A single-file, offline-playable elemental card duel. Spend 3 energy per turn,
exploit the water > fire > nature > water counter triangle (+50% damage) and
chain combos (each extra card played in a turn gains +1 power). Enemies
telegraph their intent — attack, shield, heal or charge — so every turn is a
readable decision. Win a floor, draft 1 of 3 new cards, and climb against
7 enemy types that scale each floor.

- 22 original cards: attacks, shields, healing, burn, weaken, pierce, draw
  and energy effects, in common / rare / epic / legendary rarities
- 3 difficulties, keyboard support (1–8 play a card, Space ends the turn)
- 3–5 minutes per run; sound effects synthesized with WebAudio (mutable)
- No dependencies and no network requests: open `game/index.html` in a
  desktop browser and play, online or off

## How a turn works

1. Read the foe's intent above its health bar.
2. Play cards with your 3 energy — cheap cards first to build the combo,
   then finish with a counter-element heavy hitter.
3. Shield up before a big telegraphed attack, or race the foe down.
4. Win to heal 10 HP and draft 1 of 3 cards; skip the draft to heal 7 extra instead.

## Layout

- `game/index.html` — the complete game (inline CSS/JS)
- `screenshots/` — title screen, a duel in progress, the victory draft and
  the defeat screen, rendered from the game's own code
- `main.ts`, `serve.ts`, `vendor/makefun-game.ts` — the make.fun kit starter:
  `main.ts` copies `game/` and `screenshots/` to the output directory and
  writes `dossier.json`; `node serve.ts` serves the game locally
