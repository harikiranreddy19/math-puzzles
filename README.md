# 🧮 MathCrunch — Brain Puzzles

A fun, interactive math puzzle website you can play right in your browser. No frameworks, no installs — just a single HTML file.

## 🎮 Features

- **4 Puzzle Categories**
  - **Arithmetic** — Addition, subtraction, multiplication, division
  - **Algebra** — Solve for x with one or two variables
  - **Sequences** — Arithmetic, geometric, and Fibonacci-style patterns
  - **Word Problems** — Real-world math scenarios

- **3 Difficulty Levels** — Each category generates easy, medium, and hard puzzles
- **Score & Streak Tracking** — Earn more points for harder puzzles and longer streaks
- **Accuracy Stats** — Track how well you're doing over time
- **Instant Feedback** — Know right away if your answer is correct

## 🚀 Live Demo

👉 [Play MathCrunch](https://yourusername.github.io/math-puzzles)

> Replace `yourusername` with your actual GitHub username after deploying.

## 📁 Project Structure

```
math-puzzles/
├── index.html    # The entire app — HTML, CSS, and JavaScript in one file
└── README.md     # This file
```

## 🛠️ How to Run Locally

No setup needed. Just open the file in your browser:

```bash
# Option 1: Double-click index.html in your file explorer

# Option 2: From the terminal
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

## 🌐 Deploy to GitHub Pages

1. Fork or clone this repository
2. Go to **Settings → Pages**
3. Set source to **Deploy from branch → main → / (root)**
4. Click **Save**
5. Your site will be live at `https://yourusername.github.io/math-puzzles`

## 🧩 How Puzzles Are Generated

All puzzles are randomly generated in JavaScript — no puzzle is ever exactly the same.

| Type | How it works |
|------|-------------|
| Arithmetic | Random numbers and operations, scaled by difficulty |
| Algebra | Generates a valid equation and solves for x |
| Sequences | Picks a pattern (linear/geometric/Fibonacci) and hides the last term |
| Word Problems | Fills in random values into real-world templates |

## 📄 License

Free to use, share, and modify. No attribution required.
