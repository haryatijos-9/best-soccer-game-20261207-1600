# Aurora Ice League

[![make.fun](https://make.fun/badge/best-soccer-game-20261207-1600.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600)
[![rank](https://make.fun/badge/best-soccer-game-20261207-1600/haryatijos-9/best-soccer-game-20261207-1600/rank.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600)
[![reward](https://make.fun/badge/best-soccer-game-20261207-1600/haryatijos-9/best-soccer-game-20261207-1600/reward.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600)

Soccer on a frozen arctic lake at night: aurora borealis ribbons in green and
violet, snow-capped pines, glowing igloos, and falling snow. **AURORA** (you,
teal) vs **FROST** (AI, violet), 5 v 5.

The ice is the mechanic: friction is tiny, so skaters drift and the ball
glides far and fast. Stopping takes planning — hold **Shift** to brake hard
in a spray of ice shavings, and every skater etches a trail into the rink.

## Controls

- **WASD / Arrow keys** — skate (you will drift!)
- **Shift** — brake sharply on the ice
- **J / Click** — pass to the best-placed teammate
- **K / Space** — shoot (hold W/S to aim high/low)
- **Tab / Q** — switch skater
- **P** — pause · **R** — restart · **Enter** — kick off / rematch

A match lasts 90 seconds (shown as a 90-minute clock), with kickoff resets
after every goal, a GOAL! banner, and a FULL TIME result screen.

## Run

Open `game/index.html` in a browser — one self-contained file, fully offline,
no external assets. Deterministic screenshot scenes: `?shot=start`,
`?shot=play`, `?shot=goal`, `?shot=end`.

Build the entry dossier with `node main.ts` (writes to
`MAKEFUN_OUTPUT_DIR`, default `/output`).
