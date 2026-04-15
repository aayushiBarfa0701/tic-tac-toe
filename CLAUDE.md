# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single-file browser-based Tic Tac Toe game (`tictactoe.html`). No build tools, no dependencies, no server — open the file directly in a browser to run it.

## Running the Game

```bash
# Windows — open in default browser
cmd.exe /c start "" "tictactoe.html"
```

## Architecture

Everything lives in one file (`tictactoe.html`) with three sections:

- **HTML** — static board (9 `.cell` divs with `data-i` indices 0–8), scoreboard, mode toggle
- **CSS** — dark theme (`#1a1a2e` background, `#e94560` red for X, `#a8dadc` teal for O), all layout via CSS Grid/Flexbox, no external stylesheets
- **JavaScript** — vanilla JS, no frameworks

### Game Logic Flow

State is held in module-level vars: `board` (9-element string array), `current` (`'X'`/`'O'`), `gameOver`, `vsAI`.

Key functions:
- `init()` — resets board and DOM state, reads `aiToggle.checked` to set `vsAI`
- `handleClick(idx)` — entry point for all moves; calls `applyMove`, `checkWinner`, then triggers AI if applicable
- `checkWinner(b)` — checks all 8 win lines from `WINS` constant; returns `{ winner, line }` or `null`
- `endGame(result)` — marks `gameOver`, highlights winning cells, updates score display
- `minimax(b, isMax)` — recursive minimax; O is maximizer (+10), X is minimizer (−10)
- `bestMove()` — iterates empty cells, scores each with `minimax`, returns best index for O

### AI Mode

AI always plays as O. When `vsAI` is true and it's O's turn after a human move, a 300ms `setTimeout` fires `bestMove()` to simulate "thinking". The minimax is unbeatable — best outcome for human is a draw.

### Score Persistence

Scores (`{ X, O, Draw }`) are kept in a JS object in memory — they reset on page reload. "Reset Score" button zeroes them explicitly.
