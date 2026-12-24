# Cribbage scorekeeper
One of 13 card game apps that open on their own or from Card Night (porkupine0/card-night). The whole app is `index.html`: no build step. Live at https://porkupine0.github.io/Cribbage/, served from `main`.

## Shared code: don't edit it here
- **Claude helper** (between `ai:css:start` / `ai:js:start` and their `end` markers) is generated. Edit `source/claude/` in card-night, then run `node source/claude/ai-inject.js ../Cribbage source/claude/adapters/cribbage.js` from there. This game's part is that adapter file. The model is set once, in `ai-module.js`.
- **Paused games** (between `pause:css:start` / `pause:js:start` and their `end` markers) is generated. Edit `source/pause/` in card-night, then run `node source/pause/inject.js ../Cribbage source/pause/adapters/cribbage.js` from there. This game's part is that adapter: anything new kept in memory outside `state` must be reset in its `clear()`.
- **Game history** (the `game history (shared module…)` block) is the same code in 12 games. This game's part is the `HX` object just above it. A fix to the shared block goes into every game.

## House rules (scoring is in `scoreHand` (one hand) and `addEvent` (every point pegged))
- 2 to 4 players (4 plays as partners). It replaces the board completely, so pegging has to stay quick: one tap per score.
- To 121 (or 61). The game ends the instant someone gets there, even mid-peg or mid-count. Hands count left of the dealer first, then the dealer, then the crib.
- Skunk under 91, double skunk under 61. In the crib a flush needs all 5 cards.
- The hand checker is optional. Known hands to test it with: 29 (5-5-5-J, cut the fourth 5, nobs) and 0.

## Rules that must hold
- Saved data: `cribbage-board-v1` for the game in progress, the History key, and `cribbage-paused-v1` for paused games (whole saved games, not in backups). Old saves and backups must keep loading, so new fields are optional.
- Every key is shared with other apps on the same site. The Claude key lives in `cards-claude-key` and never goes into a backup.
- Card Night reads this game's History and saved game directly. Changing either format means changing card-night too.
- How to play is also what the Claude helper answers from. When a rule changes, change the guide with it.
- `sw.js` loads the page from the network first, so editing `index.html` needs no cache bump.

## What the group likes in every game
Fast entry with big taps, a dealer tracker, edit and undo, gaps to the leader and the next player up, fun stats and awards, and the screen staying on.

## Checking a change
There are no test files here. For pausing or saving, run `NODE_PATH=$(npm root -g) node source/pause/check.js ../Cribbage cribbage` from card-night. For anything else, play a full game in Playwright at 390 px wide (`NODE_PATH=$(npm root -g)`, Chromium is preinstalled), check the score by hand, and check for page errors. Then push to `main`.
