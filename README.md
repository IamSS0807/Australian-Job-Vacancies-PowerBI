# Australian-Job-Vacancies-PowerBI
Built a 4-page interactive Power BI dashboard analysing Australian job vacancies (ABS 6354.0) from 2009–2026. Used Power Query for data cleaning and unpivoting, DAX for dynamic QoQ/YoY analysis, and visualisations to identify hiring trends, industry demand and cooling sectors.
# Australian Job Vacancies Analysis (Power BI)
An end-to-end Business Intelligence project analysing quarterly job vacancy trends across 18 Australian industries using official **Australian Bureau of Statistics (ABS)** time-series data (6354.0 — Job Vacancies, Australia, through August 2026).

## Business Questions
1. Which Australian industries currently have the highest and lowest job vacancies?
2. How has national and industry-level hiring demand evolved from 2009 to 2026?
3. Which sectors are expanding or contracting quarter-over-quarter (QoQ) and year-over-year (YoY), and what does this mean for job seekers?

## Dashboard Architecture (4 Pages)
1. **Job Market Overview:** Executive KPI cards (Total Vacancies, Highest & Lowest Demand Industries), a Year slicer, and a multi-year quarterly trend line (2009–2026).
2. **Industry Comparison:** Ranked horizontal bar chart of all 18 industries, market-share treemap, and a detailed scorecard comparing current volume with QoQ and YoY growth rates.
3. **Historical Trends:** Interactive industry filter paired with side-by-side QoQ % and YoY % growth/contraction bar charts.
4. **Business Insights:** Executive summary takeaways and a quadrant scatter plot mapping current vacancy volume against annual percentage growth.

## Data Cleaning & Modeling (Power Query & DAX)
* **Power Query ETL:** Extracted the `Data1` time-series worksheet, stripped 9 rows of ABS series metadata, removed 19 statistical standard-error columns and the aggregate total column to prevent double-counting, and unpivoted the 18 industry columns into a normalized schema (Date, Industry, Vacancies (000)).
* **Core DAX Measures:**
  * Latest Vacancies: Isolates the most recent quarterly observation using LASTDATE.
  * QoQ % Change & YoY % Change: Calculates quarter-over-quarter and year-over-year percentage shifts using MAX and EDATE.

## Key Findings (August 2026)
* **Total Market Demand:** **321.4k** active job vacancies nationwide.
* **Highest Demand:** **Health Care & Social Assistance** (54.8k), **Accommodation & Food Services** (33.7k), and **Construction** (30.2k).
* **Strongest Growth:** **Mining** (+27.9% YoY) and **Retail Trade** (+24.6% QoQ, +12.5% YoY).
* **Steepest Contractions:** **Education & Training** (-21.8% YoY), **Rental, Hiring & Real Estate** (-18.9% YoY), and **Information Media & Telecommunications** (-18.4% YoY).

## Files in This Repository
* `Australian_Job_Vacancies_Analysis.pbix` — Complete Power BI Desktop report and data model.
* `Australian_Job_Vacancies_Dashboard.pdf` — Exported 4-page visual report.
