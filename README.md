# Diablo IV (the console edition)

A tiny turn-based roguelike in C, played in the terminal. Pick a difficulty, walk your hero `P` across the grid and fight every monster `M` until none are left. First-year team project at Université de Lorraine, 2023.

## Gameplay

- The number of monsters grows with the difficulty (`2 * difficulty + 3`).
- Move onto a monster's cell to attack it; damage is random and the fight goes on until the monster dies.
- The game ends when every monster is dead.

## Layout

```
main.c            game loop
player.c/.h       player creation and movement
monster.c/.h      monster list
output.c/.h       board display
const.c/.h        constants
*_test.c          tests
```

## Building

Windows only (uses `conio.h`), with MinGW:

```bash
gcc -c monster.c -o monster.o
gcc -c player.c -o player.o
gcc -c output.c -o output.o
gcc -c const.c -o const.o
gcc main.c monster.o player.o output.o const.o -o main
./main
```

## Authors

[Denys Shcherba](https://github.com/sstrigidae) and [Ivan Osadtsiv](https://github.com/noyorez).
