# Week 2: Analyse with Formulas — Tamil Nadu District Rainfall (2018–2019)

**Program:** Data Analytics Winter Internship (Yuva Intern)  
**Intern:** Rishiraj Roy  
**Tools Used:** Microsoft Excel / Google Sheets  

---

## Project Overview
This project builds on Week 1's cleaned **Tamil Nadu District Rainfall (June 2018 – May 2019)** dataset (32 districts) by applying **12 spreadsheet formulas**, **2 dynamic pivot summary tables**, and **visual analytics** to uncover statistical trends, regional disparities, and actionable drought-mitigation insights.

---

## Key Formulas Applied (12 Functions)
| # | Formula | Metric Description | Result |
| :--- | :--- | :--- | :---: |
| 1 | `SUM` | Combined Total Actual Rainfall (32 districts) | 22,360.9 mm |
| 2 | `AVERAGE` | Average Annual Actual Rainfall per district | 698.8 mm |
| 3 | `MEDIAN` | Median Annual Actual Rainfall (skewness check) | 637.2 mm |
| 4 | `STDEV` | Sample Standard Deviation of Annual Actual Rainfall | 247.0 mm |
| 5 | `MAX` | Highest Annual Actual Rainfall recorded (The Nilgiris) | 1,516.7 mm |
| 6 | `MIN` | Lowest Annual Actual Rainfall recorded (Karur) | 350.5 mm |
| 7 | `COUNTIF` | Districts meeting/exceeding Normal (Surplus) | 3 |
| 8 | `COUNTIF` | Districts in Severe Deficit (≤ -30%) | 19 |
| 9 | `SUMIF` | Total Actual Rainfall (NE Monsoon Dominant) | 12,760.9 mm |
| 10 | `AVERAGEIF` | Average Actual Rainfall (Severe Deficit) | 571.6 mm |
| 11 | `VLOOKUP` | Lookup Total Actual Rainfall for Chennai | 749.8 mm |
| 12 | `CORREL` | Pearson Correlation (Total Actual vs. Normal) | 0.676 |

*(Nested `IF` statements were also used in `Cleaned_Data` to classify `Rainfall_Status` and `Dominant_Monsoon`, alongside `INDEX/MATCH` lookups for wettest/driest districts.)*

---

## Deep Statistical Insights & Pivot Table Findings
- **Right-Skewed Distribution & High Variability:** The statewide mean (**698.8 mm**) exceeds the median (**637.2 mm**) by **+61.6 mm**, with a standard deviation of **247.0 mm** (Coefficient of Variation = **35.3%**). Wet Western Ghats districts (The Nilgiris, Kanniyakumari, Coimbatore) pull the state average upward, masking how dry the typical district was.
- **Pivot Table 1 — Rainfall Performance by Status (Answers Q2 & Q5):**
  - **Surplus (≥ Normal):** 3 districts (Coimbatore, Theni, Tirunelveli) | Avg Actual: **971.0 mm** | Avg Variance: **+30.4%**
  - **Moderate Deficit (0% to -30%):** 10 districts | Avg Actual: **858.8 mm** | Avg Variance: **-21.5%**
  - **Severe Deficit (≤ -30%):** 19 districts (59.4% of state) | Avg Actual: **571.6 mm** | Avg Variance: **-38.6%**
- **Pivot Table 2 — Seasonal Dominance (Answers Q3):**
  - **North East Monsoon Dominant:** 19 districts | NE Monsoon Sum: **7,930.0 mm** | Avg Annual Total: **671.6 mm**
  - **South West Monsoon Dominant:** 13 districts | SW Monsoon Sum: **5,088.1 mm** | Avg Annual Total: **738.5 mm**
- **Extremes & Dry-Season Anomalies (Answers Q1 & Q4):**
  - **Wettest vs. Driest:** The Nilgiris (**1,516.7 mm**) vs. Karur (**350.5 mm**) — a **1,166.2 mm (4.3×)** gap.
  - **Worst Shortfalls:** Tiruchirappalli had the steepest percentage deficit (**-53.2%**), while Chennai had the largest absolute deficit (**-574.4 mm**).
  - **Zero-Rain Anomalies:** 6 districts recorded **0.0 mm** in Winter (Jan–Feb 2019), and Chennai recorded **0.0 mm** in Hot Weather (Mar–May 2019).

---

## Actionable Recommendations
1. **Prioritize Drought Mitigation in Red-Zone Districts:** Target groundwater recharge and micro-irrigation toward Tiruchirappalli (`-53.2%`), Dharmapuri (`-51.8%`), Karur (`-46.5%`), Perambalur (`-43.6%`), and Chennai (`-43.4%` / `-574.4 mm`).
2. **Strengthen Urban Water Resilience:** Expand rainwater harvesting and inter-basin storage buffers for Chennai and coastal NE-Monsoon hubs ahead of weak monsoon years.
3. **Leverage Western Surplus Basins:** Optimize catchment capture in surplus districts—Coimbatore (`+352.2 mm`), Theni (`+182.5 mm`), and Tirunelveli (`+123.8 mm`)—to stabilize neighboring dry belts.

---

## Repository Contents
| File | Description |
| :--- | :--- |
| `Week2_Rainfall_Analysis_Formulas_v2.xlsx` | 4-tab Excel workbook (`Cleaned_Data`, `Formula_Analysis`, `Pivot_Tables_Summary`, `Visual_Dashboard`) |
| `Week2_Analyse_with_Formulas_Report_v2.docx` | Full Week 2 submission report with 12-formula analysis, 2 pivot tables, 3 contextualized charts, and recommendations |

---

## Links
- **Dataset Source:** [data.gov.in — Rainfall by Districts : SHB 2020](https://www.data.gov.in/resource/rainfall-districts-shb-2020)
- **Week 2 Google Sheet:** [View Week 2 Analysis Sheet](#paste-your-google-sheets-link-here)
