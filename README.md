# Iran Government Workforce Analysis (1398–1401)

![Power BI](report/employee.pbix)
![Data](data/yearly government.xlsb)

An end-to-end Power BI project built on **real open data** from Iran's national open data portal, [data.gov.ir](https://data.gov.ir). It covers data cleaning in Power Query, a star-schema model, DAX measures, and a five-page report with transparent data-quality notes.

> **Data note:** This is real public data, not synthetic. Persian (Solar Hijri) years 1398–1401 correspond roughly to 2019–2023.

## Preview

![Overview](docs/01_overview.png)

| | |
|---|---|
| ![Provinces](docs/02_provinces.png) | ![Education](docs/03_education.png) |
| ![Gender](docs/04_gender.png) | ![Data model](docs/05_data_model.png) |

## Business questions

1. How large is Iran's government workforce, and how did it change between 1398 and 1401?
2. Where is it concentrated, and how do provinces differ?
3. Is the education level of employees rising?
4. How are women represented, and in which organizations?

## Key findings

All findings are descriptive. The data cannot show causes.

- **Headcount is roughly flat:** 2,214,462 (1398) to 2,246,397 (1401), +1.4% over three years (CAGR about 0.5%).
- **Education level is rising:** the share of employees with a master's degree or higher grew from 22.2% to 28.1% (491,607 to 630,662 people, about +28%). The increase happened within organizations rather than through a change in organizational mix, and the share rose in all 22 organizations with 5,000+ employees.
- **Concentration:** the Ministries of Education and Health employ about 62.9% of the workforce in 1401, and about 80.6% of all female employees work in these two ministries.
- **Female share excluding the Ministry of Education** rose steadily from 35.0% to 36.8%. The overall dip in 1399 is concentrated in one ministry (see data quality below).

## Data source

| | |
|---|---|
| **Dataset** | Statistical Yearbook of Government Employees (Government Employees) |
| **Portal** | [data.gov.ir](https://data.gov.ir), Iran's national open data portal |
| **Dataset page** | [paste the dataset URL here] |
| **Publisher** | [as listed on the dataset page] |
| **License / terms** | [as stated on the dataset page] |
| **Coverage** | Persian years 1398–1401 |
| **Size** | 266,497 rows × 19 columns (one `.xlsb` sheet) |

I am not the data owner or publisher. The raw file is not redistributed in this repository; see [`data/README.md`](data/README.md) for how to obtain it. The yearbook was provided as `.xlsb`; I converted it to UTF-8 CSV without changing any content before loading it into Power Query.

**Grain:** each row is the number of employees for one combination of year, province, organization, gender, education level, and employment type. The only numeric measure is `NumberOfEmployees`.

## Data quality and preparation

| Issue | Evidence | Treatment |
|---|---|---|
| Arabic vs. Persian characters | 45 province spellings for 31 provinces; organization levels 1 and 2 also split (8 to 5, 55 to 41) | Normalized all text columns before building dimensions |
| `ID` is not a key | Only a row counter within each year | Dropped |
| `EmployeeTypeCode` inconsistent | Different code schemes in 1398/1400 and 1399/1401 | Dropped the code and used the stable name |
| Organization codes incomplete | 446 (level 3) and 523 (level 4) rows without code in 1398; some organizations renamed across years | Used level 1–3 names with the level 2 code; dropped level 4 |
| Zero rows | 1,206 rows | Removed (totals unchanged) |
| Non-unique grain | About 7,263 rows share the same descriptive key with different values | Not treated as duplicates; kept |
| One missing `EducationCode` | Education name was a master's degree | Filled with the matching code |

**Anomalies flagged, not fixed** :

- Female share in the Ministry of Education: 53.8%, 45.9%, 55.0%, 55.3% (1398 to 1401), while its total headcount stayed nearly constant.
- Tehran's share of the workforce fell from 19.0% (1399) to 15.5% (1400) while the national total changed by only −1.3%, so province-level year-over-year changes are not interpreted.
- Row counts alternate between years (61,006 / 72,289 / 60,978 / 71,018), so row count is never used as headcount.
- Employment-type shares inside large ministries move abruptly and in opposite directions, so employment type is not analyzed over time.

## Data model

![Data model](docs/05_data_model.png)

| Table | Rows | Role |
|---|---|---|
| `Fact_Employees` | 265,291 | Fact table |
| `Dim_Date` | 4 | Persian year |
| `Dim_Province` | 31 | Province |
| `Dim_Organization` | 916 | Three-level hierarchy |
| `Dim_Gender` | 2 | Gender |
| `Dim_Education` | 6 | Education level |
| `Dim_EmployeeType` | 4 | Employment type |

All relationships are one-to-many with single-direction filtering. Keys are hidden from the report view, and the staging query is not loaded.

## DAX design notes

- **Weighted ratios:** all shares use `DIVIDE(SUM, SUM)`, never an average of percentages.
- **Solar Hijri time logic:** built-in functions such as `SAMEPERIODLASTYEAR` give wrong results on Persian years (in a simulation they returned two years for 1399 and nothing for 1400), so year-over-year logic uses an explicit `PersianYear − 1` offset.
- **`KEEPFILTERS`** keeps numerators and denominators aligned when a dimension is used on a chart axis.
- All measures live in a dedicated `_Measures` table.

Key measures: `Total Employees`, `Total Employees PY`, `YoY Change`, `YoY %`, `CAGR`, `Share of Total %`, `Cumulative Share %`, `Province Rank`, `Female Share %`, `Master+ Share %`, `Official Share %`, `Education Mix %`.

## Report pages

1. **Overview:** headcount, year-over-year change, CAGR, top organizations and provinces
2. **Provinces:** a province scorecard with a drill-in profile of each province
3. **Education:** education mix over time and where it changed
4. **Gender:** female share, concentration across ministries, and the 1399 anomaly
5. **Data Model:** the star schema and modeling principles

## Limitations

- Only four annual data points, so long-term or seasonal trends cannot be inferred.
- The exact definition of "number of employees" (year-end or average) is not stated; summing across years is meaningless.
- Province is the recorded location and may not match where employees actually work.
- No causal claims: the dataset cannot explain why anything changed.
- Organizations with no employees do not appear in the data; a missing row is not a zero.
- No population data, so per-capita figures are not possible.

## Validation

Total employees per year were cross-checked between the source file (Python and pandas) and the Power BI model.

| Year | Total employees |
|---|---|
| 1398 | 2,214,462 |
| 1399 | 2,245,623 |
| 1400 | 2,216,913 |
| 1401 | 2,246,397 |

## Tools

Power BI Desktop, Power Query (M), DAX, and Python (pandas) for validation.

## How to explore

To rebuild from scratch, download the dataset from data.gov.ir, convert it to UTF-8 CSV, and follow the steps in the data quality table above.

## Author

[Amin Afzali] · [www.linkedin.com/in/amin-afzali]

Feedback is welcome.

## License

Code and documentation: MIT. Data: see the terms on the original dataset page. 