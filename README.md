# 🎮 Tic Tac Toe (Game Hub Project)

A browser-based Tic Tac Toe game built using **HTML, CSS, and JavaScript**, featuring both **Player vs Player** and **Player vs AI** modes with multiple difficulty levels.

---

## 🚀 Features

* 🧑‍🤝‍🧑 Player vs Player mode
* 🤖 Player vs AI mode
* 🎯 Difficulty levels:

  * Easy (random moves)
  * Medium (basic strategy: win/block)
* 🧠 Win and draw detection
* 🔄 Restart game functionality
* 📱 Responsive grid-based UI

---

## 🧱 Tech Stack

* HTML5
* CSS3
* Vanilla JavaScript (ES6)

---

## 📂 Project Structure

```
tic-tac-toe/
│
├── index.html     # Game layout
├── style.css      # Styling
├── game.js        # Game logic (AI + rules)
```

---

## 🕹️ How to Play

1. Select game mode:

   * Player vs Player
   * Player vs AI

2. Choose difficulty (if AI mode):

   * Easy / Medium

3. Click on any cell to make a move

4. First player to align 3 marks wins:

   * Row
   * Column
   * Diagonal

5. Click **Restart** to play again

---

## 🧠 AI Logic Overview

* **Easy Mode**

  * Picks random empty cells

* **Medium Mode**

  * Attempts to win if possible
  * Blocks opponent's winning move
  * Falls back to random move

---

## 📸 Preview

(Add screenshots here later)

---

## 🔧 Future Improvements

* Hard mode using Minimax algorithm (unbeatable AI)
* Score tracking with localStorage
* Animations and sound effects
* Highlight winning combination
* Better UI/UX enhancements

---

## 🌐 Integration

This game is part of a larger **Game Hub** project that includes:

* Snake Game
* Sudoku
* Puzzle Game

---

## ▶️ How to Run

1. Clone the repository:

```
git clone https://github.com/sunny-kumar-rana/game-hub.git
```

2. Navigate to project folder:

```
cd game-hub/tic-tac-toe
```

3. Open `index.html` in your browser

---

## Test : http://sunny-kumar-rana.github.io/tic-tac-toe
