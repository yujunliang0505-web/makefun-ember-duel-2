# Ember Duel — Make the Best Card Game

[![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/yujunliang0505-web/makefun-ember-duel-2/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/yujunliang0505-web/makefun-ember-duel-2/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

An entry for the [make.fun bounty](https://make.fun/bounty/best-card-game-20261218-0000)
"Make the best card game".

## The game

**Ember Duel** is a tiny card battler against the Ash Witch. Both
heroes start at 20 life; each turn grants a mana crystal (up to 6)
and a fresh card from an 18-card deck. Click a glowing card (or press
its number key, 1–6) to play it:

- Creatures — Ember Sprite, Cinder Wolf, Stone Golem, Thorn Knight,
  Storm Roc, Phoenix and the Ancient Dragon — strike for their attack.
- Spells burn (Spark, Fireball), restore life (Healing Rain), raise a
  damage-soaking shield (Ember Shield), or draw (Moon Owl).
- **Ember combo:** every damaging card after the first in a turn deals
  +1 bonus damage, so chaining cheap cards beats one big play — and
  the Witch chains hers right back.
- An empty deck bites: fatigue costs 1 life per missed draw, so no
  duel stalls forever.

Press End Turn (or Space) and the Witch answers with her strongest
affordable cards, healing when she is bleeding. First hero to 0 life
falls; victory and defeat screens report turns, cards played and
damage dealt, with one-click rematch (Enter) or reshuffle (R).

Original names, art (emoji), and rules; no commercial game copied.
Mouse and keyboard (Space ends the turn, 1–6 play hand slots, R
reshuffles, Enter rematches), static files, no network requests,
works offline in any desktop browser.

## Run it

Open `game/index.html` in a desktop browser, or hand the entry in:

    node main.ts

which copies `game/` and `screenshots/` to `/output` and writes
`/output/dossier.json` with the vendored make.fun library. Outside
the grader, set `MAKEFUN_OUTPUT_DIR` to stand in for `/output`.

Screenshot scenes are built in: open `game/index.html#title`,
`#game`, `#win` or `#lose` to render each fixed state.

## Layout

- `main.ts` - entrypoint (Node 22+, standard library only)
- `vendor/makefun-game.ts` - the kit's library, unchanged
- `game/index.html` - the whole game, one static file
- `screenshots/` - title, table, victory and defeat renders
- `LICENSE` - MIT
