# Game Launcher (C++, OOP)

A console-based multi-game launcher demonstrating OOP fundamentals: inheritance, polymorphism (via a `Game` base class with `play_or_not()` overrides), and encapsulation across three mini-games.

## Games Included
1. **Quiz** — two-player trivia with score tracking
2. **Hangman** — classic word-guessing game
3. **Brick Breaker** — paddle-and-ball arcade game with 3 difficulty levels, rendered as a console/ASCII simulation (rewritten from the original SFML graphics version for cross-platform terminal play — see Notes)

## Tech Stack
`C++17` · Object-Oriented Programming (inheritance, polymorphism) · File I/O

## Demo (actual run output — Brick Breaker, Easy difficulty)
```
[Difficulty: Easy]
Frame 0   | Points: 0  | Bricks left: 30
Frame 20  | Points: 2  | Bricks left: 29
Frame 40  | Points: 3  | Bricks left: 27
Frame 100 | Points: 7  | Bricks left: 24
Frame 200 | Points: 16 | Bricks left: 14
Frame 240 | Points: 18 | Bricks left: 12
...
All bricks cleared - You win!
Final Points: 30
```

## Run It
```bash
g++ -std=c++17 main.cpp -o game_launcher
./game_launcher
```
No external libraries required — runs in any standard terminal.

## Notes
The original Brick Breaker used the **SFML** graphics library and Windows-only APIs (`windows.h`), making it Windows-locked and unable to run in most environments (including CI, codespaces, or recruiters' machines without SFML installed). It's been rewritten here as a self-contained ASCII/console simulation — same collision, scoring, and difficulty logic — so the entire launcher runs anywhere with just a C++ compiler. The paddle auto-tracks the ball since real-time keyboard input isn't available in a plain terminal loop.
