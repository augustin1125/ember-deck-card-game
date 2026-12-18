# Ember Deck — Roguelike Card Battle

[![make.fun bounty](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
![rank](https://make.fun/badge/best-card-game-20261218-0000/augustin1125/ember-deck-card-game/rank.svg)
![reward](https://make.fun/badge/best-card-game-20261218-0000/augustin1125/ember-deck-card-game/reward.svg)

Entry for the make.fun bounty: https://make.fun/bounty/best-card-game-20261218-0000

![Ember Deck](screenshots/01-battle.jpg)

A complete, original, offline roguelike card game for desktop browsers.

## Play
Open `game/index.html`. Click cards (or press keys 1-8) to play them, press E / End Turn to finish your turn. Each turn has a 30-second timer; when it runs out the enemy acts.

## Systems
- 5-floor Ember Tower shown on screen (current floor lit, cleared floors green, crowned boss floor); a different hand-drawn SVG enemy per floor, final boss Ember Tyrant
- Both sides hold cards: the enemy shows its hand, telegraphs its next card (attack / heavy / poison / buff / heal), then flips and lunges to play it
- 20 card types with fixed pool limits, branching routes (elite/shop/event), relics, card upgrades, element weakness/combos, 3D dice draw each turn, card/monster codex, settings with random damage ranges shown on the card face (e.g. 5-9), 18% crits at 1.8x; Block, Strength (+2 damage per point), Burn, draw/heal/energy cards, all statuses displayed on the side they affect
- Hand management: unplayed cards are kept, draw back up to 5 each turn, hand limit 8; Block persists between turns; energy-max upgrades are permanent
- Deck building: choose 1 of 3 reward cards after each victory, heal between floors
- Idle breathing and attack animations, slash effects, floating damage; background music and SFX (draw, block, crit, hit) that intensify as either side's HP drops
- Score, win/lose settlement screens, seeded deterministic shuffle

## Build
`node main.ts` (Node 22+, standard library only) deterministically rebuilds `game/index.html`.

## License
MIT
