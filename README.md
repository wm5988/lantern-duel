# LANTERN DUEL — 120 cards, 6 houses, 24 champions, 8 arenas, 5 modes

[![make.fun](https://make.fun/badge/bounty/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

An original, fully offline card battler in one static page. Pick a champion and a mode, draw one of 8 arenas,
then duel the Night Keeper: spend ember to play cards, chain combos,
raise shields, and burn the Night Keeper's HP to zero before yours runs out.

## Play

Open `game/index.html` in any desktop browser — no network, no build step.
Click a card (or press `1`–`5`) to play it, `Space` ends your turn,
`Enter` starts from the title screen.

## What's inside (all generated and wired in code)

- **120-card deck** — 6 houses (Ember, Tide, Thorn, Storm, Moon, Stone) × 20 cards.
  Every card has a cost (1–5 ember), attack, HP and one of five effects:
  Strike, Shield +3, Heal 2, Draw 1, Combo +1.
- **24 champions** — Fox, Crane, Tiger … Elk, four per house, each with a passive
  power (+1 damage, Heal 1/turn, Shield 2/turn, +1 ember, Draw +1, Block +2).
- **8 arenas** — Lantern Market (Ember +1), Moon Bridge (Heal 1/turn),
  Tea Garden (Shield 2/turn), Storm Pier (Damage +1), Thorn Maze (Enemy −2),
  Stone Court (Block +2), River Steps (Draw +1), Star Roof (Score ×2).
  Arena and champion bonuses stack every turn.
- **5 modes** — Classic (30 HP), Blitz (20 HP, +2 ember, fast),
  Relic Hunt (win a relic every 3 combo), Champion Draft (champion power doubled),
  Endless Night (the Keeper heals — chase a high score).
- **Systems** — ember economy that grows each turn, player/enemy shields that absorb
  damage before HP, combo counter feeding score and relics, heal/draw effects,
  enemy counterattacks each turn, win/loss screens with score, instant restart
  that resets HP, shields, combo, relics and score.

## Screenshots

1. Title screen: all 24 champions selectable, 5 modes and 8 arenas listed.
2. Mid-duel: hand of real deck cards, combo log, shields and ember visible.
3. Victory screen with final score.
4. Defeat screen after an Endless Night run (score, turns, mode, champion, arena, relics).

![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg) ![rank](https://make.fun/badge/best-card-game-20261218-0000/wm5988/lantern-duel/rank.svg) ![reward](https://make.fun/badge/best-card-game-20261218-0000/wm5988/lantern-duel/reward.svg)
