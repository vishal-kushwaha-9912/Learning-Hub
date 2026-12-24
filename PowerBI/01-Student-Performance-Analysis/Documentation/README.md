# Student Performance Analytics & Automated ETL Pipeline

[![ETL Pipeline](https://github.com/vishal-kushwaha-9912/student-performance-analytics/actions/workflows/etl-pipeline.yml/badge.svg)](https://github.com/vishal-kushwaha-9912/student-performance-analytics/actions/workflows/etl-pipeline.yml)
![Python](https://img.shields.io/badge/Python-3.14-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-ETL-150458?logo=pandas)
![Tests](https://img.shields.io/badge/Pytest-9_tests-0A9EDC?logo=pytest)
![License](https://img.shields.io/badge/License-MIT-green)

A modular Python ETL pipeline that cleans, validates, transforms and analyzes student performance data, with a Power BI dashboard.

## Highlights

- Cleans a deliberately messy 10-student dataset
- Separate extract, clean, validate, transform, analyze and load modules
- 9 Pytest tests for the pipeline
- GitHub Actions workflow and Power BI dashboard

## Quick start

```bash
git clone https://github.com/vishal-kushwaha-9912/student-performance-analytics.git
cd student-performance-analytics
python -m venv .venv
source .venv/bin/activate        # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m src.pipeline
```

| Task | Command |
|---|---|
| Run the pipeline | `python -m src.pipeline` |
| Run the tests | `python -m pytest tests/test_pipeline.py -v` |

## Results (10 students)

| Metric | Value |
|---|---:|
| Average marks | 78.5 |
| Highest / lowest marks | 96 / 48 |
| Average study hours | 2.78 |
| Average attendance (9 recorded values) | 85.78% |

## Data flow

```mermaid
flowchart LR
    A[(Raw CSV)] --> B[ETL pipeline] --> C[data/processed/] --> D[Power BI]
```

## Project structure

```text
├── .github/workflows/etl-pipeline.yml
├── data/raw/                  # Input CSV
├── powerbi/                   # Dashboard (.pbix)
├── src/                       # ETL pipeline
├── tests/
├── Documentation/
├── main.py
└── requirements.txt
```

Processed files are generated in `data/processed/` and are not committed.

## Documentation

- [Project overview](Documentation/project-overview.md)
- [Data cleaning and transformation](Documentation/data-cleaning.md)
- [Power BI calculations](Documentation/dax-measures.md)
- [Findings and limitations](Documentation/business-insights.md)

## Roadmap

- Replace `print` statements with structured logging
- Add named Power BI measures

## License

The project code is under the [MIT License](LICENSE).

## Author

**Vishal Kushwaha** · [GitHub](https://github.com/vishal-kushwaha-9912) · [LinkedIn](https://linkedin.com/in/vishalkushwaha9912)
