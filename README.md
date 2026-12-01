# 🏦 Banking System — Python, OOP & SQLite

**Project chosen:** Option C — Banking System

A command-line banking system built with Python fundamentals, Object-Oriented Programming (OOP), and SQLite persistence. It uses only Python's built-in `sqlite3` library (no external packages).

## Features
- Create an account (Savings / Checking) with an initial deposit
- View account details by account number
- Deposit and withdraw with validation (positive amounts, no overdraft)
- Transfer money between two accounts in a single operation
- Every deposit, withdrawal, and transfer is logged in a separate `transactions` table
- Print a statement for any account
- Update the holder name and close accounts (full CRUD using parameterized queries)

## How to run
1. Open `banking_system_Habiba_Ahmed.ipynb` in Google Colab or Jupyter Notebook.
2. Run all cells from top to bottom.
3. The last cell starts the interactive menu: type a number (0–9) and press Enter. Choose `0` to exit.
4. Data is saved in a SQLite file named `bank.db`, which is created automatically on the first run.

## Files
| File | Description |
|---|---|
| `banking_system_Habiba_Ahmed.ipynb` | The full project (code, tests, and markdown documentation) |
| `README.md` | Project description and run instructions |
| `bank.db` | SQLite database (generated when the notebook runs) |
