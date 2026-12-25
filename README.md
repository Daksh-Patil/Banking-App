<img src=".github/banner.svg" width="100%" alt="Banking App: deposits, withdrawals and transfers in Java">

# Banking App

A desktop banking app built with Java Swing. Sign in, move money between savings and current accounts, and export the history to CSV.

## Features

- Deposit, withdraw and transfer between accounts
- Balance check before every withdrawal and transfer
- Transaction history with ID, type, amount and timestamp
- CSV export for the selected account
- Accounts and transactions stored as XML files
- FlatLaf look and feel

## Run it

You need Java 8 or newer.

```bash
git clone https://github.com/Daksh-Patil/Banking-App.git
cd Banking-App
```

**Windows**

```cmd
javac -d bin -cp lib\flatlaf-3.4.jar src\*.java
java -cp bin;lib\flatlaf-3.4.jar Main
```

**Linux or macOS**

```bash
javac -d bin -cp lib/flatlaf-3.4.jar src/*.java
java -cp bin:lib/flatlaf-3.4.jar Main
```

Sign in with the demo user `user1` and password `password`.

## Code map

| File | What it does |
|---|---|
| `Main.java` | Starts the app |
| `AuthDialog.java` | Sign-in window |
| `BankUI.java` | Main screen and actions |
| `Account.java` | Balance, deposit and withdraw |
| `Transaction.java` | One transaction record |
| `BankData.java` | Reads and writes the XML files |

This is a learning project with demo logins, not a real banking system.
