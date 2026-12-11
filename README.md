# 🎮 Neon Ball Catch – AR Edition

An interactive augmented reality-style game that lets players control a virtual paddle using hand gestures through a webcam.

## 📌 Project Overview

Neon Ball Catch is a Python-based computer vision game that uses MediaPipe and OpenCV to track the player's index finger and control a neon paddle.

The objective is to catch a falling ball, increase your score, and survive as the ball gets faster.

## ✨ Features

- Real-time hand tracking using webcam.
- Index finger-controlled paddle.
- Neon-style game interface.
- Ball collision detection.
- Automatic score tracking.
- Increasing ball speed.
- Restart functionality.
- Keyboard-based game controls.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming |
| OpenCV | Computer vision and webcam |
| MediaPipe | Hand tracking |
| NumPy | Numerical operations |

## 📂 Project Structure

```text
bouncing-ball-game/
│
├── main.py
├── README.md
├── requirements.txt
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Shripadg22/bouncing-ball-game.git
```

### 2. Open project folder

```bash
cd bouncing-ball-game
```

### 3. Create virtual environment

```bash
python -m venv .venv
```

### 4. Activate environment

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the game

```bash
python main.py
```

Allow webcam access when prompted.

## 🎯 How to Play

1. Start the game and bring your hand into the webcam frame.
2. The application detects your index finger.
3. Move your index finger left or right to control the paddle.
4. Catch the falling ball to increase your score.
5. The ball becomes faster as your score increases.
6. Press `SPACE` to restart.
7. Press `ESC` to exit.

## 🔮 Future Enhancements

- Multiple difficulty levels.
- High-score leaderboard.
- Sound effects.
- Additional game modes.
- Improved gesture recognition.

## 👨‍💻 Developer

**Shripad Ghayal**

GitHub: https://github.com/Shripadg22

LinkedIn: https://www.linkedin.com/in/shreepad-ghayal-a232a3368

---

⭐ If you enjoy this project, consider giving it a star!