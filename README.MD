<div align="center">

# 📚 Learning Vault — SQL • Python • C++

**One repo for everything I learn: structured notes, diagrams, practice questions, answer keys, and projects.**

[![SQL](https://img.shields.io/badge/SQL-7%2F8%20chapters-blue?style=flat-square&logo=postgresql&logoColor=white)](#-sql-learning-path)
[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=flat-square&logo=python&logoColor=white)](#-python-basics)
[![C++](https://img.shields.io/badge/C%2B%2B-basics%20covered-00599C?style=flat-square&logo=cplusplus&logoColor=white)](#-c-basics)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![Last Updated](https://img.shields.io/badge/Updated-December%202026-lightgrey?style=flat-square)](#-changelog)
![GitHub stars](https://img.shields.io/github/stars/vishal-kushwaha-9912/REPO-NAME?style=flat-square)
![Last commit](https://img.shields.io/github/last-commit/vishal-kushwaha-9912/REPO-NAME?style=flat-square)

[Tracks](#-learning-tracks) • [Quick Start](#-quick-start) • [Repo Layout](#-repository-layout) • [SQL](#-sql-learning-path) • [Python](#-python-basics) • [C++](#-c-basics) • [Roadmap](#-suggested-roadmap) • [Contributing](#-contributing)

</div>

---

## 📋 Table of Contents

- [About](#-about)
- [Learning Tracks](#-learning-tracks)
- [Quick Start](#-quick-start)
- [Repository Layout](#-repository-layout)
- [SQL Learning Path](#-sql-learning-path)
- [Python Basics](#-python-basics)
- [C++ Basics](#-c-basics)
- [How to Use This Repo](#-how-to-use-this-repo)
- [Suggested Roadmap](#-suggested-roadmap)
- [Read Online](#-read-online)
- [Troubleshooting](#-troubleshooting)
- [Contributing](#-contributing)
- [FAQ](#-faq)
- [Changelog](#-changelog)
- [License](#-license)
- [Author](#-author)

---

## 🎯 About

This repository is my **public learning workspace**. Everything I study is stored here in one place — theory notes, diagrams, practice questions, answer keys, mini projects, and test series — organised by subject so anyone can follow along.

It is built for:

- 🎓 **Students and beginners** who want a structured path, not scattered tutorials
- 🔁 **Intermediate learners** closing gaps (SQL `JOIN`s, window functions, loops, functions)
- 🧑‍💼 **Anyone preparing for data / software roles** that need SQL, Python and C++ fundamentals

No prior experience is required. A code editor and a browser-based SQL client (e.g. [SQLite Online](https://www.sqliteonline.com/)) are enough to start.

---

## 🧭 Learning Tracks

| Track | Status | What's inside | Jump to |
|---|---|---|---|
| 🗄️ **SQL** | 7 of 8 chapters done | 105+ exercises, 80+ challenge problems, 30+ diagrams, 3 database projects | [SQL section](#-sql-learning-path) |
| 🐍 **Python** | Basics complete | 5-day challenge, 30+ practice problems, 2 mini projects, Jupyter notebooks | [Python section](#-python-basics) |
| ⚙️ **C++** | Basics covered | Core fundamentals with examples and practice | [C++ section](#-c-basics) |

### 📊 At a Glance

| Component | Amount |
|---|---|
| SQL chapters | 7 / 8 |
| SQL practice exercises | 105+ |
| SQL challenge problems | 80+ |
| Diagrams | 30+ |
| Real-world business templates | 40+ |
| Python practice problems | 30+ |
| Python mini projects | 2 |
| Database projects | 1 active, 2 planned |

---

## 🚀 Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/vishal-kushwaha-9912/REPO-NAME.git
cd REPO-NAME
```

Then pick a track:

**SQL** — open [`SQL/CHAPTER-1/SELECT-FROM.md`](SQL/CHAPTER-1/SELECT-FROM.md) and run queries in any SQL client.

**Python**

```bash
cd Python
python -m venv venv

# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install jupyter      # optional, for notebooks
python datatypes.py
```

**C++**

```bash
cd CPP
g++ -std=c++17 hello.cpp -o hello
./hello                  # Windows: hello.exe
```

---

## 📁 Repository Layout

```
REPO-NAME/
├── README.md                  # You are here
├── LICENSE
├── CONTRIBUTING.md
├── CHANGELOG.md
│
├── SQL/                       # 🗄️ SQL Learning Path
│   ├── CHAPTER-1..7/          #   Chapter theory
│   ├── IMAGES/                #   30+ diagrams
│   ├── PRACTICESHEET/         #   Exercises per chapter
│   ├── ANSWERSHEETS/          #   Solutions per chapter
│   ├── TEST SERIES/           #   Assessments
│   ├── PROJECTS/              #   Multi-table database projects
│   ├── PATH/                  #   Learning roadmap
│   └── docs/                  #   Stats, changelog, project detail
│
├── Python/                    # 🐍 Python Basics
│   ├── challenge/             #   5-day challenge (DAY 1 → DAY 5)
│   ├── forloop/  FUNCTIONS/  STRINGS/  LIST/  TUPLES/  Sets/
│   ├── NESTLEDLOOP/           #   Pattern printing
│   ├── pass_breakstatement/   #   Loop control
│   ├── practice_sheets/       #   Beginner → Advanced problems
│   ├── guessing_game/         #   Mini project #1
│   └── MINI_PROJECT/          #   Mini project #2
│
└── CPP/                       # ⚙️ C++ Basics
    └── ...                    #   Fundamentals, examples, practice
```

> 📝 Folder names above are the layout this README links to. If yours differ, update the links accordingly.

---

## 🗄️ SQL Learning Path

A hands-on SQL course that takes you from `SELECT` to `JOIN`s, with theory, diagrams, exercises, answer keys, and real database projects.

### Course Structure

| # | Chapter | Status | Guide |
|---|---|---|---|
| 1 | SELECT & FROM | ✅ | [`SELECT-FROM.md`](SQL/CHAPTER-1/SELECT-FROM.md) |
| 2 | WHERE Clause | ✅ | [`WHERE-CLAUSE-COMPLETE.md`](SQL/CHAPTER-2/WHERE-CLAUSE-COMPLETE.md) |
| 3 | ORDER BY | ✅ | [`ORDER-BY-COMPLETE.md`](SQL/CHAPTER-3/ORDER-BY-COMPLETE.md) |
| 4 | Aggregate Functions | ✅ | [`AGGREGATE-FUNCTIONS-COMPLETE.md`](SQL/CHAPTER-4/AGGREGATE-FUNCTIONS-COMPLETE.md) |
| 5 | GROUP BY | ✅ | [`GROUP-BY-COMPLETE.md`](SQL/CHAPTER-5/GROUP-BY-COMPLETE.md) |
| 6 | HAVING Clause | ✅ | [`HAVING.md`](SQL/CHAPTER-6/HAVING.md) |
| 7 | JOINs (Beginner → Advanced) | ✅ | [`SIMPLE_JOINS.md`](SQL/CHAPTER-7/SIMPLE_JOINS.md) → [`BASIC_JOINS.md`](SQL/CHAPTER-7/BASIC_JOINS.md) → [`ADVANCED_JOINS.md`](SQL/CHAPTER-7/ADVANCED_JOINS.md) |
| 8 | Subqueries & Advanced Topics | ⏳ Planned | — |

More detail: [`SQL/docs/COURSE-STRUCTURE.md`](SQL/docs/COURSE-STRUCTURE.md) • Full stats: [`SQL/docs/STATS.md`](SQL/docs/STATS.md)

### Learning Flow

`Theory → Diagrams → Exercises → Answer keys → Test series → Projects → Next chapter`

Check your answers against the matching `ANSWERSHEETS/SHEET-X/` folder. The full 8-week pace is in [`SQL/PATH/Learning-Roadmap.md`](SQL/PATH/Learning-Roadmap.md).

### Sample Diagrams

| | |
|---|---|
| ![JOIN types](SQL/IMAGES/join_types_venn_diagram.png) | ![SQL execution order](SQL/IMAGES/sql_execution_order.png) |
| JOIN types (Venn diagram) | Query execution order |

More in [`SQL/IMAGES/`](SQL/IMAGES/).

### Database Projects

| Project | Status | Focus |
|---|---|---|
| [Employee Management System](SQL/PROJECTS/Employee-Database/) | Active | HR, payroll, project tracking — 8 tables |
| [Library Management](SQL/PROJECTS/Library-Management/) | Schema ready | Catalog, patrons, overdue tracking |
| [Enterprise Employee Management](SQL/PROJECTS/Enterprise-Employee/) | Schema ready | Multi-location HR, hierarchies |

Sample queries and outcomes: [`SQL/docs/PROJECTS.md`](SQL/docs/PROJECTS.md)

---

## 🐍 Python Basics

A structured, beginner-friendly path from first `print()` to functions and core data structures.

### Learning Options

| Option | Best for | Flow |
|---|---|---|
| ⭐ **5-Day Challenge** (recommended) | Structured daily progress | Day 1 → Day 5 |
| **Concept deep-dive** | Mastering one topic at a time | Fundamentals → Operators → Conditionals → Loops → Functions → Data structures |
| **Project-based** | Learning by building | `guessing_game` → learn concepts → `MINI_PROJECT` → your own |

### 5-Day Challenge

| Day | Topic | You'll learn | Time |
|---|---|---|---|
| 1️⃣ | Variables & Types | Data types, I/O, `print` | 2–3 hrs |
| 2️⃣ | Conditionals | `if/elif/else`, operators, logic | 2–3 hrs |
| 3️⃣ | Loops intro | `for`, `while`, `range()` | 2–3 hrs |
| 4️⃣ | Nested loops | Pattern printing, 2D loops | 2–3 hrs |
| 5️⃣ | Functions | Parameters, return values, scope | 2–3 hrs |

**Total:** about 10–15 hours.

### Topics Covered

- **Fundamentals** — print/output, comments, variables, data types, type conversion, indentation
- **Operators** — arithmetic, comparison, logical, assignment
- **Control flow** — `if/elif/else`, nested conditionals, ternary, `for`, `while`, nested loops, `break`/`continue`/`pass`
- **Functions** — definition, parameters, return values, default arguments, scope, built-ins
- **Data structures** — strings & formatting (f-strings, `.format()`), lists, tuples, sets, containers
- **Concepts** — keywords, literals, best practices, code conventions

### Projects & Practice

- 🎮 `guessing_game/` — mini project #1
- 🧩 `MINI_PROJECT/` — mini project #2
- 📝 `practice_sheets/` — 30+ problems from beginner to advanced

### Study Routine (30 min/day)

```
5 min  → Review previous concept
15 min → Learn new concept + run examples
8 min  → Solve a practice problem
2 min  → Reflect and take notes
```

---

## ⚙️ C++ Basics

The `CPP/` folder covers the fundamentals of C++ — the foundation for data structures, algorithms and systems programming.

### Topics Covered

| Area | Topics |
|---|---|
| **Getting started** | Program structure, `main()`, `cout` / `cin`, comments, compiling & running |
| **Core building blocks** | Variables, data types, constants, type casting, operators |
| **Control flow** | `if / else`, `switch`, `for`, `while`, `do-while`, `break` / `continue` |
| **Functions** | Declaration, parameters, return values, scope, recursion basics |
| **Arrays & strings** | 1D / 2D arrays, C-style strings and `std::string` |
| **Pointers & references** | Pointer basics, references, passing by value / reference |

> ✏️ Edit this table to match exactly what is in your `CPP/` folder, and link each topic's file (e.g. `[Loops](CPP/loops.cpp)`).

### Compile & Run

```bash
g++ -std=c++17 filename.cpp -o filename
./filename
```

---

## 💻 How to Use This Repo

1. **Pick a track** — SQL, Python or C++.
2. **Read the theory** — notes and diagrams first.
3. **Do the exercises** — type the code yourself, don't just read.
4. **Check the answer keys** — compare your solution only after trying.
5. **Build a project** — apply what you learned.
6. **Review** — return to topics that felt hard.

**Tips:** consistency beats intensity (30 min daily > 5 hrs weekly) • modify examples to see what breaks • read error messages carefully • write notes in your own words.

**For teachers:** use the chapters as teaching material, practice sheets as homework, and projects as assessments.

---

## 🗓️ Suggested Roadmap

| Phase | Focus | Where |
|---|---|---|
| 1 | Programming fundamentals | [Python 5-day challenge](#5-day-challenge) |
| 2 | Same ideas in a compiled language | [C++ basics](#-c-basics) |
| 3 | Working with data | [SQL chapters 1–6](#course-structure) |
| 4 | Combining tables | [SQL chapter 7 + projects](#database-projects) |
| 5 | Next up | Subqueries, window functions, CTEs, OOP, DSA |

### 🔮 What's Next

- SQL Chapter 8 — Subqueries, window functions, recursive CTEs
- Python — OOP, file handling, exceptions, then NumPy / Pandas
- C++ — OOP, STL, and data structures & algorithms

---

## 🌐 Read Online

SQL chapters 1–7 are also published on Hashnode: [detailsnotes.hashnode.dev](https://detailsnotes.hashnode.dev/sql-chapter-1)

---

## 🛠️ Troubleshooting

| Problem | Fix |
|---|---|
| `python: command not found` | Install [Python 3.8+](https://www.python.org/downloads/) and add it to PATH |
| `ModuleNotFoundError` | `pip install <module_name>` |
| `IndentationError` | Use consistent 4-space indentation |
| `NameError` | Check typos and variable scope (Python is case-sensitive) |
| Jupyter won't start | `pip install jupyter --upgrade`, then `jupyter notebook` |
| Kernel crashes | `pip install ipykernel && python -m ipykernel install --user` |
| `g++: command not found` | Install MinGW (Windows), Xcode CLT (macOS) or `build-essential` (Linux) |

---

## 🤝 Contributing

Found an error or have a suggestion? Contributions are welcome.

1. Fork the repo
2. Create a branch: `git checkout -b feature/improvement`
3. Commit: `git commit -m "Add: improved explanation of GROUP BY"`
4. Push and open a Pull Request

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for details.

---

## ❓ FAQ

**Do I need prior experience?** No — everything starts from zero.

**Which track should I start with?** Python if you're new to programming; SQL if you want data skills fast.

**Are solutions provided?** Yes, SQL has full answer sheets and most Python problems have solutions or hints.

**Can I use this with other courses?** Yes, it works well as supplementary material.

**Can I share it?** Yes — share, fork and contribute.

---

## 📝 Changelog

See [`CHANGELOG.md`](CHANGELOG.md) for version history.

---

## 📄 License

Released under the **MIT License** — see [`LICENSE`](LICENSE). You may use, modify and distribute it with the license and copyright notice included.

---

## 👤 Author

**Vishal Kushwaha**

- 💼 LinkedIn: [Vishal Kushwaha](https://www.linkedin.com/in/vishal-kushwaha-0982a2332)
- 🐙 GitHub: [@vishal-kushwaha-9912](https://github.com/vishal-kushwaha-9912)

---

<div align="center">

**If this repo helped you, consider ⭐ starring it, sharing it, or contributing.**

Made with ❤️ for learners

</div>
