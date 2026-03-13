# 📊 Data Analyzer and Transformer

A feature-rich **Python CLI application** that combines ***data input***, ***statistical analysis***, ***factorial computation***, ***filtering***, and ***sorting*** — all powered by **user-defined functions**.

---

## 📌 Project Overview

**Data Analyzer and Transformer** is a terminal-based Python program that allows users to build a ***1D array*** interactively and perform a wide range of ***analytical and transformational operations*** on it. The program is built around **8 user-defined functions (UDFs)** that handle everything from *sorting* and *filtering* to *recursion-based factorial calculation* and *statistical summaries*.

Every operation is cleanly separated into its own ***dedicated function***, making this a strong demonstration of **modular programming**, **recursion**, and **functional design** in Python.

---

## ✨ Features

- 📥 **Input Data** — Build a *custom 1D array* by entering elements one by one
- 📋 **Data Summary** — View *total elements*, *min*, *max*, *sum*, and *average* using ***built-in functions***
- 🔢 **Factorial Calculator** — Compute the ***factorial*** of any number using ***recursion***
- 🔍 **Filter by Threshold** — Extract all values ***greater than or equal to*** a user-defined threshold
- 🔃 **Sort Data** — Sort the array in ***Ascending*** or ***Descending*** order via a *nested sub-menu*
- 📊 **Dataset Statistics** — Display a *complete statistical breakdown* using ***multiple return values***
- 🚪 **Exit** — *Cleanly exit* the program with a farewell message
- ⚠️ **Invalid Input Handling** — Catches *unrecognized choices* using `case _` and re-prompts the user

---

## 🖥️ Program Walkthrough

### Step 1 — Main Menu (Program Interface)

When the program launches, the ***welcome message*** and **main menu** are displayed with all **7 available options** and a choice prompt.

![Main Menu](outputs/main_menu.PNG)

---

### Step 2 — Case 1: Input Data

Selecting **`1`** prompts the user to enter the ***size of the 1D array***, then input each element one by one. All elements are *appended* to the global `array` list and a *success message* is displayed.

> Example: Array of size **3** with elements **1, 2, 3** — entered successfully.

![Input Data](outputs/case1.PNG)

---

### Step 3 — Case 2: Display Data Summary

Selecting **`2`** calls ***five UDFs*** — `total()`, `smallest()`, `biggest()`, `add()`, and `division()` — and displays a complete **Data Summary** including *total elements*, *minimum*, *maximum*, *sum*, and *average*.

> Example: Array **[1, 2, 3]** → Total: **3**, Min: **1**, Max: **3**, Sum: **6**, Average: **2.0**

![Data Summary](outputs/case2.PNG)

---

### Step 4 — Case 3: Calculate Factorial

Selecting **`3`** prompts the user for a number and computes its ***factorial*** using the ***recursive `factorial()` function***. The base case handles `0` and `1`, while all other values are solved through *recursive self-calls*.

> Example: **Factorial of 5 = 120**

![Factorial](outputs/case3.PNG)

---

### Step 5 — Case 4: Filter Data by Threshold

Selecting **`4`** prompts for a ***threshold value*** and filters the array — returning only values ***greater than or equal to*** the threshold using a `for` loop with an `if` condition.

> Example: Threshold **3** on array **[1, 2, 3]** → Filtered: **[3]**

![Filter Data](outputs/case4.PNG)

---

### Step 6 — Case 5: Sort Data

Selecting **`5`** opens a ***nested sub-menu*** with two sorting options. Choosing **Ascending** calls `Ascending()` using `sorted(array)`, while **Descending** calls `Descending()` using `sorted(array, reverse=True)`.

> Example: Array **[1, 2, 3]** sorted in **Descending Order** → **[3, 2, 1]**

![Sort Data](outputs/case5.PNG)

---

### Step 7 — Case 6: Display Dataset Statistics

Selecting **`6`** displays a ***complete statistical breakdown*** of the current array — *total elements*, *minimum*, *maximum*, *sum*, and *average* — identical in depth to the Data Summary but presented as **Dataset Statistics**.

> Example: Array **[1, 2, 3]** → Total: **3**, Min: **1**, Max: **3**, Sum: **6**, Average: **2.0**

![Dataset Statistics](outputs/case6.PNG)

---

### Step 8 — Case 7: Exit

Selecting **`7`** ***gracefully exits*** the program with a farewell message — *"Thank you for using the Data Analyzer and Transformer Program. Goodbye!"*

![Exit](outputs/case7.PNG)

---

### Step 9 — Invalid Input Handling

If the user enters a number outside the valid range (e.g., **`10`**), the `case _` default branch catches it and displays ***"Invalid Choise..."*** — then *loops back* to the main menu without crashing.

![Invalid Input](outputs/invalid_choise.PNG)

---

## 🧠 Concepts Used

- 🧩 **User-Defined Functions (UDFs)** — ***8 dedicated functions*** handle every operation: `factorial()`, `Ascending()`, `Descending()`, `total()`, `smallest()`, `biggest()`, `add()`, `division()`
- 🔁 **Recursion** — ***`factorial(n)`*** uses *recursive self-calls* with a base case of `n == 0` or `n == 1`
- 🔀 **Python `match-case` Control Flow** — Used for *both* the ***main menu*** and the ***nested sort sub-menu***
- 📦 **Lists** — The `array` list *dynamically grows* as the user appends elements
- 🔢 **Built-in Functions** — `len()`, `min()`, `max()`, `sum()`, `sorted()` power the *analysis and sorting* features
- 🔍 **Threshold Filtering** — `for` loop with `if` condition *filters values* based on user input
- 🔁 **`while True` Loop** — Keeps the program *running continuously* until the user exits
- 💻 **CLI Programming** — Interactive terminal interface using `input()` and `print()` with *f-string formatting*

---

## ▶️ How to Run (Windows Friendly)

**Requirements:**
- ***Python 3.10 or higher*** (required for `match-case` support)
- No external libraries needed — uses ***built-in Python only***

**Run the program:**
```bash
python Functional_Treat.py
```

> 💡 Make sure to **Input Data first** (option `1`) before using options `2`, `5`, or `6` — otherwise an *empty array warning* will be shown.

---

## 📂 Project Structure

```
data-analyzer-transformer/
│
├── Functional_Treat.py       # Main Python source file
├── README.md                 # Project documentation
└── outputs/                  # Screenshots of program output
    ├── main_menu.PNG
    ├── case1.PNG
    ├── case2.PNG
    ├── case3.PNG
    ├── case4.PNG
    ├── case5.PNG
    ├── case6.PNG
    ├── case7.PNG
    └── invalid_choise.PNG
```

---

## 🔮 Future Improvements

- 📐 ***More Statistical Functions*** — Add ***median***, *mode*, and *standard deviation* to the statistics section
- 🔁 ***Multiple Array Support*** — Allow users to *create and switch between* multiple named arrays
- 🔢 ***Extended Recursion*** — Add ***Fibonacci sequence*** and *power calculation* as additional recursive features
- 💾 ***Save Results*** — Export analysis results and sorted data to a `.txt` or `.csv` file
- 🛡️ ***Input Validation*** — Add `try-except` blocks to handle *non-integer inputs* and *empty array operations* gracefully
- 🎨 ***Colored Output*** — Use `colorama` library for *color-coded* menus and results

---

## 📜 License

This project is licensed under the **MIT License** — *free to use, modify, and distribute.*

---

> Built with 🐍 **Python** & 🧩 **User-Defined Functions**