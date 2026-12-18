# Lantern Duel — a festival card duel of lantern spirits

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/Net396/lantern-duel-cards/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/Net396/lantern-duel-cards/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

A complete, original trading-card-style duel for the make.fun
`best-card-game` competition. Once a year the festival spirits settle
their oldest grudge the only civilised way: a card duel by lantern
light. You face **Madame Ember**, keeper of the last lantern, across a
night-market table strung with festival lights.

![Mid-duel: both boards full, a Guard in the way, Resonance lit](screenshots/2-battle.jpg)

## Play

Open `game/index.html` in a desktop browser — fully offline, no build
step, no dependencies, no image or audio assets. Every card is drawn
with CSS gradients and inline SVG (each spirit is a glowing paper
lantern with its own ears, horns, wings or crown), embers drift up
through the night on a canvas, and all sound is synthesised live with
WebAudio.

- **The duel**: both lanterns start at 24 life (Madame Ember's varies
  by difficulty). Reduce hers to 0 before yours gutters out. Three
  difficulties — *Ember Novice*, *Festival Adept*, *Grand
  Lanternmaster* — change her life, opening hand and how sharply the
  AI trades, holds removal and goes for lethal.
- **21 original cards** across five elements — Flame, Tide, Leaf, Star
  and Moon — in a 26-card deck: Swift attackers (Ember Fox, Paper
  Phoenix), Guards that must be attacked first (Lantern Panda, the
  7-cost Gilded Dragon), mend/draw/damage on-play spirits, and spells
  from Wish Lantern to the 5-damage Paper Eclipse.
- **Energy curve**: +1 maximum energy each round up to 8, refilled
  every turn; costs sit in the blue gem on every card, unaffordable
  cards dim and their gems turn red.
- **Resonance combos**: play two cards of the same element in one turn
  and the second refunds +1 energy and gains +1/+1 if it is a spirit;
  chain a third for another refund. The combo tag and a toast track
  your chain live.
- **Real combat**: click a glowing spirit, then an enemy spirit or
  Madame Ember herself. Attackers lunge, damage numbers float, hurt
  health gems pulse, dying spirits flare and drift away, hero bars
  shake. Summoning sickness, a 4-spirit board limit, hand limit and
  deck-out burnout are all enforced.
- **A thinking opponent**: the AI scores every playable card (board
  presence, Guard/Swift value, removal when your board is wide, burn
  when you are low, mending when she is), spends her energy greedily,
  then attacks through your Guards, takes favourable trades, removes
  big threats and pushes face damage when ahead.
- **Keyboard + mouse**: click to play and attack, `1`–`8` play from
  hand, `←`/`→` + `Enter` for full keyboard play, `E` end turn, `H`
  help overlay, `M` mute, `R` restart, `Esc` cancel. Win and loss
  screens tally rounds, cards played, resonances and damage dealt,
  with a one-click rematch.

## Screenshots

| | |
|---|---|
| ![Title screen with difficulty select](screenshots/1-title.jpg) | ![Victory screen](screenshots/3-win.jpg) |
| ![Mid-duel battle](screenshots/2-battle.jpg) | ![Defeat screen](screenshots/4-lose.jpg) |

Deterministic screenshot scenes: append `?shot=title|battle|win|lose`
to the page URL.

## Structure

Everything lives in `game/index.html`, sectioned top to bottom:
seeded RNG, the element/card catalogue, SVG lantern-art generation,
the WebAudio synth, game state, DOM rendering (hero bars, fanned
hands, boards, energy pips), the rules engine (draw, play, Resonance,
combat, death sweep, burnout), player input, Madame Ember's AI, game
flow, keyboard handling, ambience (string lights + embers) and the
screenshot scenes.

## Hand-in

`node main.ts` (Node 22+) copies `game/` and `screenshots/` into
`$MAKEFUN_OUTPUT_DIR` (default `./out`) and writes `dossier.json`
using the vendored make.fun kit in `vendor/makefun-game.ts`.

## License

MIT — see `LICENSE`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=xhk47enx&utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
