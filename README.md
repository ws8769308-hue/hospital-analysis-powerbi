# Hospital Analysis (Power BI)

A training project: a one-page Power BI dashboard analysing a hospital visit log. The data is practice data supplied with the exercise. It is not real patient data and not affiliated with any hospital.

![Dashboard](dashboard_screenshot.jpg)

## Data
403 visits. The log ends partway through December, so the last month is shorter than the others.

| Column | Meaning |
|---|---|
| Visit ID | Unique visit number |
| Check in Date | Date of the visit |
| Risk Category | High (critical) or Low (normal) |
| Outcome | Live (survived) or Die (deceased) |

## What is in the report
- KPI cards: patient (total), High, Low, Die, Live
- Slicers: Outcome (Die/Live), Month tiles, Reset filter button
- Area line chart: Risk Category by Month
- Waterfall: Outcome by Month (monthly total, change in Die, change in Live)
- Donut: Risk Category. Pie: Outcome
- 100% stacked column: Percent Risk Category by Month

## Questions answered
| # | Question | Answer |
|---|---|---|
| 1 | Total cases | 403 |
| 2 | Total deaths | 69 |
| 3 | Death rate / survival rate | 17.1% / 82.9% |
| 4 | Critical vs normal cases | 182 vs 221 (45.2% / 54.8%, ratio 0.82) |
| 5 | Monthly deaths as % of visits | 5.0% (Dec) to 29.0% (Aug), see `data/aggregates/monthly.csv` |
| 6 | Monthly change in deaths | e.g. Aug +5, Dec -4 |
| 7 | Monthly % change in deaths | e.g. Aug +125%, Dec -80% |
| 8 | Cumulative deaths by month | 8 in Jan, 69 by Dec |
| 9 | Are critical deaths higher than normal? | Yes: 39 vs 30. Death rate 21.4% (critical) vs 13.6% (normal) |

| Month | Visits | Deaths | Deaths % of visits | Change | Change % | Cumulative |
|---|---|---|---|---|---|---|
| Jan | 62 | 8 | 12.9% | - | - | 8 |
| Feb | 46 | 9 | 19.6% | +1 | +12.5% | 17 |
| Mar | 31 | 6 | 19.4% | -3 | -33.3% | 23 |
| Apr | 30 | 5 | 16.7% | -1 | -16.7% | 28 |
| May | 31 | 5 | 16.1% | 0 | 0% | 33 |
| Jun | 30 | 6 | 20.0% | +1 | +20% | 39 |
| Jul | 31 | 4 | 12.9% | -2 | -33.3% | 43 |
| Aug | 31 | 9 | 29.0% | +5 | +125% | 52 |
| Sep | 30 | 6 | 20.0% | -3 | -33.3% | 58 |
| Oct | 31 | 5 | 16.1% | -1 | -16.7% | 63 |
| Nov | 30 | 5 | 16.7% | 0 | 0% | 68 |
| Dec* | 20 | 1 | 5.0% | -4 | -80% | 69 |

*The log ends partway through December.

## Checks done on the data
- 403 unique Visit IDs, no duplicates, no blanks.
- Report totals match a recomputation from the raw rows with Python.

## Limitations
- Small sample (403 rows). Monthly death counts are 1 to 9, so percent changes swing a lot (for example +125% is 4 to 9 deaths). Treat month-to-month changes as noise, not a trend.
- The last month is partial, and January has about twice the visits of other months.
- Only 4 columns: no age, diagnosis or treatment, so the analysis cannot explain why deaths differ.
- Critical cases die more often (21.4% vs 13.6%), but risk category is assigned by the hospital, so this says nothing about care quality.

## Interactive demo
The demo video (see the v1.0 release) is a recreation of the dashboard built with Python from the full dataset. Each slicer click recomputes the numbers from the real rows. It is not a recording of Power BI.

The video has a Quran recitation as audio, taken from a third-party TikTok clip (@alfurqansa) supplied by the author. The reciter and rights holder are not identified, and the author makes no claim of ownership or licence over it. It will be removed on request.

## Files
- `Hospital_Analysis.pbix` (release v1.0): the Power BI report
- `Hospital.xlsx` (release v1.0): the source data with the 9 exercise questions
- `data/aggregates/`: CSV summaries (monthly, by risk, monthly by risk)
- Demo video (release v1.0)
