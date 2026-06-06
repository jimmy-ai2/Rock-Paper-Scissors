# Rock, Paper, Scissors

A command-line implementation of the classic hand game where the player competes against a computer opponent across multiple rounds, with a full win tally displayed at the end.

---

## Features

- **Player vs. Computer:** The computer makes a random pick each round, giving the player a fair and unpredictable opponent every time.
- **Multi-Round Sessions:** The game runs in a continuous loop, letting the player play as many rounds as they want before choosing to quit.
- **Win Tracking:** Keeps a running count of both player and computer wins across the session and displays the final tally on exit.
- **Graceful Quit:** The player can type `Q` at any point to end the session and see their overall results.
- **Input Handling:** Ignores unrecognized inputs and re-prompts the player without interrupting the game flow.

---

## Tech Stack

- **Python 3:** Core language powering all game logic, input handling, and output formatting.
  - **`random` module:** Used to randomly select the computer's pick each round via `random.randint()`.
  - **`while` Loop:** Keeps the game running across multiple rounds until the player quits.
  - **Lists:** Stores the valid options (`rock`, `paper`, `scissors`) for both validation and computer selection.
  - **f-Strings:** Used to display the computer's pick and the final win counts in a clean, readable format.
  - **`.lower()`:** Normalizes player input so the game accepts any casing variation.

---

## How to Use

1. **Run the Script:** Execute the file from your terminal with `python rock-paper-scissors.py`.
2. **Make Your Pick:** Type `Rock`, `Paper`, or `Scissors` and press Enter to play a round.
3. **See the Result:** The game reveals the computer's pick and tells you whether you won or lost.
4. **Keep Playing:** Continue for as many rounds as you like — wins are tracked throughout the session.
5. **Quit and See Results:** Type `Q` to exit. Your final win totals will be displayed before the program closes.

---

## Future Improvements

- **Draw Detection:** Currently ties are counted as computer wins — adding proper draw logic would make scoring accurate.
- **Score Display Per Round:** Show a running scoreboard after each round so the player always knows where they stand.
- **Lizard & Spock Expansion:** Extend the game to the five-option variant for added complexity and variety.
- **Replay Confirmation:** Add a cleaner exit flow that summarizes the session before asking if the player wants to play again.

---

## 👤 About

This project was developed as a foundational Python exercise to demonstrate core programming concepts including randomness, conditional logic, and session state tracking. It prioritizes **straightforward, readable structure** — showing how a classic game can be faithfully recreated with minimal code.
