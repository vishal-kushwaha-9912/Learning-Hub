# Student Performance Analytics

[![ETL Pipeline](https://github.com/vishal-kushwaha-9912/student-performance-analytics/actions/workflows/etl-pipeline.yml/badge.svg)](https://github.com/vishal-kushwaha-9912/student-performance-analytics/actions/workflows/etl-pipeline.yml)
![Python](https://img.shields.io/badge/Python-3.14-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-ETL-150458?logo=pandas)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

An end-to-end analytics project: a modular Python ETL pipeline takes messy student records, cleans and validates them, and prepares them for a Power BI dashboard.

## Highlights

| Students | Average Marks | Average Study Hours | Average Attendance |
|---:|---:|---:|---:|
| 10 | 78.5 | 2.78 | 85.78% |

- 6 of 10 students are in the Excellent band.
- Data quality checks stop the pipeline when a rule is broken.
- 9 Pytest tests cover the pipeline, with automation through GitHub Actions.

## Architecture

```mermaid
flowchart LR
    A[(Raw CSV)] --> B[Extract] --> C[Clean] --> D[Validate]
    D --> E[Transform] --> F[Analyze] --> G[Load] --> H[Power BI]
```

## Getting started

### Prerequisites

- Python 3.14
- Git
- Power BI Desktop (to open the dashboard)

### Installation

```bash
git clone https://github.com/vishal-kushwaha-9912/student-performance-analytics.git
cd student-performance-analytics
python -m venv .venv
source .venv/bin/activate        # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### Usage

```bash
python -m src.pipeline                        # run the pipeline
python -m pytest tests/test_pipeline.py -v    # run the tests
```

Outputs are written to `data/processed/`. Then open `powerbi/Student_Performance_Analytics_Dashboard.pbix`. If refresh fails, update its data source path.

## Power BI dashboard

This project is part of my **Power BI dashboard portfolio**.

1. Run `python -m src.pipeline` to create the processed data.
2. In Power BI Desktop, choose **Get data → Text/CSV** and select `data/processed/student_performance_transformed.csv`.
3. Check the data types, then select **Load**.
4. Add the visuals:

| Visual | Shows |
|---|---|
| Cards | Total students, average marks, average attendance |
| Column chart | Average marks by performance |
| Donut chart | Performance distribution |
| Bar chart | Individual student marks |
| Scatter charts | Attendance vs marks, study hours vs marks |
| Table | Student details |
| Slicers | Performance, attendance group |

5. Save the report in `powerbi/`.

## Data quality rules

- Student IDs must be unique.
- Marks and attendance must be between 0 and 100.
- Study and sleep hours cannot be negative.

## Project structure

```text
├── .github/workflows/   # CI workflow
├── data/raw/            # Input data
├── Documentation/       # Project documents
├── powerbi/             # Dashboard
├── src/                 # ETL modules
├── tests/               # Pytest suite
├── main.py
└── requirements.txt
```

## Documentation

- [Project overview](Documentation/project-overview.md)
- [Data cleaning](Documentation/data-cleaning.md)
- [Power BI calculations](Documentation/dax-measures.md)
- [Findings and limitations](Documentation/business-insights.md)

## Limitations

The dataset has only 10 records, so it demonstrates the workflow and cannot support general conclusions about student performance.

## Author

**Vishal Kushwaha** · [GitHub](https://github.com/vishal-kushwaha-9912) · [LinkedIn](https://linkedin.com/in/vishalkushwaha9912)

## License

[MIT](LICENSE)
