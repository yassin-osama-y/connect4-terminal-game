# Connect 4 Terminal Game

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

A two-player Connect 4-style game that runs in the terminal. Players take turns dropping their pieces into a 10 x 10 board.

## Features

- Turn-based two-player gameplay
- Horizontal, vertical, and diagonal win detection
- Terminal-based board visualization
- Simple column-based input

## Player Symbols

| Player | Symbol |
| --- | --- |
| Player 1 | `R` |
| Player 2 | `B` |

The first player to connect four pieces horizontally, vertically, or diagonally wins.

## Requirements

- A C++ compiler with C++11 support or newer

## Build and Run

```bash
g++ -std=c++11 -Wall -Wextra -pedantic main.cpp -o connect4
./connect4
```

On Windows, run:

```powershell
g++ -std=c++11 -Wall -Wextra -pedantic main.cpp -o connect4.exe
.\connect4.exe
```

## Concepts Demonstrated

- 2D arrays
- Game-state management
- Conditional logic and loops
- Win-condition checking
- Console input and output

## License

This project is licensed under the MIT License.

