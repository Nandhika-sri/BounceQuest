# 🎮 Bounce Quest

**Bounce Quest** is a browser-based arcade game built using **HTML, CSS, and JavaScript**. The player controls a paddle to keep the bouncing ball alive, collect coins, avoid obstacles, and progress through different levels.

The project focuses on creating an interactive game completely from the frontend without using external game engines.

## ✨ Features

* 🎮 Player name input
* ⏳ Countdown before gameplay
* 🔵 Bouncing ball mechanics
* 🎯 Paddle control using keyboard
* ❤️ Three-life system
* ⭐ Dynamic score system
* 🪙 Coin collection
* 🔥 Combo scoring
* 🏆 Rank and leaderboard system
* 🟢 Level 1 – Training Arena
* 🔵 Level 2 – Moving Arena
* ⚡ Speed boost power-up
* 🚧 Multiple obstacles
* ⏸️ Pause and resume
* 💥 Game-over screen
* 🏁 Level completion screen
* 👑 Champion status after completing all levels
* 💾 Leaderboard stored using browser `localStorage`
* 📱 Responsive layout for smaller screens
* ✨ Neon/futuristic game interface

## 🕹️ How to Play

1. Enter your player name.
2. Click **Start Game**.
3. Wait for the `3 → 2 → 1 → GO!` countdown.
4. Use the **Left Arrow** and **Right Arrow** keys to move the paddle.
5. Keep the ball from falling.
6. Collect coins to increase your score.
7. Build combos to earn more points.
8. Avoid obstacles.
9. Collect the ⚡ speed boost when available.
10. Complete Level 1 to unlock Level 2.
11. Complete both levels to become the **Champion**.

### Controls

| Key            | Action            |
| -------------- | ----------------- |
| ⬅️ Left Arrow  | Move paddle left  |
| ➡️ Right Arrow | Move paddle right |
| Space          | Pause / Resume    |

## 🧩 Game Levels

### 🟢 Level 1 – Training Arena

The first level introduces the basic gameplay mechanics.

**Objective:**

* Keep the ball alive
* Collect all coins
* Avoid obstacles
* Build your score

### 🔵 Level 2 – Moving Arena

The second level increases the difficulty with dynamic obstacles.

**Includes:**

* Moving walls
* Rotating obstacles
* Spikes
* More coins
* ⚡ Speed Boost

**Objective:**
Survive the increased difficulty and collect all available coins.

## 🏆 Scoring System

The game uses a combo-based scoring system.

```text
First Coin   → +25
Second Coin  → +50
Third Coin   → +75
Fourth Coin  → +100
```

Higher combos result in higher scores.

The leaderboard automatically stores the highest scores using browser `localStorage`.

## 🛠️ Technologies Used

* **HTML5** – Game structure
* **CSS3** – Game interface, animations and visual effects
* **JavaScript** – Game logic and interactions
* **DOM Manipulation** – Dynamic game objects
* **localStorage** – Leaderboard persistence
* **requestAnimationFrame()** – Game loop and animation

## 📁 Project Structure

```text
Bounce-Quest/
│
├── index.html
├── style.css
├── script.js
└── README.md
```

> If the current version contains HTML, CSS and JavaScript in a single `index.html` file, the project can later be separated into `style.css` and `script.js` for better maintainability.

## 🚀 Running the Project

No installation or external dependencies are required.

### Option 1 – Browser

Download or clone the repository and open:

```text
index.html
```

in a web browser.

### Option 2 – VS Code

1. Open the project folder in VS Code.
2. Open `index.html`.
3. Use **Live Server** if installed.
4. Open the generated browser page.
5. Start playing.

## 📸 Future Improvements

Planned improvements include:

* 🎵 Background music and sound effects
* 🌟 Particle effects
* 🌀 Gravity-based levels
* 🔴 Laser obstacles
* 🛡️ Shield power-up
* 💎 Gem collection
* 🛒 In-game shop
* 🎨 Custom ball and paddle skins
* 👾 Boss battle
* 📱 Mobile touch controls
* 🌎 Multiple game environments
* 📊 Advanced leaderboard
* 🎯 Daily challenges

## 🎯 Learning Objectives

This project was created to practice:

* JavaScript fundamentals
* DOM manipulation
* Event handling
* Collision detection
* Game loops
* CSS animations
* Browser storage
* UI/UX design
* Problem solving
* Frontend project development

## 👩‍💻 Author

**Nandhikasri**

B.E. Electronics and Communication Engineering

This project was developed as a frontend game project to strengthen practical skills in **HTML, CSS, and JavaScript**.

---

⭐ If you like the project, consider giving the repository a star!
