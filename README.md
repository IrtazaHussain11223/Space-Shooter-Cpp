# 🚀 Space Shooter: Console Edition
A high-performance, retro-style arcade shooter built in C++ using the Windows API.

---

## 📌 Project Overview
This project is a 2D space shooter developed for the Windows console. It demonstrates core programming concepts such as **Game Loops**, **Collision Detection**, **Real-time Input Processing**, and **Console Buffer Management**.

The game features three difficulty levels, a scoring system, and a lives management system, providing a complete arcade experience within a terminal window.

---

## 🎮 How to Play

### Controls
| Key | Action |
| :--- | :--- |
| **A / Left Arrow** | Move Ship Left |
| **D / Right Arrow** | Move Ship Right |
| **Spacebar** | Fire Laser Cannon |
| **Esc** | Reset Game / Statistics |
| **Q / R** | Quit or Restart (Game Over Screen) |

### Objective
- Destroy the incoming aliens (`■`) to earn **10 points** each.
- Avoid letting aliens reach your ship's row.
- Survive as long as possible with your 5 lives!

---

## 💻 Technical Implementation Details

### Core Logic
- **Game Loop:** The game runs on a continuous `while(true)` loop that synchronizes input, physics, and rendering.
- **Collision System:** Uses coordinate-based checking between the `Bullet` struct array and the `enemy` 2D grid.
- **Difficulty Scaling:** The `framecounter` logic adjusts the enemy spawn rate based on user selection (Easy: 30ms, Medium: 20ms, Hard: 10ms).
- **Rendering:** Implements `SetConsoleCursorPosition` instead of `system("cls")` for the main draw call to minimize screen flickering.

### Key Functions
- `DrawScreen()`: Handles the ASCII rendering and color-coding using `SetConsoleTextAttribute`.
- `ProcessInput()`: Non-blocking input handling using `_kbhit()` and `_getch()`.
- `moveenemydown()`: Updates the enemy positions using a reverse-loop matrix transformation.

---

## 🛠️ Setup & Installation

### Prerequisites
- **Operating System:** Windows 10/11 (Required for `windows.h`).
- **Compiler:** Any standard C++ compiler (MinGW, MSVC).

### Execution Steps
1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/YOUR_USERNAME/Space-Shooter-Cpp.git](https://github.com/YOUR_USERNAME/Space-Shooter-Cpp.git)
