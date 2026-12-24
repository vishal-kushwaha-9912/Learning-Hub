# Project Overview

## Purpose

Show how raw student records become validated, analysis-ready data through modular, tested ETL pipelines.

## Scope

| Item | Detail |
|---|---|
| Input | `student_performance_messy.csv` |
| Size | 10 rows × 6 columns |
| Score | `marks` (0–100) |
| Code | `src/` |
| Output | `data/processed/` |

## Architecture

The pipeline runs **extract → clean → validate → transform → analyze → load**.

The load step writes three files: `student_performance_cleaned.csv`, `student_performance_transformed.csv` and `performance_summary.csv`.

## Technology

Python, Pandas, Pytest, GitHub Actions and Power BI. CI uses Python 3.14; dependencies are pinned in `requirements.txt`.

## Testing and automation

- 9 tests cover the pipeline.
- The workflow runs on pushes and pull requests to `main`, on demand, and daily at 03:30 UTC (09:00 IST).
- It runs the tests and the pipeline, and keeps `data/processed/*.csv` as an artifact for 14 days.
