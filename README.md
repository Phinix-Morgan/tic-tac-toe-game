# Tic-Tac-Toe Game

A classic, interactive Tic-Tac-Toe web application built with a focus on clean logic, smooth user interaction, and a minimalist design.

## Features
* **Two-Player Mode:** Play locally with alternating turns for Player "O" and Player "X".
* **Real-time Win Detection:** Uses an optimized array matrix to evaluate standard winning combinations instantly upon every move.
* **Smart UI State Management:** Automatically disables grid spaces once a winner is declared to prevent post-game inputs.
* **Smooth Resetting:** Quick action buttons to wipe the grid, reset the states, and start a fresh match immediately.
* **Fully Responsive UI:** Built using relative viewport units (`vmin`, `vh`) to ensure a perfectly centered and scaled grid across mobile devices and desktop monitors.

## Project Structure
* `index.html` - The semantic structural blueprint containing the game container, interactive grid buttons, and notification panels.
* `style.css` - Custom style sheets providing a clean minimalist color palette, layout centering via Flexbox, card shadows, and responsive sizing.
* `app.js` - The core application logic governing state tracking, DOM event listeners, board clearing routines, and winning configuration lookups.

## Getting Started

1. Clone the repository to your local machine:
   ```bash
   git clone [https://github.com/Phinix-Morgan/tic-tac-toe-game.git](https://github.com/Phinix-Morgan/tic-tac-toe-game.git)
   
