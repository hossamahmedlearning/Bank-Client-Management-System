# Bank Management System (C++ Console Application)

A menu-driven C++ console application built with Visual Studio that manages bank client records and financial transactions, backed by flat-file persistence (`Clients.txt`).

## Features

### Main Menu
1. **Show Client List** – Displays all registered clients in a formatted console table.
2. **Add New Client** – Creates new client records with duplicate Account Number checking and supports batch additions.
3. **Delete Client** – Searches for a client by Account Number, previews their details, and removes the record after confirmation.
4. **Update Client** – Updates a client's PIN code, name, phone number, and balance after confirmation.
5. **Find Client** – Looks up a client by Account Number and displays their full details card.
6. **Transactions** – Opens the Transactions submenu.
7. **Exit** – Closes the application cleanly.

### Transactions Submenu
1. **Deposit** – Adds a specified amount to a client's balance and saves the updated state.
2. **Withdraw** – Deducts a specified amount while preventing withdrawals that exceed the available balance.
3. **Total Balances** – Lists all client balances and calculates the combined bank total.
4. **Main Menu** – Returns to the main menu.

## Project Structure

```text
04 Project 2 - Bank Extension/
├── 04 Project 2 - Bank Extension.sln
└── 04 Project 2 - Bank Extension/
    ├── 04 Project 2 - Bank Extension.cpp   # Core application logic & menus
    ├── 04 Project 2 - Bank Extension.vcxproj
    └── Clients.txt                         # Persistent client records
```

## Data Storage Format

Client records are stored in `Clients.txt` as one record per line, separated by `#//#`:

```text
AccountNumber#//#PinCode#//#Name#//#Phone#//#AccountBalance
```

Example:
```text
A150#//#0122#//#Hossam Ahmed#//#01022342231#//#3000.000000
```

## Getting Started (Visual Studio on Windows)

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   ```
2. Open `04 Project 2 - Bank Extension.sln` in **Visual Studio** (configured with the `v145` platform toolset).
3. Select **Debug** or **Release** (`x64` or `Win32`).
4. Ensure `Clients.txt` is in the working directory when running from Visual Studio (`04 Project 2 - Bank Extension/`).
5. Build and run with **Ctrl + F5**.

> **Note:** Screen clearing and pausing use Windows console commands (`system("cls")` and `system("pause > 0")`).
