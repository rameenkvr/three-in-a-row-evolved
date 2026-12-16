<p align="center"><img src="assets/logo.svg" width="80" alt="Evolved logo"></p>

# Three in a Row — EVOLVED

![Version](https://img.shields.io/badge/version-5.0-7df3cc) ![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E) ![License](https://img.shields.io/badge/license-MIT-blue)

A modern, browser-based Tic-Tac-Toe game with strategic variants, computer opponents, original instrumental music and player progression. Built with vanilla HTML, CSS and JavaScript without a backend or external runtime dependencies.

![Game interface](screenshots/desktop.png)

## Features

- **Classic:** familiar three-in-a-row rules.
- **Vanish:** each player can keep only three marks; the oldest disappears on the next move. A 60-move cap prevents endless matches.
- **Blitz:** seven seconds per turn; timing out forfeits the round.
- Single-player against easy (random), medium (tactical) or hard (Minimax with alpha-beta pruning) opponents; Vanish uses a depth-limited search.
- Local two-player mode, separate scores, match history, XP and achievements.
- Three original instrumental tracks (lo-fi, arcade and piano), local audio file selection, independent volume controls, victory and draw melodies and animated confetti.
- Responsive dark and arcade themes, keyboard shortcuts (1–9), reduced-motion support and browser-local progress.

## Getting started

Download or clone the repository, keeping the directory structure intact. Open `index.html` in a modern browser, or run a local server from the project folder:

```bash
python -m http.server 8000
```

Visit `http://localhost:8000`. Select a mode, then click a square or use keys 1–9. Audio starts after user interaction. Custom songs are selected locally, are not uploaded and must be reselected after reload. Offline use requires the downloaded project assets; there is no service worker.

## Source layout

```text
index.html          # Game interface
style.css           # Responsive design and animation
game.js             # Rules, AI search, audio, scoring and persistence
assets/
  logo.svg          # Logo and favicon
  audio/            # Three bundled MP3 soundtracks
screenshots/        # Browser preview screenshots
LICENSE
```

## Publish with GitHub Pages

1. Create a public repository named `three-in-a-row-evolved` and upload all project files and folders to the repository root on `main`.
2. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`. Save.
3. Once Pages reports a successful deployment, open the published URL displayed in Settings. For the intended account and repository name, the expected address is `https://rameenkvr.github.io/three-in-a-row-evolved/` (not active until deployed).

## Technical notes

The hard AI recursively evaluates possible moves, pruning branches that cannot improve its current decision. Classic and Blitz search the remaining board; Vanish uses a bounded search to keep gameplay responsive. Browser local storage saves progression, theme and audio preferences on the current origin. No accounts, online multiplayer or server-side leaderboard are included.

## Roadmap

- Daily challenges and additional variants
- Optional online multiplayer and shared leaderboard
- Additional accessibility and automated cross-browser tests

## License

MIT — see [LICENSE](LICENSE). Bundled soundtracks are the original instrumental assets from V4. Custom songs are not distributed with this project.
