# Tic-Tac-Toe

A minimal, browser-based Tic-Tac-Toe game for two local players. Built with HTML, CSS and vanilla JavaScript, it supports alternating turns, detection of all eight winning lines, board locking after a win, and quick game resets.

[Report an issue](https://github.com/Phinix-Morgan/tic-tac-toe-game/issues)

## Features

- Two-player gameplay on a shared 3 × 3 board.
- Alternating O and X turns, with O moving first.
- Detection of horizontal, vertical and diagonal wins.
- Disabled occupied cells to prevent overwriting moves.
- Winner announcement and board locking after a win.
- Reset and new-game controls.

## Technology stack

| Technology | Purpose |
| --- | --- |
| HTML5 | Board cells, winner message and game controls |
| CSS3 | Board layout, styling and responsive viewport units |
| JavaScript | Turn management, win detection and game reset |

## Getting started

### Prerequisites

- A modern web browser with JavaScript enabled.
- Git, if cloning the repository. Alternatively, download and extract the source ZIP.
- Python 3, only if using the optional local HTTP server.

No external libraries, npm installation, build step, API keys, environment variables or backend are required.

### 1. Get the source

```bash
git clone https://github.com/Phinix-Morgan/tic-tac-toe-game.git
cd tic-tac-toe-game
```

### 2. Run locally

**Option A — open directly**

Open `index.html` in your browser. On Linux, you can run `xdg-open index.html` from the repository root.

**Option B — serve over HTTP**

```bash
python3 -m http.server 8000
```

On Windows, use `py -m http.server 8000` if Python is installed via the Python launcher.

Open [http://localhost:8000](http://localhost:8000). Press `Ctrl+C` in the terminal to stop the server.

## How to play

1. Player O selects an empty cell to make the first move.
2. Player X selects another empty cell.
3. Alternate turns until a player places three identical marks in a row, column or diagonal.
4. When a winner is found, the game displays the winning mark and disables the board.
5. Select **New-Game** after a win or **Reset-Game** to clear the board and restart with O.

If all nine cells are filled and there is no winner, select **Reset-Game**. The current version does not display a separate draw announcement.

## Game logic

Cells are indexed from 0 to 8:

```text
 0 | 1 | 2
---+---+---
 3 | 4 | 5
---+---+---
 6 | 7 | 8
```

The implementation checks eight possible winning combinations after each move.

| Type | Winning combinations |
| --- | --- |
| Rows | [0, 1, 2], [3, 4, 5], [6, 7, 8] |
| Columns | [0, 3, 6], [1, 4, 7], [2, 5, 8] |
| Diagonals | [0, 4, 8], [2, 4, 6] |

```mermaid
flowchart TD
    A[Start with Player O] --> B[Select an empty cell]
    B --> C[Set mark and disable cell]
    C --> D[Check all winning patterns]
    D -->|Winner found| E[Show winner and disable board]
    D -->|No winner| F{Empty cells remaining?}
    F -->|Yes| G[Next player's turn]
    G --> B
    F -->|No| H[Board full; manual reset required]
    E --> I[Reset or new game]
    H --> I
    I --> A
```

The board stores marks in the rendered buttons, while a Boolean variable tracks whose turn it is. A reset clears the cells, enables them again, hides the winner message and restores O as the starting player.

## Project structure

```text
tic-tac-toe-game/
├── index.html    # Board, buttons and winner message
├── app.js        # Turn logic, winning patterns and reset
├── style.css     # Game layout and styling
└── README.md
```

## Manual verification

Use the cell indices above when checking the game.

| Check | Expected behavior |
| --- | --- |
| Open the game | Board is empty; O moves first. |
| Select an occupied cell again | Existing mark remains unchanged. |
| Select cells 0, 3, 1, 4, 2 in sequence | O wins across the top row. |
| After a win, try another empty cell | The board remains disabled. |
| Fill the board without a winning line | No draw message is currently shown; reset manually. |
| Select New-Game or Reset-Game | Board clears, cells are enabled and O moves first again. |

## Deployment

This project is a static website. Publish the repository root with `index.html` as the entry point on any static hosting service. For GitHub Pages, select the branch containing the application and the root (`/`) folder under **Settings → Pages**.

## Limitations

- Explicit draw detection and a draw announcement are not implemented.
- Two local players only; no AI opponent or online multiplayer.
- Match history and persistent scores are not implemented.
- Game progress is cleared when the page is refreshed.

If the board styling or interactions are missing, verify that `style.css` and `app.js` remain alongside `index.html` and that JavaScript is enabled.

## License

The original project documentation identifies the MIT License. A standalone license file has not yet been included in the repository.
