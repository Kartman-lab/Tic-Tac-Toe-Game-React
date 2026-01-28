# Tic-Tac-Toe Game – React

A small React application built for learning purposes.  
This project implements a two-player Tic-Tac-Toe (X / O) game with a modular, component-based architecture and derived state logic.

## Project Goals

- Understand React component composition
- Practice state management with `useState`
- Apply immutability principles
- Derive state instead of duplicating it
- Improve parent / child communication via props
- Build a clean and predictable UI flow

## Features

- Two-player Tic-Tac-Toe game (X / O)
- Automatic player switching
- Editable player names
- Move history log
- Winner detection
- Draw detection
- Rematch / reset functionality
- Disabled already selected squares

## Project Structure

### `App.jsx`

Main component and single source of truth.

Responsibilities:

- Stores global state (`players`, `gameTurns`)
- Derives:
  - active player
  - game board
  - winner
  - draw state
- Handles game logic and state updates
- Passes data and callbacks to child components

---

### `GameBoard.jsx`

Responsible for rendering the game board.

- Receives a derived board as a prop
- Renders rows and squares dynamically
- Disables already selected squares
- Notifies the parent component when a square is selected

---

### `Player.jsx`

Represents a player.

- Displays player name and symbol
- Allows editing the player name
- Highlights the active player
- Manages local UI state (edit mode)

---

### `Log.jsx`

Displays the move history.

- Renders a list of all played turns
- Shows which player selected which square

---

### `GameOver.jsx`

Displayed when the game ends.

- Shows the winner or a draw message
- Provides a rematch button to reset the game

---

### `winning-combinations.js`

Contains all possible winning combinations used to determine the game winner.

---

## React Concepts Used

- `useState`
- Controlled components
- Callback functions
- Immutable state updates
- Derived state (no duplicated state)
- Conditional rendering
- Component reusability
- Separation of logic and presentation

## Running the Project

1. Install dependencies:

```bash
   npm install
```

2. Start the server

```bash
npm run dev
```
