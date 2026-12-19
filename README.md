# Matematyczna Wyprawa

A simple math game for kids that runs in a web browser. The game is in Polish.

Practise adding, subtracting, multiplying and dividing (whole numbers only, no remainders) with numbers up to 100 (no zeros).

## How to play

Open `index.html` in any browser. There is nothing to install and no server is needed.

1. Pick a mission: adding, subtracting, multiplying, dividing, or a mix.
2. Choose the difficulty:
   - adding and subtracting: count up to 10, 20, 30, 50 or 100
   - multiplying and dividing: pick one or more times tables (1–10); division always comes out even
3. Answer 10 questions with the on-screen keypad or the keyboard.

## Features

- A correct answer on the first try gives 10 points, and on the second try 5. After two misses the game shows the answer.
- Streaks, a star rating and a list of missed questions at the end of each round.
- A separate high score for each difficulty setting.
- 21 achievements, with a list of unlocked and locked ones.
- Records and achievements are saved in the browser (`localStorage`), so they persist between sessions on the same browser and device.

## Development

The whole game is one file, `index.html`, with inline CSS and JavaScript and no dependencies. See `CLAUDE.md` for notes on the structure.
