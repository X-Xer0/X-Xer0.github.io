<h1 align="center">arcade</h1>

<p align="center">Tiny browser games by X-Xer0: no accounts, no trackers, no ads.</p>

<p align="center"><a href="https://x-xer0.github.io"><strong>Open the live site</strong></a></p>

---

[Quick start](#quick-start) · [Games](#games) · [Project layout](#project-layout)

---

This is the source for my personal site at x-xer0.github.io. Every game is a
plain HTML page that runs in the browser, with scores and streaks kept only on
your own device. It is for quick games with nothing to install and no sign-up.

## Quick start

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Gotcha: use a local server (as above) — at least one game loads its data from
`assets/series.json`, which does not work from a `file://` page.

## Games

| Game | Folder |
|---|---|
| Daily Sudoku | [games/sudoku](games/sudoku) |
| Typing Sprint | [games/typing](games/typing) |
| Minesweeper | [games/minesweeper](games/minesweeper) |
| 2048 | [games/2048](games/2048) |
| Reaction Rush | [games/reaction](games/reaction) |
| Memory Matrix | [games/memory](games/memory) |
| Guess the Series | [games/guess-the-series](games/guess-the-series) |
| Lights Out | [games/lights-out](games/lights-out) |

Some games use the same puzzle for everyone on a given day; the rest are
endless. The daily games are Daily Sudoku, Minesweeper, and Guess the
Series. Each game folder holds a single `index.html`, so a game can also be
opened on its own through the same local server.

Scores and streaks are kept in the browser on your own device only. There
are no accounts to create and nothing to download before playing: open the
site, pick a game, and it runs.

## Project layout

```
X-Xer0.github.io/
├── index.html        # the arcade home page, listing every game
├── assets/           # shared style and the series.json data file
└── games/            # one folder per game, each with its own index.html
```

There is no build step and nothing to install: the site is the files in this
repo, served as they are.
