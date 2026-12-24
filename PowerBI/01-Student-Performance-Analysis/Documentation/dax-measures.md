# Power BI Calculations

## Data source

The dashboard uses `student_performance_transformed` from the pipeline (10 students).

## Calculations used by the visuals

The visuals aggregate columns directly (implicit measures). The DAX below is the **equivalent expression** for each one, not code copied from the `.pbix`.

| Visual | Aggregation | Equivalent DAX |
|---|---|---|
| Total Students | Count of `student_id` | `COUNT(student_performance_transformed[student_id])` |
| Average Marks | Average of `marks` | `AVERAGE(student_performance_transformed[marks])` |
| Average Attendance | Average of `attendance` | `AVERAGE(student_performance_transformed[attendance])` |
| Performance Distribution | Count of `student_id` by `performance` | `COUNT(student_performance_transformed[student_id])` |
| Average Marks by Performance | Average of `marks` by `performance` | `AVERAGE(student_performance_transformed[marks])` |
| Individual Student Marks | Sum of `marks` by `name` | `SUM(student_performance_transformed[marks])` |
| Attendance vs Marks | Sum of each by `name` | `SUM(...)` |

The page also has a Study Hours vs Marks scatter chart, a student details table, and slicers for performance and attendance group.

## Expected values with no filters

| Metric | Value |
|---|---:|
| Total students | 10 |
| Average marks | 78.50 |
| Average attendance (9 non-missing values) | 85.78 |

## Suggested improvement

Replace implicit aggregations with named measures such as `Average Marks`, so definitions are reusable and reviewable.
