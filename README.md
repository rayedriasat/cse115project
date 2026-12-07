# Bank Management System in C

A console banking program written for **CSE115 (Programming Language I)** at North South University, Spring 2023. It keeps customer accounts in plain text files and has two modes: an admin mode for bank staff and a user mode for account holders.

The goal of the project was to practise the core of the course in one working program: structs, arrays, functions, pointers, file I/O, sorting and searching, and menu-driven control flow.

## Features

**Admin mode** (password protected)

- Add, search, edit and delete customers by account number
- Transfer money between accounts, with every transfer appended to `transactions.txt`
- Sort customers by name, deposit or account number and export each list to a text file
- List customers by service region (for example `Dha`, `Raj`) into `listByServiceRegion.txt`
- Show all accounts in a table
- Add interest to every account at once
- Change the admin password

**User mode** (account number + 4-digit PIN)

- Check balance
- Transfer money to another account
- Deposit and withdraw (withdrawal asks for the PIN again and checks the balance)
- Change PIN

```
	=============================================================
	         Welcome to Bank of North South University
	=============================================================

	****************Bank Management System Menu:****************
		1. Add Customer
		2. Search Customer by Account Number
		3. Delete Customer by Account Number
		4. Edit Customer Information
		5. Change Password
		6. Transfer Money
		7. Sort and Generate Text File
		8. Show all accounts
		9. Add interests to all customers
		0. Exit
```

## How the data is stored

| File | What it holds |
|---|---|
| `bankdata.txt` | One customer per two lines: name, then account number, balance, phone, region and PIN |
| `pass.txt` | The admin password |
| `transactions.txt` | A log of every transfer (sender, receiver, amount) |
| `sortedBy*.txt`, `listByServiceRegion.txt` | Reports generated from the admin menu |

Names, PINs and the admin password are stored with a simple Caesar shift (`encrypt()` / `decrypt()` in `funcs.h`) so they cannot be read at a glance in the text file. This is a course exercise, not real security.

## Build and run

The program uses `conio.h` (`getch()`), so it builds on **Windows** with MinGW/GCC or Code::Blocks.

```bash
git clone https://github.com/rayedriasat/cse115project.git
cd cse115project
gcc bankM.c -o bank
./bank
```

Run it from the project folder so it can find the data files. The repository includes sample customers to try both modes.

## Code layout

| File | Contents |
|---|---|
| `bankM.c` | `main()`: the admin and user menus |
| `funcs.h` | The `Customer` struct and every operation: file read/write, encryption, sorting, search, edit, delete, transfer, reports, interest |

## What I would change today

- Replace the fixed array of 100 customers with a dynamically sized list
- Use a portable alternative to `conio.h` so it runs on Linux and macOS
- Store balances as integer paisa instead of `float`
- Hash passwords and PINs instead of shifting characters
