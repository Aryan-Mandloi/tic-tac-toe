# 🎮 Tic-Tac-Toe Game

A clean, modern, and fully responsive classic **Tic-Tac-Toe** game built using vanilla HTML5, CSS3, and JavaScript (ES6+). 

This project features an interactive two-player interface with automated win checking, game-draw detection, and seamless state-reset capabilities.

---

## ✨ Features

- **🎮 Dual-Player Gameplay**: Alternate turns smoothly between **Player O** and **Player X** (Player O starts first).
- **🏆 Win Detection**: Instantly analyzes every move against the 8 standard winning combinations on a 3x3 grid to announce the winner.
- **🤝 Smart Draw Detection**: Recognizes when all 9 grid spaces are filled with no winner and declares a draw.
- **🎨 Premium Pastel Theme**: Utilizes a carefully selected color palette:
  - Deep Teal background (`#548687`)
  - Pastel Cream game tiles (`#ffffc7`)
  - Warm Red player text (`#b0413e`)
- **📱 Fully Responsive Design**: Built with responsive `vmin` and `flexbox` units, making the grid fit flawlessly on mobile, tablet, and desktop screens.
- **🔄 Fast Resets**: Dynamic **Reset** and **New Game** buttons to wipe the board and start a fresh match instantly.

---
what a game yrr

## 📂 Project Structure

```bash
├── index.html     # Semantic HTML5 game structure
├── style.css      # Core CSS styling, grid system, responsive rules, and theme
└── app.js         # Interactive gameplay logic, event listeners, and win algorithms
```

---

## 🛠️ Built With

* **HTML5**: Semantic tags for solid accessibility and layout.
* **CSS3**: Dynamic layouts, shadow effects, and custom responsiveness.
* **JavaScript (ES6)**: Modern JS utilizing query selectors, array iterations, and arrow functions to power the game engine.

---

## 🚀 How to Run Locally

You don't need any complex build tools to run this game! Just follow these easy steps:

1. **Clone or Download the Repository**:
   If you have Git set up:
   ```bash
   git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
   ```
   Or download the files as a ZIP and extract them.

2. **Open in Browser**:
   - Double-click the `index.html` file to run it in any modern browser (Chrome, Firefox, Edge, Safari).
   - Alternatively, if using VS Code, right-click `index.html` and select **Open with Live Server**.

---

## 🧠 Behind the Logic (`app.js`)

The win checking mechanism maps the 9 grid boxes to indexes `0` through `8` and checks them against multi-dimensional array patterns:

```javascript
const winPatterns = [
  [0, 1, 2], // Row 1
  [0, 3, 6], // Column 1
  [0, 4, 8], // Diagonal 1
  [1, 4, 7], // Column 2
  [2, 5, 8], // Column 3
  [2, 4, 6], // Diagonal 2
  [3, 4, 5], // Row 2
  [6, 7, 8]  // Row 3
];
```

Every time a tile is clicked, the script:
1. Places the player's symbol (`X` or `O`).
2. Disables the box to prevent overriding moves.
3. Checks if any pattern in `winPatterns` contains three matching non-empty values.
4. Triggers the victory banner if a match is found, or shows the Draw banner if 9 turns have elapsed with no winner.
