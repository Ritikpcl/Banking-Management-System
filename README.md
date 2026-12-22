# Banking Management System (C++)

A menu-driven console application in C++ that simulates core banking operations, built around a **singly linked list** of customer accounts and **stack-based** transaction history.

## Features

- **Create account**: name, customer ID, address, contact number and opening balance
- **View all accounts** currently stored
- **Update** an existing account's details
- **Search** for an account by customer ID
- **Transactions**: deposit and withdraw cash, with the balance updated after each one
- **Mini statement**: the most recent transactions for an account (type, amount and resulting balance)
- **Close accounts**: remove one specific account or clear all records

## Data structures used

| Concept | Where it is used |
| --- | --- |
| Singly linked list (`head` / `tail` pointers) | Stores every customer account as a node, so accounts can be added and removed in O(1) at the ends without a fixed size |
| Stack (array + `top` index) | Keeps each account's transaction history, so the mini statement shows the latest transactions first |
| Classes and member functions (OOP) | The `User` class wraps account data and every banking operation |

## Tech stack

- C++ (STL `iostream`, `string`)
- Compiled with GCC (MinGW) in VS Code

## Getting started

```bash
git clone https://github.com/Ritikpcl/Banking-Management-System.git
cd Banking-Management-System
g++ Bank_Management_System.cpp -o bank
./bank
```

> The program uses `<conio.h>` (`getch()`) and `system("CLS")`, so it runs as-is on **Windows**. On Linux or macOS, replace `getch()` with `cin.get()` and `system("CLS")` with `system("clear")`.

## Usage

On start you get a menu:

```
1. Create new account
2. View User list
3. Update information of an existing account
4. Check the details of an existing account
5. Perform transaction
6. Remove an existing account
7. View Mini Statement
8. Exit
```

Press the number of an option to run it. Data is kept in memory for the session.

## Possible improvements

- Save accounts to a file so data survives a restart
- Validate input (negative amounts, overdrafts, duplicate IDs)
- Make it cross-platform by removing the Windows-only `conio.h`

## Author

**Ritik Panchal** · [GitHub](https://github.com/Ritikpcl) · [LinkedIn](https://www.linkedin.com/in/ritik-panchal-9444b0240/)
