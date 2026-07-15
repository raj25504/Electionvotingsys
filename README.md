# 🗳️ Online Voting System

An **Online Voting System developed in C** that provides a simple and organized way for voters to register, log in using a unique Voter ID, and cast their votes for different candidates.

The project demonstrates fundamental C programming concepts including **structures, functions, file handling, arrays, loops, conditional statements, and string manipulation**.

---

## 📌 Project Overview

The Online Voting System is a console-based application designed to simulate a digital voting process.

Users can register themselves by providing personal information. The system generates a unique Voter ID that can be used to log in and participate in the voting process.

After successful login, voters can select candidates for different positions and cast their votes. The votes are stored using file handling.

---

## ✨ Features

- 📝 Voter Registration
- 🆔 Unique Voter ID Generation
- 🔐 Voter Login using Voter ID
- 🗳️ Vote Casting System
- 👤 Candidate Selection
- 🏛️ Multiple Voting Positions
- 📋 Vote Summary
- 💾 File-Based Data Storage
- ❌ Invalid Voter ID Detection
- 🚪 Exit Option

---

## 🗳️ Voting Positions

The system allows voters to vote for candidates in different positions:

- President
- Senator
- Mayor

Each position contains multiple candidates from which the voter can select their preferred candidate.

---

## ⚙️ How the System Works

1. The voter starts the application.
2. The voter selects the **Register** option.
3. Personal information is entered.
4. The system generates a unique **Voter ID**.
5. Voter information is stored in `voters.txt`.
6. The voter logs in using the generated Voter ID.
7. Available voting positions and candidates are displayed.
8. The voter selects a candidate for each position.
9. The system displays a summary of selected candidates.
10. Votes are stored in `votes.txt`.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| C Programming | Core application development |
| File Handling | Store voter and voting data |
| Structures | Manage voter and position data |
| Standard C Library | Input, output and string operations |

---

## 📚 C Programming Concepts Used

- Structures
- Functions
- Arrays
- Strings
- File Handling
- Loops
- Switch Statements
- Conditional Statements
- Random Number Generation
- User Input Handling

---

## 📂 Project Structure

```text
Electionvotingsys/
│
├── voting.c
├── voters.txt
├── votes.txt
├── Online Voting System - raj.pdf
└── README.md
