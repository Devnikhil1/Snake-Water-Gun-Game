# Snake, Water, Gun Game 🎮

A simple C program to play the **Snake, Water, Gun** game (similar to Rock, Paper, Scissors) against the computer.

---

## 📝 Description
This project allows you to play the classic **Snake, Water, Gun** game against a computer opponent.  
The computer's choice is generated randomly, and the winner is decided based on the rules:

- **Snake** drinks **Water** → Snake wins 🐍💧
- **Water** douses **Gun** → Water wins 💧🔫
- **Gun** kills **Snake** → Gun wins 🔫🐍

---

## ⚙️ Features
- Randomized computer moves using `rand()` and `time()` functions.
- Simple CLI interface.
- Instant results after each match.
- Lightweight and beginner-friendly C code.

---

## 📌 Rules
- **0** → Snake 🐍  
- **1** → Water 💧  
- **2** → Gun 🔫  

| Player | Computer | Result        |
|--------|----------|--------------|
| Snake  | Water    | Player Wins  |
| Snake  | Gun      | Computer Wins|
| Water  | Gun      | Player Wins  |
| Water  | Snake    | Computer Wins|
| Gun    | Snake    | Player Wins  |
| Gun    | Water    | Computer Wins|
| Same   | Same     | Draw         |

---

## 🖥️ How to Run
1. **Clone this repository**
    ```bash
    git clone https://github.com/<your-username>/snake-water-gun.git
    ```
2. **Navigate to the project folder**
    ```bash
    cd snake-water-gun
    ```
3. **Compile the program**
    ```bash
    gcc main.c -o game
    ```
4. **Run the executable**
    ```bash
    ./game
    ```

---

## 📷 Sample Output
