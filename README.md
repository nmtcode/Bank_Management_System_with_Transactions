# 🏦 Bank Management System with Transactions (C++)

A streamlined Banking Management application that focuses on core financial operations and client data management. This project serves as a practical implementation of CRUD operations combined with a dedicated transactions module.

---

## 🔒 Authentication (Default Credentials)
To access the system, use:
- **Username:** nmtcode
- **Password:** 1234

---

## 🌟 Key Features

### 👥 Client Management (CRUD)
- **View Client List:** Display all registered clients in a structured table.
- **Add New Client:** Register new accounts with unique Account Numbers.
- **Update & Delete:** Modify existing client information or remove accounts with confirmation.
- **Search:** Quickly find client details using their Account Number.

### 💸 Transactions Module
- **Deposit:** Increase account balance with instant data synchronization.
- **Withdraw:** Securely withdraw funds with automated balance checks to prevent overdrafts.
- **Total Balances:** A specialized view to monitor the total liquidity across all bank accounts.

---

## 🖥️ System Interface

### Main Menu Screen
===========================================
                Main Menu Screen
===========================================
        [1] Show Client List.
        [2] Add New Client.
        [3] Delete Client.
        [4] Update Client Info.
        [5] Find Client.
        [6] Transactions.
        [7] Exit.
===========================================
Choose what do you want to do? [1 to 7]?

---

## 📂 Data Storage (Flat-File Database)
The system ensures data persistence by using a `Clients.txt` file. 
- **Format:** Data is stored using a specific delimiter (#//#).
- **Process:** The system loads data into memory (Vectors) at startup and saves every transaction back to the file to prevent data loss.

---

## 🛠️ Tech Stack
- **Language:** C++
- **Libraries:** fstream (File I/O), iomanip (UI Formatting), vector & string.
- **Logic:** Functional programming approach with robust error handling for user inputs.

---

## 📦 Setup & Execution
1. Clone the repository:
   git clone https://github.com/nmtcode/Bank_Management_System_with_Transactions.git

2. Compile:
   g++ main.cpp -o BankTransactions

3. Run:
   ./BankTransactions

---

## ☕ Support
If you like this project, feel free to give it a ⭐!

- Developer: Nawaf Al-Mawri (https://nmtcode.github.io/Nawaf_AlMawri/)
- LinkedIn: NMTCODE
- Email: NAWAFALMAWRI1@GMAIL.COM

---
Developed with precision by NMTCODE 🚀