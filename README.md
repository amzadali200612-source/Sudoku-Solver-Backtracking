# 🧩 Sudoku Solver – Recursive Backtracking

An interactive, browser-based Sudoku Solver that demonstrates the **Recursive Backtracking Algorithm** through real-time visualization.

## 🚀 Project Overview

This project solves Sudoku puzzles using recursive backtracking. Instead of showing only the final answer, it allows users to watch the algorithm try values, detect invalid choices, backtrack, and find the correct solution.

## ✨ Features

- Supports 4×4, 6×6 and 9×9 Sudoku boards.
- Multiple difficulty levels: Easy, Medium and Hard.
- Interactive Sudoku board.
- Step-by-step solving animation.
- Pause, resume and solve instantly.
- Live statistics: placements, backtracks and elapsed time.
- Daily Sudoku challenge.
- Dark and light themes.
- Multiple language support.
- Recursion trace visualization.

## 🛠️ Technologies Used

- HTML5 – Structure
- CSS3 – Styling and responsive layout
- JavaScript ES6 – Solver and application logic
- Canvas API – Celebration animation
- LocalStorage – Saving user preferences

## 🧠 Algorithm Used

**Recursive Backtracking**

The algorithm follows four main steps:

1. Find an empty cell.
2. Try a possible number.
3. Check row, column and box constraints.
4. If a choice fails, undo it and try another number.

## 📊 Complexity Analysis

- Worst-case time: O(N^E × N²), using the project's stated upper-bound analysis.
- Space: O(N²) for the board, plus recursion and trace storage.

## ▶️ How to Run

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Select the board size and difficulty.
4. Generate a Sudoku puzzle.
5. Click **Animate Solve** to watch the algorithm.

No installation or backend is required.

## 📸 Screenshots

Screenshots of the application are available in the `screenshots` folder.

## 📂 Project Presentation

See the `presentation` folder for the project presentation.

## 🔮 Future Improvements

- Most Constrained Cell (MRV) algorithm.
- Forward checking.
- Unique-solution puzzle generation.
- Hint system and pencil marks.
- Comparison with other Sudoku-solving algorithms.

## 👨‍💻 Authors

- Shaik Amzad Ali
- Sivapuram Juhi

## 📚 References

- Introduction to Algorithms – Cormen et al.
- Introduction to the Design and Analysis of Algorithms – Anany Levitin.
- MDN Web Docs.

---

⭐ If you find this project useful, consider giving it a star!
