# HR Analytics Dashboard

An Excel dashboard built on IBM's HR employee attrition dataset. It answers a small set of questions about who leaves and where attrition concentrates, using pivot tables, slicers and charts that all read from one data sheet.

![Workbook](https://img.shields.io/badge/Excel-pivot%20tables%20%7C%20slicers%20%7C%20charts-217346)

## What's in this repository

| File | What it is |
| --- | --- |
| `HR_Analytics_Dashboard.xlsx` | The workbook: data, pivot tables, slicers, charts and KPI cards |
| `README.md` | This file |

## The dataset

The source is **IBM HR Analytics Employee Attrition & Performance**, published on Kaggle: <https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset>

- 1,470 rows, one per employee
- 44 columns: attrition flag, department, job role, age, gender, education, education field, marital status, business travel, overtime, monthly income, distance from home, tenure columns, satisfaction and performance ratings, and so on
- IBM created the dataset for analytics practice, so the rows are fictional rather than real employees

The `Data` sheet in this copy has **41 columns**. Three columns were removed from the original file before publishing:

- two junk header columns literally named `-2` and `0`, which held no information
- `CF_attrition counts`, a duplicate of the helper column `CF_attrition count` sitting next to it

Nothing else was changed. Every one of the remaining 61,470 values matches the original file.

## What the workbook contains

**KPI cards (`kpi` sheet).** Headcount, attrition count, average age, current employees and attrition rate. The cells are `GETPIVOTDATA` formulas pointing at the pivot table underneath them, so they follow whatever the slicers are set to.

**Eight pivot tables.**

| Sheet | Pivot |
| --- | --- |
| `kpi` | overall totals: count of employees, sum of attrition count, average age |
| `JOB SATISFACTION` | average job satisfaction rating |
| `Sheet3` | headcount by gender |
| `EDUCATION BY ATT` | attrition by education level |
| `MARITAL STATUSS` | headcount by marital status |
| `Attrition by job` | attrition by job role |
| `DEPARTMENT WISE ATTRITION` | attrition by department |
| `ATTRITION BY AGE GROUP` | attrition by age band |

**Five slicers** wired to the pivot cache, so a selection filters the dashboard as a whole.

**Twelve charts**, mostly pivot charts bound to the pivots above, laid out on the analysis sheets and on the `Background 2` canvas.

**Helper columns.** `CF_age band`, `CF_attrition count` and `CF_attrition rate` are precomputed in the data: age band from age, a 1/0 attrition flag, and an attrition rate. The pivots sum and average those columns rather than calculating anything at pivot level.

## Questions the dashboard answers

- What is the overall attrition rate, and how many employees are currently active?
- Which departments and which job roles lose the most people?
- Which age band has the highest attrition?
- Does attrition differ by gender, marital status or education level?
- How satisfied is the workforce, and does satisfaction line up with the departments that lose people?
- What does the average employee profile look like (age, tenure, income, role) once the slicers are applied?

## How to open and use it

1. Open `HR_Analytics_Dashboard.xlsx` in **Excel 2016 or later** (desktop, Windows or Mac). Slicers and pivot charts do not render in Google Sheets or LibreOffice.
2. If Excel shows a yellow bar, click **Enable Editing**.
3. Start on the `kpi` sheet. The cards there summarise the filtered population.
4. Click any slicer value to filter every pivot and chart on the dashboard. Use the funnel icon in the slicer header to clear the selection.
5. The `Data` sheet is the source. Pivot tables live on the analysis sheets. After editing the data, right-click a pivot and choose **Refresh** to recalculate.

## Limitations

- **Static snapshot.** There is no Power Query, no external connection and no refresh schedule. The workbook holds one copy of the data. If the `Data` sheet changes, the pivots and the KPI cells have to be refreshed by hand.
- **The KPI cards are saved with a slicer selection applied.** The file opens showing 926 of 1,470 employees and 123 leavers, not the full population. Clear the slicers to see all 1,470 rows and 237 leavers (16.1%). The filter state is not a data error, but it is easy to misread.
- **Descriptive, not predictive.** Attrition rate here is a ratio calculated from history. Nothing in this workbook forecasts who will leave next.
- **The data is fictional.** IBM published it for practice. Findings describe this file, not any real company.
- **One dimension at a time.** Each pivot answers a single question. There is no significance testing, no cohort retention curve and no multivariate model.

## What I would do next

- Move the source into Power Query so the data sheet cleans itself and the pivots refresh when the file opens, instead of being a hand-maintained copy.
- Add the two views the data already supports but the dashboard does not show: attrition by years at company, and monthly income against attrition.
- Replace the `CF_age band` helper column with a calculated field in the pivot cache, so the banding is defined once rather than copied into 1,470 rows.
- Fit a logistic regression on the same columns and compare its feature ranking with the pivot findings. If tenure and overtime come out on top in both, that is worth saying out loud.
- Rebuild it in Power BI for scheduled refresh and shareable filters, keeping this workbook as the reference for the numbers.
- Add a data dictionary sheet, so anyone opening the file knows what each of the 41 columns means and which ones are derived.
