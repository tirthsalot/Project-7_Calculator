# 🧮 C Language Calculator Project

## 📌 Project Title

**Simple Calculator in C**
Online GDB : https://onlinegdb.com/8lkFyrxYu

---

## 📖 Description

This project is a **menu-driven calculator program** written in the C programming language. It allows users to perform basic arithmetic operations such as:

* Addition (+)
* Subtraction (-)
* Multiplication (*)
* Division (/)
* Modulus (%)

The program runs continuously until the user chooses to exit.

---

## ⚙️ Features

* User-friendly menu system
* Uses functions for each operation
* Infinite loop for repeated calculations
* Handles division by zero error
* Simple and easy-to-understand logic

---

## 🛠️ Technologies Used

* C Programming Language
* Standard Input/Output Library (`stdio.h`)

---

## ▶️ How to Run

1. Copy the code into a file named `calculator.c`
2. Open terminal or command prompt
3. Compile the program:

   ```bash
   gcc calculator.c -o calculator
   ```
4. Run the program:

   ```bash
   ./calculator
   ```

---

## 🧑‍💻 How It Works

1. Program displays a menu with options
2. User selects an operation (1–5)
3. User enters two numbers
4. Selected operation is performed using functions
5. Result is displayed
6. Program repeats until user presses `0`

---

## 📂 Functions Used

| Function | Description                |
| -------- | -------------------------- |
| `add()`  | Returns sum of two numbers |
| `sub()`  | Returns difference         |
| `mul()`  | Returns multiplication     |
| `div()`  | Returns division           |
| `mod()`  | Returns modulus            |

---

## ⚠️ Important Notes

* Division by zero is handled safely
* Integer division is used (no decimal output)
* `%` operator works only with integers

---

## 🚀 Future Improvements

* Add floating-point support
* Add power and square root functions
* Create GUI version
* Improve error handling

---

## 📸 Sample Output

```
Press 1 for +
Press 2 for -
Press 3 for *
Press 4 for /
Press 5 for %
Press 0 for exit

Enter your choice: 1
Enter Digit1: 10
Enter Digit2: 5
Addition 15
```

---



This project is open-source and free to use for learning purposes.
