# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [1.3.4] — 2027-01-01

### Changed

- Vendored kit (`src/arcade/`) updated: the registry knows the three new arcade games, Mill, Dice poker and Missile defence,
  with their accent colours and the new Dice tag.
- README (English, German, Hungarian): the Zoltan's Arcade family table lists all twenty-four games.

## [1.3.3] — 2026-12-28

### Fixed

- Vendored kit (`src/arcade/`) updated: on phones (up to 640 px) a long stat label wraps to two lines and its column widens to
  fit it, instead of being cut off with an ellipsis; the German “best” label is “Rekord” (“Bestwert” was cut off at 375 px).
- Hungarian: the max-tile label “Legnagyobb lap” made the phone stat strip 21 px wider than its box at 320 px; it is “Max. lap”.
- German game-over text and README say “Rekord” as the stat does (they still said “Bestwert”).

## [1.3.2] — 2026-12-26

### Changed

- Vendored kit (`src/arcade/`) updated: the registry knows the three new arcade games, Reversi, Mahjong solitaire and Word guess,
  with their accent colours.
- README (English, German, Hungarian): the Zoltan's Arcade family table lists all twenty-one games.

## [1.3.1] — 2026-12-19

### Changed

- Vendored kit (`src/arcade/`) updated: the registry knows the three new arcade games, Checkers (Dáma), Sudoku and Nonogram,
  with their accent colours.
- README (English, German, Hungarian): the Zoltan's Arcade family table lists all eighteen games.

## [1.3.0] — 2026-11-14

### Added

- Rules dialog (button „Szabályok” / "Rules" / „Regeln”) with a merge diagram (8 + 8 → 16); opening it pauses the run.
- Finish early: a confirm, then the current score goes on the leaderboard and the run ends (outcome `finished`).
- Touch controls: swiping now uses the kit's `useSwipe` (Pointer Events); the board is a gesture board, so the page never scrolls or pull-to-refreshes under the finger; touch help in the Controls panel; layout fits 360 px portrait.
- Full screen button (native full screen, or an immersive page mode on iPhone); `viewport-fit=cover` for the iOS safe area.
- README in three languages (English, German, Hungarian); the family table lists all fifteen games.

### Changed

- The custom `useSwipeInput` hook is gone.
- R stays "New game" in this game (it does not open the Rules).

## [1.2.1] — 2026-11-14

### Changed

- Vendored kit (`src/arcade/`) updated: the registry knows the three new arcade games, Minesweeper, Solitaire and Ulti, with their accent colours.
- README: the Zoltan's Arcade family table lists all fourteen games.

## [1.2.0] — 2026-11-09

### Added

- Three languages: English, Hungarian and German, switchable in the top bar / settings and by `?lang=en|hu|de`; the choice is shared across the arcade (`arcade.lang`).
- Dental mode (off by default, shared `arcade.dental`, `?dental=1`): the numbers stay, the tile art grows from a milk tooth through permanent teeth to a golden crown at 2048. Presentation only: rules, scores, stats and saves are unchanged.

### Changed

- Numbers use the locale's digit grouping.
- Links now point to https://dulzoltan.hu/arcade/ (the arcade moved to its new domain).

## [1.1.2] — 2026-11-04

### Changed

- Vendored kit (`src/arcade/`) updated: the registry knows the eleventh arcade game, Texas Hold'em, with its accent colour.
- README: the Zoltan's Arcade family table lists all eleven games.

## [1.1.1] — 2026-11-01

### Changed

- Vendored kit (`src/arcade/`) updated: the registry knows the tenth arcade game, Nut Sort, with its accent colour.
- README: the Zoltan's Arcade family table lists all ten games.

## [1.1.0] — 2026-10-29

### Changed

- Vendored kit (`src/arcade/`) updated: the registry knows the three new arcade games — Breakout, Space Invaders and
  Connect Four — with their accent colours; the duel round-score docs mention Connect Four.
- README: the Zoltan's Arcade family table lists all nine games.

## [1.0.0] — 2026-10-25

### Added
- Shared Zoltan's Arcade kit (`src/arcade/`): unified stats, theme, standalone shell and UI.
- Embeddable `Game2048` component with the shared `ArcadeGameProps` contract (`embedded`, `onGameOver`, `onRunEnd`, `onStatusChange`).
- Autosave & resume of the run in progress (`arcade.session.2048`), including the undo history, with a strict validator.
- `Game2048Demo` attract mode driven by an expectimax-lite autopilot on the real move logic.
- Max tile in the stat strip; run outcome `win` when the largest tile is ≥ 2048.
- **U** undoes, **Esc** pauses, **Enter** acts like Space.
- Vitest + Testing Library test suite (merge rules, spawns, win/lose, undo, persistence, autopilot, component flows), `npm run check`, GitHub Actions CI.
- Code of Conduct, Contributing, Contributors and Security docs, issue/PR templates, favicon.

### Changed
- Score panel, overlays, buttons and panels use the shared arcade design system (dark & light theme); all game CSS is scoped in CSS Modules.
- A fresh board is playable immediately (no `idle` state); the run clock starts with the first move. The win choice counts as a pause for the arcade status.
- Undo is unavailable while paused and after the run has ended (the result is already recorded).
- High score now lives in `arcade.stats.2048`; the legacy `2048.highScore` key is migrated by the kit.
- Toolchain aligned with the arcade family: ESLint 9 flat config, Vitest 2.1, jsdom 25; base path is relative (`base: './'`).
- Tile font sizes scale with the board (container units), so the mini demo board and 5-digit tiles fit.

### Removed
- `ScoreBoard`, `Overlay`, `GameControls`, `useHighScore`, `useElapsedSeconds` and the global `styles/index.css` (replaced by the kit).

### Fixed
- `npm run typecheck` checked nothing (`tsc --noEmit` on the empty solution tsconfig); it now runs `tsc -b`.
- Game hotkeys fired with Cmd/Ctrl held (Cmd+R reloaded *and* restarted the board) and while typing in form fields.
- Restarting while the clock was running did not reset the timer (the interval kept its old baseline).
- Choosing *Continue* after a winning move that also locked the board left the game "running" with no possible move; it now ends the run.
- Undo while paused silently unpaused the game.
- Global CSS (`:root`, `html`, `body`, `*`) leaked into any host page.
- Overlay dialogs had no accessible name.

## [0.0.0] — 2026-04-26

- First playable release: 4×4 2048 with slide/merge animations, swipe input, win/continue, undo of the last 2 moves,
  timer and a `localStorage` high score.
