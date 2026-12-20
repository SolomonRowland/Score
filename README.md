# Score

A simple, mobile-first web app for keeping score in any game.

## What it does

- **Games**: save each game with its goal, rules, scoring and structure, or start from a template (Rummy 500, Hearts, Spades, Cribbage, Farkle, Yahtzee and more).
- **Play**: add players or teams, enter scores each round, and see live standings.
- **Finish**: automatic winner screen at a target score or after a set number of rounds, with an optional tie-breaker round.
- **Records**: per-game records and history, plus an all-time player leaderboard and profiles.

## Running it

Score is a single static page with no build step. Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

Data is stored only in the browser's `localStorage` on the device. There is no account, server or database.

## Saved data

Everything is one JSON object in `localStorage` under `score.app.v1` (a copy of the last loaded state is kept under `score.app.v1.backup`).

- `games[]`: each game's settings. Besides name, goal, rules and player range, a game has a scoring method (`points`, `winner` or `place`), an ending (`target`, `rounds` or `open`), and options such as starting score, counting down, win by 2, bust and tie-breaker.
- `sessions[]`: finished games, each with its players and a `rounds` table. `rounds[r][p]` is the signed change to player `p`'s total in round `r`, and a total is the starting score plus the sum.
- `live`: the game in progress, in the same shape.

Older saved data is upgraded automatically when the app loads.

## Files

- `index.html`: the whole app (markup, styles and script)
- `manifest.webmanifest`, `icon-*.png`: lets the app be added to a phone's home screen
- `help/*.jpg`: screenshots shown in the in-app help center
- `version.json`: the latest version number, read by Settings → Check for updates

## Releasing a new version

Bump `VERSION` and add an entry to `LOG` near the top of the script in `index.html`, then set the same number in `version.json`. Phones that are still on the old version will see an Update button in Settings.
