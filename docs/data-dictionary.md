# Data dictionary

The semantic model contains three tables: one typed fact table (`HR`), one unpivoted helper table (`Engagement Drivers`) and a dedicated measure table (`_Measures`). All shaping and derived columns are produced in Power Query (M); there are no DAX calculated columns.

`HR` has 39 columns (including hidden sort helpers and keys) and 1,470 rows. `_Measures` holds 17 explicit measures.

## Table: HR

| Column | Type | Visible | Description |
| --- | --- | --- | --- |
| `EmployeeNumber` | Integer | No | Unique employee identifier (1-2068 across 1,470 rows). |
| `Age` | Integer | Yes | Employee age in years. |
| `Age Band` | Text | Yes | Age grouped into five bands. |
| `Age Band Order` | Integer | No | Sort helper for Age Band. |
| `Gender` | Text | Yes | Female / Male. |
| `MaritalStatus` | Text | Yes | Divorced / Married / Single. |
| `Department` | Text | Yes | Human Resources / Research & Development / Sales. |
| `JobRole` | Text | Yes | One of nine job roles. |
| `JobLevel` | Integer | Yes | Job level 1-5. |
| `Education` | Integer | Yes | Education level 1-5. |
| `EducationField` | Text | Yes | One of six education fields. |
| `BusinessTravel` | Text | Yes | Non-Travel / Travel_Frequently / Travel_Rarely. |
| `OverTime` | Text | Yes | Whether the employee works overtime. |
| `DistanceFromHome` | Integer | Yes | Distance from home (1-29). |
| `MonthlyIncome` | Integer | Yes | Monthly income in dataset currency units. |
| `DailyRate` | Integer | Yes | Daily rate. |
| `HourlyRate` | Integer | Yes | Hourly rate. |
| `MonthlyRate` | Integer | Yes | Monthly rate. |
| `PercentSalaryHike` | Integer | Yes | Percent salary hike (11-25). |
| `StockOptionLevel` | Integer | Yes | Stock option level 0-3. |
| `TotalWorkingYears` | Integer | Yes | Total years of work experience. |
| `NumCompaniesWorked` | Integer | Yes | Number of previous employers. |
| `TrainingTimesLastYear` | Integer | Yes | Training sessions attended last year. |
| `YearsAtCompany` | Integer | Yes | Years at the company. |
| `Tenure Band` | Text | Yes | Years at company grouped into five bands. |
| `Tenure Band Order` | Integer | No | Sort helper for Tenure Band. |
| `YearsInCurrentRole` | Integer | Yes | Years in the current role. |
| `YearsSinceLastPromotion` | Integer | Yes | Years since the last promotion. |
| `YearsWithCurrManager` | Integer | Yes | Years with the current manager. |
| `Attrition` | Text | Yes | Yes / No. Target of the analysis. |
| `Is Leaver` | Integer | No | 1 when Attrition = Yes, else 0. |
| `PerformanceRating` | Integer | Yes | Observed values are 3 and 4 only. |
| `Performance Label` | Text | Yes | Rating 3 / Rating 4. |
| `JobSatisfaction` | Integer | Yes | Job satisfaction, 1-4 scale. |
| `Job Satisfaction Level` | Text | Yes | Text label (1-4) for the job satisfaction scale. |
| `EnvironmentSatisfaction` | Integer | Yes | Environment satisfaction, 1-4 scale. |
| `RelationshipSatisfaction` | Integer | Yes | Relationship satisfaction, 1-4 scale. |
| `WorkLifeBalance` | Integer | Yes | Work-life balance, 1-4 scale. |
| `JobInvolvement` | Integer | Yes | Job involvement, 1-4 scale. |

Constant source columns (`EmployeeCount`, `Over18`, `StandardHours`) are removed during shaping because they hold a single value for every row.

## Table: Engagement Drivers

| Column | Type | Visible | Description |
| --- | --- | --- | --- |
| `EmployeeNumber` | Integer | No | Links each driver score back to HR. |
| `Driver` | Text | Yes | Engagement driver name. |
| `Driver Order` | Integer | No | Sort helper for Driver. |
| `Score` | Integer | Yes | Score on the 1-4 scale. |

The table is the five 1-4 scale questions (JobSatisfaction, EnvironmentSatisfaction, RelationshipSatisfaction, WorkLifeBalance, JobInvolvement) unpivoted to one row per employee and driver, yielding 7,350 rows. `Engagement Drivers[EmployeeNumber]` has a many-to-one relationship to `HR[EmployeeNumber]`.

## Table: _Measures

| Measure | Folder | Format | DAX |
| --- | --- | --- | --- |
| Total Employees | 01 Core | `#,##0` | `DISTINCTCOUNT(HR[EmployeeNumber])` |
| Attrition Count | 01 Core | `#,##0` | `CALCULATE([Total Employees], HR[Is Leaver] = 1)` |
| Attrition Rate | 01 Core | `0.0%` | `DIVIDE([Attrition Count], [Total Employees])` |
| Avg Monthly Income | 02 Workforce | `\$#,##0` | `AVERAGE(HR[MonthlyIncome])` |
| Avg Age | 02 Workforce | `0.0` | `AVERAGE(HR[Age])` |
| Avg Tenure | 02 Workforce | `0.0` | `AVERAGE(HR[YearsAtCompany])` |
| Avg Tenure of Leavers | 02 Workforce | `0.0` | `CALCULATE([Avg Tenure], HR[Is Leaver] = 1)` |
| High Performers | 03 Performance | `#,##0` | `CALCULATE([Total Employees], HR[PerformanceRating] = 4)` |
| % High Performers | 03 Performance | `0.0%` | `DIVIDE([High Performers], [Total Employees])` |
| Avg Performance Rating | 03 Performance | `0.00` | `AVERAGE(HR[PerformanceRating])` |
| Avg Job Satisfaction | 04 Satisfaction | `0.00` | `AVERAGE(HR[JobSatisfaction])` |
| Avg Environment Satisfaction | 04 Satisfaction | `0.00` | `AVERAGE(HR[EnvironmentSatisfaction])` |
| Low Job Satisfaction | 04 Satisfaction | `#,##0` | `CALCULATE([Total Employees], HR[JobSatisfaction] <= 2)` |
| % Low Job Satisfaction | 04 Satisfaction | `0.0%` | `DIVIDE([Low Job Satisfaction], [Total Employees])` |
| Avg Driver Score | 04 Satisfaction | `0.00` | `AVERAGE('Engagement Drivers'[Score])` |
| OverTime Attrition Rate | 05 Attrition drivers | `0.0%` | `CALCULATE([Attrition Rate], HR[OverTime] = "Yes")` |
| Non-OverTime Attrition Rate | 05 Attrition drivers | `0.0%` | `CALCULATE([Attrition Rate], HR[OverTime] = "No")` |

`_Measures` also contains one hidden `Placeholder` column so the table has a valid structure. Implicit measures are disabled on the model.
