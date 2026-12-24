# Data Cleaning, Validation and Transformation

### Cleaning

| Column | Rule |
|---|---|
| `study_hours` | Remove ` hrs`, convert to numeric, fill missing values with the median |
| `attendance` | Remove `%`, convert to numeric, set values above 100 to missing |
| `marks` | Remove `/100`, convert to numeric |

Text that cannot be converted becomes missing.

### Validation

Required columns, unique `student_id`, `marks` and `attendance` within 0–100, and non-negative study and sleep hours. Missing values are excluded from range checks. A failed check raises `ValueError`.

### Derived columns

| Column | Bands |
|---|---|
| `performance` (marks) | 0–49 Needs Improvement, 50–69 Average, 70–84 Good, 85–100 Excellent |
| `attendance_group` | 0–59 Low, 60–74 Moderate, 75–89 Good, 90–100 Excellent |

The bands assume whole-number scores; a value such as 49.5 falls in the higher band.
