# Tetris

Move and rotate falling pieces to fill horizontal rows. Completed rows disappear, the blocks above them drop, and the score updates beside the board.

## Play locally

Download the repository and open [Tetris.html](Tetris.html) in a browser. Keep the JavaScript and CSS files in the same folder. The game starts automatically.

| Key | Action |
| --- | --- |
| A | Move left |
| D | Move right |
| W | Rotate |
| S | Drop one row |

Reload the page to start over.

## How it works

[TetrisBasics.js](TetrisBasics.js) draws the board on an HTML canvas, listens for keystrokes, and advances the active piece on a timer. When the piece lands, the game checks for complete rows before spawning the next piece.
