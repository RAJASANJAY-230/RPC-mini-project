# 🪨📄✂️ Rock Paper Scissors – Python

A simple and interactive **Rock Paper Scissors game built using Python**. The player competes against the computer, which randomly selects Rock, Paper, or Scissors.

This project is beginner-friendly and demonstrates basic Python concepts such as **loops, conditional statements, user input, and random number generation**.

---

## 🎮 Game Rules

| Player      | Computer    | Winner   |
| ----------- | ----------- | -------- |
| 🪨 Rock     | 📄 Paper    | Paper    |
| 🪨 Rock     | ✂️ Scissors | Rock     |
| 📄 Paper    | ✂️ Scissors | Scissors |
| Same choice | Same choice | Draw     |

---

## ✨ Features

* 🎯 Interactive command-line gameplay
* 🤖 Computer makes a random choice
* ✅ Input validation
* 🏆 Automatic winner determination
* 🔄 Option to play multiple rounds
* 👋 Exit option after each round
* 🐍 Written completely in Python

---

## 🛠️ Technologies Used

* **Python 3**
* `random` module

---

## 📁 Project Structure

```text
Rock-Paper-Scissors/
│
├── rock_paper_scissors.py
└── README.md
```

---

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/rock-paper-scissors.git
```

### 2. Open the project folder

```bash
cd rock-paper-scissors
```

### 3. Run the Python program

```bash
python rock_paper_scissors.py
```

---

## 🕹️ How to Play

When the game starts, choose one of the following:

```text
Enter your choice

1 - Rock
2 - Paper
3 - Scissors
```

Enter the corresponding number.

For example:

```text
Enter your choice: 1

User choice is: Rock
Now it's Computer's Turn...

Computer choice is: Scissors

Rock vs Scissors

<== User wins! ==>
```

After each round, the game asks:

```text
Do you want to play again? (Y/N)
```

Enter:

```text
Y
```

to continue or:

```text
N
```

to exit.

---

## 🧠 Concepts Demonstrated

This project demonstrates several fundamental Python concepts:

### 1. Random Number Generation

The `random` module is used to generate the computer's choice:

```python
comp_choice = random.randint(1, 3)
```

### 2. Conditional Statements

`if`, `elif`, and `else` are used to determine the player's and computer's choices and the winner.

### 3. While Loops

The `while` loop allows the player to play multiple rounds.

### 4. Input Validation

The program checks whether the entered choice is between `1` and `3`.

### 5. User Input

The `input()` function is used to receive choices from the player.

---

## 📌 Future Improvements

The project can be enhanced by adding:

* 📊 Player and computer score tracking
* 🏅 Best-of-3 / Best-of-5 mode
* 🎨 Graphical User Interface (GUI)
* 🌐 Web-based version
* 🔊 Sound effects
* 🧠 Difficulty levels
* 📈 Game statistics
* 👥 Multiplayer mode

---

## 👨‍💻 Author

**Your Name**

If you found this project useful, consider giving the repository a ⭐!

---

## 📄 License

This project is open-source and available for educational purposes.
