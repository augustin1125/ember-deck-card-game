# Ember Deck — Roguelike Card Battle

![Ember Deck](screenshots/01-battle.jpg)

A complete, original, offline roguelike card game for desktop browsers.

## Play
Open `game/index.html`. Click cards (or press keys 1-8) to play them, press E / End Turn to finish your turn.

## Systems
- 5 floors, final boss Ember Tyrant; enemy intent telegraphs attack / buff / heal
- Energy costs, Block, Strength, Burn, draw/heal/energy cards (12 card types)
- Deck building: choose 1 of 3 reward cards after each victory, heal between floors
- Score, win/lose settlement screens, seeded deterministic shuffle

## Build
`node main.ts` (Node 22+, standard library only) deterministically rebuilds `game/index.html`.

## License
MIT
