# X-Xer0.github.io — arcade

Static mini-game arcade linked from the [GitHub profile](https://github.com/X-Xer0).
No build step, no backend, no trackers: scores/streaks live in `localStorage`.

## Deploy

Push this repo as `X-Xer0/X-Xer0.github.io` (public), then enable Pages:
Settings → Pages → Deploy from branch → `main` / (root).

## Games

| Game | Path | Notes |
|---|---|---|
| Daily Sudoku | `games/sudoku/` | Date-seeded puzzle, unique solution checked at generation |
| Typing Sprint | `games/typing/` | 15/30/60s runs, WPM + accuracy, per-duration best |
| Minesweeper | `games/minesweeper/` | 3 difficulties, daily seeded board, flag mode |
| 2048 | `games/2048/` | Keyboard (arrows/WASD) + touch swipe, best score |
| Reaction Rush | `games/reaction/` | 5-trial reaction test, best average |
| Memory Matrix | `games/memory/` | Chimp-test sequence memory, best level |
| Guess the Series | `games/guess-the-series/` | Anime cover quiz; data in `assets/series.json` (AniList snapshot) |
| Lights Out | `games/lights-out/` | 5×5, solvable scrambles, best moves |

## Refreshing Guess-the-Series data

`assets/series.json` is a snapshot (title/romaji, cover, year, episodes,
score, genres) fetched from AniList's public API. Regenerate it any time with
a single GraphQL query (`Page { media(type:ANIME, sort:TRENDING_DESC) }`) —
the profile generator repo contains the original fetch script pattern.
