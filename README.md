# Card Game Engine

This project was originally developed as an exam project for the Programming 1 module.

<img src="shell.PNG" style="transform: scale(1.5); transform-origin: top left;"/>

## What is it?

The Card Game Engine lets you define your own **Game** by

- **Create Cards** (e.g., Lord of Dragons, Death Knight)
- **Create Properties** (e.g., `power` as an integer property, `race` as a string property).
- **Assign values** to those properties per card (e.g.,
  _Lord of Dragons_ → `power = 98`, `race = Dragon`; _Death Knight_ → `power = 94`, `race = Undead`).

- **Define rules**:
  - Integer rules (`power: >` → higher power wins).
  - String rules (`Undead wins against Dragon` → Undead beats Dragon).
- **Create decks**, add cards into them, and test battles between cards.
- A card **wins against another** if it wins **more rules** than the opponent.

**Example**:

Lord of Dragons (power=98, race=Dragon)
Death Knight (power=94, race=Undead)

Rules:

- power: >

- race: Undead wins against Dragon

Comparison:

Power: Lord of Dragons wins (98 > 94)

Race: Death Knight wins (Undead beats Dragon)

Result: **Draw** (each card wins 1 rule)

**Save your game**

You can also save your game and reuse it later.  
Saved games are stored in the `games/` folder.

Example of a saved game file (`Magic.game`):

<img src="game_example.PNG" />

## How to Try It

1. Clone the repository or download the project
2. Compile all files inside the src folder
3. Run the Main class
