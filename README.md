# tic-tac-toe

A terminal tic-tac-toe game in C. You play `X` against the computer, which plays `O` and is written to never lose.

## Build

The whole game is one file, `main.c`. Any C compiler works:

```sh
gcc main.c -o tictactoe
./tictactoe
```

`tic tac.cbp` is the Code::Blocks project, if you prefer to open it there.

## How to play

1. The game first asks whether the computer should move first. Answer `y` or `n`.
2. On your turn, enter the row and the column of the square you want, both from 1 to 3, separated by a space. `2 3` is the middle row, right column.
3. The board is redrawn after every move. The game ends with `You Won !!!`, `You Lose !!` or `Draw !!!`.
