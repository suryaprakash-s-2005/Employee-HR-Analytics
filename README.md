# Employee Performance, Attrition & Workforce Analytics

A four-page Power BI report built on the IBM HR Analytics Employee Attrition & Performance
dataset. It covers workforce composition, performance and engagement, and the factors that
separate leavers from stayers — with a dedicated page documenting the model, the measures and
the limits of the data.

![Workforce Overview](docs/images/01-workforce-overview.png)

The report is stored as a **Power BI Project (PBIP)**: a TMDL semantic model and PBIR report
definitions in plain text, so every measure, page and visual is reviewable in Git.

## Headline numbers

| Metric | Value |
| --- | --- |
| Employees | 1,470 |
| Leavers / attrition rate | 237 / 16.1% |
| Average monthly income | $6,503 |
| Average tenure | 7.0 years |
| High performers (rated 4) | 226 (15.4%) |
| Attrition with overtime | 30.5% vs 10.4% without |
| Highest-risk role | Sales Representative, 39.8% |

## What the report answers

- **Workforce Overview** — how many people work here, and how are they distributed across
  department, job role, age band and gender?
- **Performance & Satisfaction** — how are performance ratings and the five 1-4 engagement
  scores distributed, and where is satisfaction weakest?
- **Attrition Analysis** — who leaves? Attrition by department, role, overtime, tenure,
  satisfaction level and age band.
- **About the Data** — model design, measure definitions, refresh steps and honest limitations.

### 1. Workforce Overview

![Workforce Overview](docs/images/01-workforce-overview.png)

Five KPI cards, four slicers (department, job role, overtime, gender) and four breakdowns:
employees by department (R&D 961, Sales 446, HR 63), by job role, by age band and by gender
(60% male / 40% female).

### 2. Performance & Satisfaction

![Performance & Satisfaction](docs/images/02-performance-satisfaction.png)

Performance ratings only contain the values 3 and 4 in this dataset, so the rating mix is shown
as a donut (84.6% / 15.4%) rather than a five-point distribution. The page also ranks job roles
by share of high performers and compares average job satisfaction across departments, alongside
the five engagement drivers on a shared 1-4 scale.

### 3. Attrition Analysis

![Attrition Analysis](docs/images/03-attrition-analysis.png)

The core of the report. Overtime is the sharpest split in the data (30.5% vs 10.4%), followed by
department (Sales 20.6%, HR 19.0%, R&D 13.8%) and job role. Attrition falls steadily with tenure:
34.9% in the first year, 8.1% after ten years.

### 4. About the Data

![About the Data](docs/images/04-about-the-data.png)

A reference page inside the report so the analysis can be read without opening the model.

## Data model

A compact star-style model with one fact table, one unpivoted helper table and a dedicated
measure table.

```
HR (1,470 rows, 39 columns)
 ├─ Engagement Drivers[EmployeeNumber]  *→1  HR[EmployeeNumber]
 └─ _Measures (17 explicit measures, no data)
```

- **HR** — one typed row per employee. The 35 source columns are typed in Power Query; three
  constant columns (`EmployeeCount`, `Over18`, `StandardHours`) are removed, and seven derived
  columns are added (age band, tenure band and their sort keys, leaver flag, performance label,
  job satisfaction label).
- **Engagement Drivers** — JobSatisfaction, EnvironmentSatisfaction, RelationshipSatisfaction,
  WorkLifeBalance and JobInvolvement unpivoted into `EmployeeNumber`, `Driver`, `Score`
  (7,350 rows). This is what makes the "score by driver" visual possible with a single measure.
- **_Measures** — a dedicated measure table grouped into five display folders (Core, Workforce,
  Performance, Satisfaction, Attrition drivers). Implicit measures are disabled.

All shaping and derived columns are done in Power Query (M). There are no DAX calculated
columns and no bidirectional relationships.

Full column-by-column documentation: [`docs/data-dictionary.md`](docs/data-dictionary.md).

## Measure highlights

```dax
Attrition Count = CALCULATE([Total Employees], HR[Is Leaver] = 1)

Attrition Rate = DIVIDE([Attrition Count], [Total Employees])

% High Performers = DIVIDE([High Performers], [Total Employees])

Avg Driver Score = AVERAGE('Engagement Drivers'[Score])

OverTime Attrition Rate = CALCULATE([Attrition Rate], HR[OverTime] = "Yes")
```

Rates use `DIVIDE` for safe division and carry explicit format strings. Every measure has a
description in the model, so the field list is self-documenting.

## Design system

- Fixed 1280 × 720 canvas, grouped into a 16 px grid.
- One custom theme (`HR Analytics`) layered over the Fluent 2 base theme: navy `#1F3A5F` for
  primary series, teal `#2A9D8F` for satisfaction, red `#C0392B` for attrition signals.
- Every page shares the same header, page navigation, filter row, KPI row and footer, so the
  four pages read as one product rather than four ad-hoc screens.
- A single measure per visual, sorted descending, with data labels — no legends unless the
  chart compares categories.

## Repository structure

```
.
├── data/
│   └── WA_Fn-UseC_-HR-Employee-Attrition.csv
├── docs/
│   ├── data-dictionary.md
│   └── images/                  # page screenshots used above
├── src/
│   └── Employee_HR_Analytics/
│       ├── Employee_HR_Analytics.pbip
│       ├── Employee_HR_Analytics.Report/          # PBIR pages, visuals, theme
│       └── Employee_HR_Analytics.SemanticModel/   # TMDL tables, measures, M queries
├── LICENSE
└── README.md
```

## Open and refresh

1. Open `src/Employee_HR_Analytics/Employee_HR_Analytics.pbip` in Power BI Desktop
   (PBIP support is enabled by default in current versions).
2. If the data does not load, open **Transform data → Edit parameters** and set `DataFolder`
   to the `data` folder of your clone, then **Refresh**.
3. The report uses Import mode; the CSV is read at refresh time, not at open time.

## Data source

[IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)
— 1,470 rows, 35 columns, a fictional sample published by IBM for analytics practice. No real
individual is represented. The CSV in `data/` is the unmodified source file.

## Validation

Before publishing, the project was checked rather than eyeballed:

- The TMDL model was deserialized with the Tabular Object Model to confirm it loads cleanly.
- Every PBIR `visual.json` was validated against the published Fabric JSON schemas, and every
  field reference in the report was cross-checked against the model (0 missing references).
- A geometry audit confirmed no overlapping or off-canvas visuals.
- Each headline measure was queried through ADOMD and reconciled against an independent
  pandas calculation on the raw CSV (1,470 employees, 237 leavers, 16.12%, $6,502.93, 7.01,
  36.92, 226 high performers, 15.37%, 2.73 average driver score).

## Limitations

- **No date field.** There is no hire, exit or survey date, so the report deliberately shows
  no trends, YoY or rolling averages.
- **Performance ratings are 3 and 4 only.** A five-point performance distribution cannot be
  reconstructed from this data.
- **Attrition is a single Yes/No flag.** There is no exit reason or exit date; the report shows
  associations, not causes.
- **One snapshot.** Slicers filter the current workforce; they do not reconstruct history.

## License

Code and report definitions: MIT — see [LICENSE](LICENSE). The dataset is distributed by IBM
for public analytics practice and remains subject to its original terms.
