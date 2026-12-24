<div align="center">

# Learning Hub

**SQL, Python, C++ and Power BI in one repo: notes, diagrams, practice questions, answer keys and projects.**

[![SQL](https://img.shields.io/badge/SQL-7%2F8%20chapters-blue?style=flat-square&logo=postgresql&logoColor=white)](#sql)
[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=flat-square&logo=python&logoColor=white)](#python)
[![C++](https://img.shields.io/badge/C%2B%2B-basics-00599C?style=flat-square&logo=cplusplus&logoColor=white)](#c)
[![Power BI](https://img.shields.io/badge/Power%20BI-2%20dashboards-F2C811?style=flat-square&logo=powerbi&logoColor=black)](#power-bi)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
![GitHub stars](https://img.shields.io/github/stars/vishal-kushwaha-9912/Learning-Hub?style=flat-square)
![Last commit](https://img.shields.io/github/last-commit/vishal-kushwaha-9912/Learning-Hub?style=flat-square)

[About](#about) • [Tracks](#learning-tracks) • [Quick start](#quick-start) • [Layout](#repository-layout) • [SQL](#sql) • [Python](#python) • [C++](#c) • [Power BI](#power-bi) • [Roadmap](#suggested-roadmap) • [Contributing](#contributing)

</div>

---

## Table of contents

- [About](#about)
- [Learning tracks](#learning-tracks)
- [Quick start](#quick-start)
- [Repository layout](#repository-layout)
- [SQL](#sql)
- [Python](#python)
- [C++](#c)
- [Power BI](#power-bi)
- [How to use this repo](#how-to-use-this-repo)
- [Suggested roadmap](#suggested-roadmap)
- [Read online](#read-online)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [FAQ](#faq)
- [Changelog](#changelog)
- [License](#license)
- [Author](#author)

---

## About

This is my public learning workspace. Whatever I'm studying ends up here: theory notes, diagrams, practice questions, answer keys, mini projects and dashboards, sorted by subject so you can follow along or pick just the part you need.

It's meant for:

- **Beginners** who want one structured path instead of a pile of scattered tutorials
- **Intermediate learners** filling gaps (SQL `JOIN`s, loops, functions, DAX measures)
- **Anyone preparing for data or software roles** where SQL, Python, C++ and BI basics come up

You don't need any prior experience. A code editor and a browser-based SQL client such as [SQLite Online](https://www.sqliteonline.com/) are enough to get going. For the Power BI track you'll also want [Power BI Desktop](https://powerbi.microsoft.com/desktop/), which runs on Windows.

---

## Learning tracks

| Track        | Status               | What's inside                                                                       | Jump to               |
| ------------ | -------------------- | ----------------------------------------------------------------------------------- | --------------------- |
| **SQL**      | 7 of 8 chapters done | 105+ exercises, 80+ challenge problems, 30+ diagrams, 3 database projects           | [SQL](#sql)           |
| **Python**   | Basics complete      | 5-day challenge, 30+ practice problems, 2 mini projects, Jupyter notebooks          | [Python](#python)     |
| **C++**      | Basics covered       | Core fundamentals with examples and practice                                        | [C++](#c)             |
| **Power BI** | 2 dashboards built   | Student performance and sales and marketing dashboards, with cleaning notes and DAX | [Power BI](#power-bi) |

### At a glance

| Component                     | Amount              |
| ----------------------------- | ------------------- |
| SQL chapters                  | 7 / 8               |
| SQL practice exercises        | 105+                |
| SQL challenge problems        | 80+                 |
| Diagrams                      | 30+                 |
| Real-world business templates | 40+                 |
| Python practice problems      | 30+                 |
| Python mini projects          | 2                   |
| Power BI dashboards           | 2                   |
| Database projects             | 1 active, 2 planned |

---

## Quick start

```bash
git clone https://github.com/vishal-kushwaha-9912/Learning-Hub.git
cd Learning-Hub
```

Then pick a track.

**SQL:** open [`SQL/CHAPTER-1/SELECT-FROM.md`](SQL/CHAPTER-1/SELECT-FROM.md) and run the queries in any SQL client.

**Python**

```bash
cd Python
python -m venv venv

# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install jupyter      # optional, only needed for notebooks
python datatypes.py
```

**C++**

```bash
cd CPP
g++ -std=c++17 hello.cpp -o hello
./hello                  # on Windows: hello.exe
```

**Power BI:** go to `PowerBI/`, open a project's `Dashboard/` folder and double-click the `.pbix` file with Power BI Desktop installed. Screenshots are in each project's `Screenshots/` folder if you just want a quick look.

---

## Repository layout

```
Learning-Hub/
├── README.md                  # You are here
├── LICENSE
├── CONTRIBUTING.md
├── CHANGELOG.md
│
├── SQL/
│   ├── CHAPTER-1..7/          # Chapter theory
│   ├── IMAGES/                # 30+ diagrams
│   ├── PRACTICESHEET/         # Exercises per chapter
│   ├── ANSWERSHEETS/          # Solutions per chapter
│   ├── TEST SERIES/           # Assessments
│   ├── PROJECTS/              # Multi-table database projects
│   ├── PATH/                  # Learning roadmap
│   └── docs/                  # Stats, changelog, project detail
│
├── Python/
│   ├── challenge/             # 5-day challenge (DAY 1 to DAY 5)
│   ├── forloop/  FUNCTIONS/  STRINGS/  LIST/  TUPLES/  Sets/
│   ├── NESTLEDLOOP/           # Pattern printing
│   ├── pass_breakstatement/   # Loop control
│   ├── practice_sheets/       # Beginner to advanced problems
│   ├── guessing_game/         # Mini project #1
│   └── MINI_PROJECT/          # Mini project #2
│
├── CPP/                       # Fundamentals, examples, practice
│
└── PowerBI/
    ├── 01-Student-Performance-Analysis/
    │   ├── Dashboard/         # .pbix report
    │   ├── Dataset/           # student_performance_messy.csv
    │   ├── Documentation/     # overview, cleaning, DAX, insights
    │   └── Screenshots/
    └── 02-Sales-and-Marketing/
        ├── Dashboard/         # .pbix report
        ├── Documentation/     # business problem, cleaning, DAX
        └── Screenshots/
```

> Folder names here match the links in this README. If you rename something, update the links too.

---

## SQL

A hands-on course that takes you from `SELECT` to `JOIN`s, with theory, diagrams, exercises, answer keys and real database projects.

### Course structure

| #   | Chapter                      | Status  | Guide                                                                                                                                                          |
| --- | ---------------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | SELECT & FROM                | Done    | [`SELECT-FROM.md`](SQL/CHAPTER-1/SELECT-FROM.md)                                                                                                               |
| 2   | WHERE clause                 | Done    | [`WHERE-CLAUSE-COMPLETE.md`](SQL/CHAPTER-2/WHERE-CLAUSE-COMPLETE.md)                                                                                           |
| 3   | ORDER BY                     | Done    | [`ORDER-BY-COMPLETE.md`](SQL/CHAPTER-3/ORDER-BY-COMPLETE.md)                                                                                                   |
| 4   | Aggregate functions          | Done    | [`AGGREGATE-FUNCTIONS-COMPLETE.md`](SQL/CHAPTER-4/AGGREGATE-FUNCTIONS-COMPLETE.md)                                                                             |
| 5   | GROUP BY                     | Done    | [`GROUP-BY-COMPLETE.md`](SQL/CHAPTER-5/GROUP-BY-COMPLETE.md)                                                                                                   |
| 6   | HAVING clause                | Done    | [`HAVING.md`](SQL/CHAPTER-6/HAVING.md)                                                                                                                         |
| 7   | JOINs (beginner to advanced) | Done    | [`SIMPLE_JOINS.md`](SQL/CHAPTER-7/SIMPLE_JOINS.md) → [`BASIC_JOINS.md`](SQL/CHAPTER-7/BASIC_JOINS.md) → [`ADVANCED_JOINS.md`](SQL/CHAPTER-7/ADVANCED_JOINS.md) |
| 8   | Subqueries & advanced topics | Planned | —                                                                                                                                                              |

More detail in [`SQL/docs/COURSE-STRUCTURE.md`](SQL/docs/COURSE-STRUCTURE.md) and [`SQL/docs/STATS.md`](SQL/docs/STATS.md).

### How a chapter flows

Theory → diagrams → exercises → answer keys → test series → projects → next chapter.

Check your work against the matching `ANSWERSHEETS/SHEET-X/` folder, but only after you've had a proper go at it. The full 8-week pace is in [`SQL/PATH/Learning-Roadmap.md`](SQL/PATH/Learning-Roadmap.md).

### Sample diagrams

|                                                       |                                                            |
| ----------------------------------------------------- | ---------------------------------------------------------- |
| ![JOIN types](SQL/IMAGES/join_types_venn_diagram.png) | ![SQL execution order](SQL/IMAGES/sql_execution_order.png) |
| JOIN types (Venn diagram)                             | Query execution order                                      |

There are more in [`SQL/IMAGES/`](SQL/IMAGES/).

### Database projects

| Project                                                             | Status       | Focus                                         |
| ------------------------------------------------------------------- | ------------ | --------------------------------------------- |
| [Employee Management System](SQL/PROJECTS/Employee-Database/)       | Active       | HR, payroll, project tracking across 8 tables |
| [Library Management](SQL/PROJECTS/Library-Management/)              | Schema ready | Catalog, patrons, overdue tracking            |
| [Enterprise Employee Management](SQL/PROJECTS/Enterprise-Employee/) | Schema ready | Multi-location HR, hierarchies                |

Sample queries and outcomes: [`SQL/docs/PROJECTS.md`](SQL/docs/PROJECTS.md)

---

## Python

A beginner-friendly path from your first `print()` to functions and the core data structures.

### Ways to learn it

| Option                            | Best for                      | Flow                                                                          |
| --------------------------------- | ----------------------------- | ----------------------------------------------------------------------------- |
| **5-day challenge** (recommended) | Steady, structured progress   | Day 1 → Day 5                                                                 |
| **Concept deep-dive**             | Mastering one topic at a time | Fundamentals → operators → conditionals → loops → functions → data structures |
| **Project-based**                 | Learning by building          | `guessing_game` → learn concepts → `MINI_PROJECT` → your own idea             |

### 5-day challenge

| Day | Topic             | You'll learn                      | Time    |
| --- | ----------------- | --------------------------------- | ------- |
| 1   | Variables & types | Data types, input/output, `print` | 2–3 hrs |
| 2   | Conditionals      | `if/elif/else`, operators, logic  | 2–3 hrs |
| 3   | Loops intro       | `for`, `while`, `range()`         | 2–3 hrs |
| 4   | Nested loops      | Pattern printing, 2D loops        | 2–3 hrs |
| 5   | Functions         | Parameters, return values, scope  | 2–3 hrs |

Plan on roughly 10–15 hours in total.

### Topics covered

- **Fundamentals:** output, comments, variables, data types, type conversion, indentation
- **Operators:** arithmetic, comparison, logical, assignment
- **Control flow:** `if/elif/else`, nested conditionals, ternary, `for`, `while`, nested loops, `break` / `continue` / `pass`
- **Functions:** definitions, parameters, return values, default arguments, scope, built-ins
- **Data structures:** strings and formatting (f-strings, `.format()`), lists, tuples, sets
- **Concepts:** keywords, literals, best practices, code conventions

### Projects and practice

- `guessing_game/` is mini project #1
- `MINI_PROJECT/` is mini project #2
- `practice_sheets/` has 30+ problems, beginner to advanced

### A 30-minute daily routine

```
5 min  → review yesterday's concept
15 min → learn something new and run the examples
8 min  → solve one practice problem
2 min  → jot down what you learned
```

---

## C++

The `CPP/` folder covers the fundamentals. It's a good base for data structures, algorithms and systems programming later on.

| Area                      | Topics                                                                       |
| ------------------------- | ---------------------------------------------------------------------------- |
| **Getting started**       | Program structure, `main()`, `cout` / `cin`, comments, compiling and running |
| **Core building blocks**  | Variables, data types, constants, type casting, operators                    |
| **Control flow**          | `if / else`, `switch`, `for`, `while`, `do-while`, `break` / `continue`      |
| **Functions**             | Declaration, parameters, return values, scope, recursion basics              |
| **Arrays & strings**      | 1D / 2D arrays, C-style strings and `std::string`                            |
| **Pointers & references** | Pointer basics, references, passing by value and by reference                |

> TODO: trim this table to exactly what's in `CPP/` and link each topic to its file, e.g. `[Loops](CPP/loops.cpp)`.

### Compile and run

```bash
g++ -std=c++17 filename.cpp -o filename
./filename
```

---

## Power BI

Interactive Microsoft Power BI dashboards that turn raw data into something you can actually make decisions from. Each project is a self-contained case study with the report file, screenshots and write-ups of the cleaning steps and DAX measures.

### Projects

| Project                                                                     | Business area                 | What's in it                                                     | Source data                      | Standalone repo                                                                                        |
| --------------------------------------------------------------------------- | ----------------------------- | ---------------------------------------------------------------- | -------------------------------- | ------------------------------------------------------------------------------------------------------ |
| [01 Student Performance Analysis](PowerBI/01-Student-Performance-Analysis/) | Education analytics           | Dashboard, data cleaning notes, DAX reference, business insights | Messy 10-row CSV                 | [student-performance-analytics](https://github.com/vishal-kushwaha-9912/student-performance-analytics) |
| [02 Sales and Marketing](PowerBI/02-Sales-and-Marketing/)                   | Sales and marketing analytics | Dashboard, business problem, cleaning notes, DAX measures        | Sales model and reporting inputs | [Data_Warehouse_Project](https://github.com/vishal-kushwaha-9912/Data_Warehouse_Project)               |

The standalone repos hold the full source and project history. This repo keeps the dashboards, screenshots and docs together in one place.

### Student Performance Analysis

The dashboard looks at:

- Total students, average marks and average attendance
- Performance bands and study-hour patterns
- Attendance against marks
- Individual student results
- Missing and outlier values

The dataset is deliberately messy and has only 10 records. It's there to practise cleaning and reporting, not to draw conclusions about real student populations.

Folders: [Dashboard](PowerBI/01-Student-Performance-Analysis/Dashboard/) • [Dataset](PowerBI/01-Student-Performance-Analysis/Dataset/) • [Documentation](PowerBI/01-Student-Performance-Analysis/Documentation/) • [Screenshots](PowerBI/01-Student-Performance-Analysis/Screenshots/)

### Sales and Marketing

The dashboard looks at:

- Sales performance over time
- Sales by country, product and category
- Top-performing products and revenue contribution
- Trends and key business segments

Some of the DAX in the docs is written up as a recommendation and still needs checking against the actual model inside the `.pbix`. Anything unverified is marked as such.

Folders: [Dashboard](PowerBI/02-Sales-and-Marketing/Dashboard/) • [Documentation](PowerBI/02-Sales-and-Marketing/Documentation/) • [Screenshots](PowerBI/02-Sales-and-Marketing/Screenshots/)

### Screenshots

**Student Performance**

| Overview                                                                                                                                                                    | Student performance                                                                                                                                                                      | Attendance analysis                                                                                                                                                             |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [![Overview](PowerBI/01-Student-Performance-Analysis/Screenshots/01-dashboard-overview.png)](PowerBI/01-Student-Performance-Analysis/Screenshots/01-dashboard-overview.png) | [![Student performance](PowerBI/01-Student-Performance-Analysis/Screenshots/02-student-performance.png)](PowerBI/01-Student-Performance-Analysis/Screenshots/02-student-performance.png) | [![Attendance](PowerBI/01-Student-Performance-Analysis/Screenshots/03-attendance-analysis.png)](PowerBI/01-Student-Performance-Analysis/Screenshots/03-attendance-analysis.png) |

**Sales and Marketing**

| Dashboard overview                                                                                                                                        | Sales analysis                                                                                                                                    |
| --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| [![Sales overview](PowerBI/02-Sales-and-Marketing/Screenshots/dashboard-overview.png)](PowerBI/02-Sales-and-Marketing/Screenshots/dashboard-overview.png) | [![Sales analysis](PowerBI/02-Sales-and-Marketing/Screenshots/sales-analysis.png)](PowerBI/02-Sales-and-Marketing/Screenshots/sales-analysis.png) |

| Country analysis                                                                                                                                        | Top-product analysis                                                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [![Sales by country](PowerBI/02-Sales-and-Marketing/Screenshots/sales-by-country.png)](PowerBI/02-Sales-and-Marketing/Screenshots/sales-by-country.png) | [![Top products](<PowerBI/02-Sales-and-Marketing/Screenshots/Top-product-analysis .png>)](<PowerBI/02-Sales-and-Marketing/Screenshots/Top-product-analysis .png>) |

### Opening a dashboard

1. Go to a project's `Dashboard/` folder.
2. Open the `.pbix.pbix` file in Power BI Desktop.
3. Look through the pages, slicers and filters.
4. If Power BI asks to refresh data, check the data source settings first.

The doubled `.pbix.pbix` extension is a leftover from the original file names. Power BI opens it fine, but you can rename it to a plain `.pbix`.

### Using the dashboards

- Start on the overview page to see the main KPIs.
- Use slicers to narrow things down and compare against the unfiltered view.
- Hover for tooltips, and click a visual to cross-filter the others.
- Read the project docs before applying any finding to a real decision.

### Refreshing the data

The Student Performance project reads a local CSV from `Dataset/`. For Sales and Marketing, check the configured source paths and credentials in Power BI Desktop before refreshing. If you move a project, update the data source paths, then re-check column names, data types and relationships. And don't store passwords or tokens inside report files.

### Tools used

Power BI Desktop, DAX, Power Query (M), CSV sources, and Markdown for the documentation.

### Caveats

- A dashboard is only as good as the data behind it, and small datasets show a technique rather than a trend.
- Validate calculated measures against the model and agreed business definitions.
- `.pbix` files are binary and don't diff well in Git, so the screenshots and written logic are there to make review easier.
- Dates and values in screenshots can go out of date as the reports change.

---

## How to use this repo

1. **Pick a track.** SQL, Python, C++ or Power BI.
2. **Read the theory first.** Notes and diagrams before exercises.
3. **Type the code yourself.** Don't just read it.
4. **Check the answers last.** Compare only after you've tried.
5. **Build something.** Use a project to apply what you learned.
6. **Go back to the hard bits.** Review what felt shaky.

A few habits that help: 30 minutes a day beats 5 hours once a week, changing an example to see what breaks teaches more than reading it, error messages are worth reading properly, and notes in your own words stick better.

**For teachers:** the chapters work as teaching material, the practice sheets as homework and the projects and dashboards as assessments.

---

## Suggested roadmap

| Phase | Focus                                 | Where                                            |
| ----- | ------------------------------------- | ------------------------------------------------ |
| 1     | Programming fundamentals              | [Python 5-day challenge](#5-day-challenge)       |
| 2     | The same ideas in a compiled language | [C++](#c)                                        |
| 3     | Working with data                     | [SQL chapters 1–6](#course-structure)            |
| 4     | Combining tables                      | [SQL chapter 7 and projects](#database-projects) |
| 5     | Showing the data                      | [Power BI dashboards](#power-bi)                 |
| 6     | Next up                               | Subqueries, window functions, CTEs, OOP, DSA     |

### What's next

- **SQL:** chapter 8 on subqueries, window functions and recursive CTEs
- **Python:** OOP, file handling, exceptions, then NumPy and Pandas
- **C++:** OOP, the STL, and data structures and algorithms
- **Power BI:** consistent KPI cards and filter panes, documented data models, a shared catalog of DAX measures, data dictionaries for each dataset, and publishing selected dashboards to Power BI Service

---

## Read online

SQL chapters 1–7 are also published on Hashnode: [detailsnotes.hashnode.dev](https://detailsnotes.hashnode.dev/sql-chapter-1)

---

## Troubleshooting

| Problem                                | Fix                                                                                           |
| -------------------------------------- | --------------------------------------------------------------------------------------------- |
| `python: command not found`            | Install [Python 3.8+](https://www.python.org/downloads/) and add it to your PATH              |
| `ModuleNotFoundError`                  | `pip install <module_name>`                                                                   |
| `IndentationError`                     | Stick to 4 spaces everywhere                                                                  |
| `NameError`                            | Check for typos and variable scope (Python is case-sensitive)                                 |
| Jupyter won't start                    | `pip install jupyter --upgrade`, then `jupyter notebook`                                      |
| Kernel crashes                         | `pip install ipykernel && python -m ipykernel install --user`                                 |
| `g++: command not found`               | Install MinGW (Windows), Xcode CLT (macOS) or `build-essential` (Linux)                       |
| Power BI asks for a data source path   | Point it at the CSV in the project's `Dataset/` folder, or re-check the source in Power Query |
| Can't open the `.pbix` on Mac or Linux | Power BI Desktop is Windows-only, so use the screenshots in `Screenshots/` instead            |

---

## Contributing

Spotted a mistake or have a suggestion? Contributions are welcome.

1. Fork the repo
2. Create a branch: `git checkout -b feature/improvement`
3. Commit: `git commit -m "Add: clearer explanation of GROUP BY"`
4. Push and open a pull request

When adding a Power BI project, include the `.pbix`, screenshots in report order, and docs covering cleaning, measures and limitations. Details are in [`CONTRIBUTING.md`](CONTRIBUTING.md).

---

## FAQ

**Do I need prior experience?** No, everything starts from zero.

**Which track should I start with?** Python if you're new to programming, SQL if you want data skills quickly. Do SQL before Power BI.

**Are solutions provided?** SQL has full answer sheets, and most Python problems have solutions or hints.

**Do I need Power BI Pro?** No. Power BI Desktop is free and is all you need to open and explore the dashboards.

**Can I use this alongside other courses?** Sure, it works well as supplementary material.

**Can I share it?** Yes. Share it, fork it, contribute.

---

## Changelog

Version history lives in [`CHANGELOG.md`](CHANGELOG.md). The latest addition is the Power BI track.

---

## License# Contributing to Learning Hub

Thank you for helping improve Learning Hub. Contributions may include documentation fixes, additional practice problems, optimized examples, SQL projects, Python notebooks, C++ programs, Power BI improvements, and corrections.

## Ways to Contribute

- Fix spelling, formatting, or broken links.
- Improve explanations and code comments.
- Add examples and exercises.
- Correct SQL, Python, C++, or Power BI documentation.
- Add test cases or implementation notes.
- Improve repository structure and navigation.

Please open an issue before proposing large structural changes.

## Before Contributing

Ensure that:

- Code uses clear and consistent naming.
- Examples are tested before submission.
- Documentation uses accurate file paths.
- No credentials, API keys, personal data, or private datasets are included.
- Changes focus on the relevant learning track.
- Existing repository structure and conventions are preserved.

## Development Workflow

1. Fork the repository.

2. Clone your fork:

```powershell
git clone https://github.com/your-username/Learning-Hub.git
cd Learning-Hub

Released under the [MIT License](LICENSE). You can use, modify and distribute it as long as the license and copyright notice stay with it.

The MIT license covers the notes, code and original work in this repo. Power BI logos, third-party assets and any outside source data may carry their own terms.

---

## Author

**Vishal Kushwaha**

- LinkedIn: [Vishal Kushwaha](https://www.linkedin.com/in/vishal-kushwaha-0982a2332)
- GitHub: [@vishal-kushwaha-9912](https://github.com/vishal-kushwaha-9912)

---

<div align="center">

If this repo helped you, a star, a share or a pull request is always appreciated.

</div>
