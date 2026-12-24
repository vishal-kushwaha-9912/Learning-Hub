# Power BI Dashboard Portfolio

[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi)](https://powerbi.microsoft.com/)
[![Data Analytics](https://img.shields.io/badge/Data%20Analytics-Portfolio-1F6F78)](.)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

A curated collection of interactive **Microsoft Power BI** dashboards built to convert raw datasets into clear, decision-oriented business insights. This repository documents the complete portfolio structure, data sources, dashboard assets, screenshots, and supporting analysis files.

## Table of Contents

- [Portfolio Overview](#portfolio-overview)
- [Projects](#projects)
- [Repository Structure](#repository-structure)
- [Dashboard Assets](#dashboard-assets)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
- [How to Use a Dashboard](#how-to-use-a-dashboard)
- [Data and Refresh](#data-and-refresh)
- [Documentation Standards](#documentation-standards)
- [Screenshots](#screenshots)
- [Naming Conventions](#naming-conventions)
- [Limitations and Best Practices](#limitations-and-best-practices)
- [Future Roadmap](#future-roadmap)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

## Portfolio Overview

The portfolio demonstrates practical business intelligence skills across the full analytics workflow:

1. Import or collect source data.
2. Clean and transform fields for reporting.
3. Build an analytical data model.
4. Create calculated measures and business metrics.
5. Design interactive dashboards and visualizations.
6. Capture insights, assumptions, and limitations.
7. Document the project so another analyst can reproduce or review it.

The projects vary by domain and data preparation approach. They are stored as independent case studies rather than as a single shared application.

## Projects

| Project | Business Area | Primary Deliverables | Source Data |
|---|---|---|---|
| [01-Student-Performance-Analysis](01-Student-Performance-Analysis/) | Education analytics | Student performance dashboard, data cleaning notes, DAX reference | Messy CSV dataset |
| [02-Sales-and-Marketing](02-Sales-and-Marketing/) | Sales and marketing analytics | Sales dashboard, business problem, cleaning notes, DAX measures | Sales model and reporting inputs |

The projects are also maintained as separate GitHub repositories:

- [Student Performance Analytics](https://github.com/vishal-kushwaha-9912/student-performance-analytics)
- [Data Warehouse Project](https://github.com/vishal-kushwaha-9912/Data_Warehouse_Project)

Clone the linked repository for its complete source code and project history. Use this portfolio repository as the consolidated presentation layer for the dashboard screenshots and supporting documents.

### 1. Student Performance Analysis

**Standalone repository:** [vishal-kushwaha-9912/student-performance-analytics](https://github.com/vishal-kushwaha-9912/student-performance-analytics)

The Student Performance Analysis dashboard explores:

- Total number of students
- Average marks
- Average attendance
- Performance bands
- Study-hour patterns
- Attendance against marks
- Individual student results
- Missing or outlier values

This case study uses a deliberately imperfect 10-record CSV dataset. It is intended to demonstrate data cleaning and reporting concepts; it is not large enough to support general conclusions about student populations.

Key folders:

- [Dashboard](01-Student-Performance-Analysis/Dashboard/)
- [Dataset](01-Student-Performance-Analysis/Dataset/)
- [Documentation](01-Student-Performance-Analysis/Documentation/)
- [Screenshots](01-Student-Performance-Analysis/Screenshots/)

### 2. Sales and Marketing

**Standalone repository:** [vishal-kushwaha-9912/Data_Warehouse_Project](https://github.com/vishal-kushwaha-9912/Data_Warehouse_Project)

The Sales and Marketing dashboard evaluates:

- Sales performance over time
- Sales by country
- Sales by product and category
- Top-performing products
- Revenue contribution
- Sales trends and key business segments

The project also includes proposed DAX calculations and detailed cleaning rules. Some calculations are documented as recommendations and may require validation against the actual model inside the `.pbix` file.

Key folders:

- [Dashboard](02-Sales-and-Marketing/Dashboard/)
- [Documentation](02-Sales-and-Marketing/Documentation/)
- [Screenshots](02-Sales-and-Marketing/Screenshots/)

## Repository Structure

```text
Power-BI-Dashboard-Portfolio/
|
|-- README.md
|-- LICENSE
|-- CONTRIBUTING.md
|-- .gitignore
|-- .gitattributes
|
|-- 01-Student-Performance-Analysis/
|   |-- README.md
|   |-- Dashboard/
|   |   `-- Student_Performance_Analytics_Dashboard.pbix.pbix
|   |-- Dataset/
|   |   `-- student_performance_messy.csv
|   |-- Documentation/
|   |   |-- README.md
|   |   |-- project-overview.md
|   |   |-- data-cleaning.md
|   |   |-- dax-measures.md
|   |   `-- business-insights.md
|   `-- Screenshots/
|       |-- 01-dashboard-overview.png
|       |-- 02-student-performance.png
|       `-- 03-attendance-analysis.png
|
`-- 02-Sales-and-Marketing/
    |-- README.md
    |-- Dashboard/
    |   `-- sales_dashboard.pbix.pbix
    |-- Documentation/
    |   |-- business-problem.md
    |   |-- data-cleaning.md
    |   `-- dax-measures.md
    `-- Screenshots/
        |-- dashboard-overview.png
        |-- sales-analysis.png
        |-- sales-by-country.png
        `-- Top-product-analysis .png
```

### Folder Responsibilities

| Folder or file | Purpose |
|---|---|
| `Dashboard/` | Contains the editable Microsoft Power BI report file. |
| `Dataset/` | Stores source data used for a dashboard, when available. |
| `Documentation/` | Captures business context, transformation logic, measures, assumptions, insights, and limitations. |
| `Screenshots/` | Provides static previews of report pages for quick review without opening Power BI Desktop. |
| `README.md` | Gives an overview and navigation guidance for the portfolio or individual project. |
| `LICENSE` | Defines the MIT license terms for the original repository content. |
| `CONTRIBUTING.md` | Documents contribution and pull-request guidelines. |
| `.gitignore` | Prevents temporary, local, secret, cache, and generated files from being committed. |
| `.gitattributes` | Defines consistent text and binary handling across Git and operating systems. |
| `*.pbix.pbix` | Power BI report file. The repeated extension appears in the existing file names and can be corrected when the reports are renamed. |
| `*.csv` | Tabular source data used for import and refresh exercises. |
| `*.md` | Human-readable analytical, technical, or portfolio documentation. |
| `*.png` | Visual report snapshots used in documentation and portfolio previews. |

## Dashboard Assets

The `Dashboard/` folders contain the main deliverables:

- [Student Performance Analytics Dashboard](01-Student-Performance-Analysis/Dashboard/Student_Performance_Analytics_Dashboard.pbix.pbix)
- [Sales and Marketing Dashboard](02-Sales-and-Marketing/Dashboard/sales_dashboard.pbix.pbix)

Power BI report files should be treated as source artifacts. If a dashboard is edited, save the updated report and add or replace the corresponding screenshots so the repository remains easy to review.

## Technology Stack

| Area | Technology |
|---|---|
| Reporting | Microsoft Power BI Desktop |
| Data language | Data Analysis Expressions (DAX) |
| Data preparation | Power Query / M transformation concepts and documented cleaning rules |
| Source format | CSV |
| Documentation | GitHub-flavored Markdown |
| Version control | Git and GitHub |

## Getting Started

### Prerequisites

- Microsoft Power BI Desktop
- Windows is recommended because Power BI Desktop is currently available for Windows
- Git, if the repository will be cloned or maintained locally

### Clone the Repository

```powershell
git clone https://github.com/vishal-kushwaha-9912/Power-BI-Dashboard-Portfolio.git
cd Power-BI-Dashboard-Portfolio
```

Use the repository URL for the actual remote if it differs from the command above.

To work with or inspect either project in its standalone repository:

```powershell
git clone https://github.com/vishal-kushwaha-9912/student-performance-analytics.git
git clone https://github.com/vishal-kushwaha-9912/Data_Warehouse_Project.git
```

### Open a Dashboard

1. Navigate to a project's `Dashboard/` folder.
2. Open the `.pbix.pbix` file in Power BI Desktop.
3. Review the report pages, visual interactions, filters, and slicers.
4. If Power BI asks to refresh data, inspect the data source settings before proceeding.

The `.pbix.pbix` extension should normally be renamed to `.pbix` by double-clicking the file name and removing the duplicated extension. Power BI Desktop can open the file as stored, but a standard single `.pbix` extension is preferable for maintainability.

## How to Use a Dashboard

1. Start from the overview page to understand the main KPIs.
2. Use slicers and filters to narrow the analysis.
3. Hover over marks and charts for tooltips and additional detail.
4. Interact with a visual; Power BI may cross-filter or cross-highlight other visuals.
5. Drill into available fields or pages when drill actions are configured.
6. Compare filtered results with the unfiltered baseline.
7. Read the project documentation before applying findings to real decisions.

## Data and Refresh

The Student Performance project includes a local CSV in `Dataset/`. The Sales and Marketing project should be checked for its configured source paths and credentials inside Power BI Desktop.

Before sharing or refreshing a report:

- Confirm that every source file is available at the configured path.
- Update relative or absolute data source paths if the project is moved.
- Verify data types and column names after loading.
- Replace credentials if the report connects to a secured service.
- Apply and validate the documented cleaning rules.
- Check that refresh output is compatible with existing relationships and visuals.
- Do not store passwords or access tokens inside report files or source code.

## Documentation Standards

Each project-level README should ideally contain:

- Project purpose
- Business question
- Data source
- Dashboard objectives
- Data model summary
- Cleaning and transformation approach
- Key measures
- Visual overview
- Insights
- Assumptions
- Limitations
- How to open or refresh the report

The supporting Markdown files in this portfolio should be kept consistent with the report. A named DAX measure, field, visual, or filter that exists only in documentation should be clearly marked as proposed or unverified.

## Screenshots

Screenshots make the portfolio accessible on GitHub and help reviewers assess the report before downloading a large `.pbix` file.

### Student Performance

| Overview | Student Performance | Attendance Analysis |
|---|---|---|
| [![Overview](01-Student-Performance-Analysis/Screenshots/01-dashboard-overview.png)](01-Student-Performance-Analysis/Screenshots/01-dashboard-overview.png) | [![Student performance](01-Student-Performance-Analysis/Screenshots/02-student-performance.png)](01-Student-Performance-Analysis/Screenshots/02-student-performance.png) | [![Attendance](01-Student-Performance-Analysis/Screenshots/03-attendance-analysis.png)](01-Student-Performance-Analysis/Screenshots/03-attendance-analysis.png) |

### Sales and Marketing

| Dashboard Overview | Sales Analysis |
|---|---|
| [![Sales overview](02-Sales-and-Marketing/Screenshots/dashboard-overview.png)](02-Sales-and-Marketing/Screenshots/dashboard-overview.png) | [![Sales analysis](02-Sales-and-Marketing/Screenshots/sales-analysis.png)](02-Sales-and-Marketing/Screenshots/sales-analysis.png) |

| Country Analysis | Top-Product Analysis |
|---|---|
| [![Sales by country](02-Sales-and-Marketing/Screenshots/sales-by-country.png)](02-Sales-and-Marketing/Screenshots/sales-by-country.png) | [![Top products](<02-Sales-and-Marketing/Screenshots/Top-product-analysis .png>)](<02-Sales-and-Marketing/Screenshots/Top-product-analysis .png>) |

## Naming Conventions

Recommended names for future work:

- Use sequential prefixes for project folders: `03-Project-Name`.
- Use lowercase, hyphen-separated names for project and documentation folders.
- Use descriptive names for dashboard files: `student-performance-dashboard.pbix`.
- Use `01-`, `02-`, and `03-` prefixes for screenshots in report order.
- Keep screenshot names short, consistent, and free of trailing spaces.
- Use `.md` files for business and technical documentation.
- Preserve source datasets unless they contain sensitive or confidential information.

## Limitations and Best Practices

- Dashboard outputs are based on the quality and completeness of the source data.
- Small datasets may demonstrate a technique but not support broad conclusions.
- Calculated metrics should be validated against the report model and accepted business definitions.
- Reports should not expose personally identifiable or confidential data.
- Binary `.pbix` files are difficult to review with Git diff tools; screenshots and written logic improve code-review visibility.
- A repository can contain a report, but it cannot guarantee that source credentials or external refresh services are available.
- Date ranges and values in screenshots may become outdated as reports evolve.

## Future Roadmap

Planned improvements for the portfolio may include:

- Standardizing every report to a single `.pbix` file extension
- Adding consistent KPI cards and filter panes
- Publishing a PDF or screenshot export for every report page
- Documenting semantic models and table relationships
- Adding a catalog of DAX measures shared across projects
- Including sample refresh instructions
- Adding data dictionaries for every source dataset
- Publishing selected dashboards to Power BI Service
- Adding data-quality and validation notes

## Contributing

Contributions are welcome. Before adding or updating a project, review the [Contributing Guide](CONTRIBUTING.md) for repository structure, documentation, screenshot, security, and pull-request expectations.

## Author

**Vishal Kushwaha**

- [GitHub](https://github.com/vishal-kushwaha-9912)
- [LinkedIn](https://linkedin.com/in/vishalkushwaha9912)

## License

This portfolio is licensed under the [MIT License](LICENSE).

Copyright (c) 2026 Vishal Kushwaha.

The MIT license applies to the repository documentation and original portfolio work. Power BI reports, datasets, logos, screenshots, third-party assets, and source data may be subject to additional ownership or usage restrictions.
