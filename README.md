# Week 2: Analyse with Formulas — Tamil Nadu District Rainfall (2018–2019)

**Program:** Data Analytics Winter Internship (Yuva Intern)  
**Intern:** Rishiraj Roy  
**Tools Used:** Microsoft Excel / Google Sheets  

---

## Project Overview
This project builds on Week 1's cleaned **Tamil Nadu District Rainfall (June 2018 – May 2019)** dataset (32 districts) by applying **10 spreadsheet formulas** and **2 summary pivot tables** to answer key analytical questions and uncover regional rainfall patterns.

---

## Key Formulas Applied (10 Functions)
| # | Formula | Metric Description | Result |
| :--- | :--- | :--- | :--- |
| 1 | `SUM` | Combined Total Actual Rainfall (32 districts) | 22,360.9 mm |
| 2 | `AVERAGE` | Average Annual Actual Rainfall per district | 698.8 mm |
| 3 | `MAX` | Highest Annual Actual Rainfall recorded | 1,516.7 mm |
| 4 | `MIN` | Lowest Annual Actual Rainfall recorded | 350.5 mm |
| 5 | `COUNTIF` | Districts meeting/exceeding Normal (Surplus) | 3 |
| 6 | `COUNTIF` | Districts in Severe Deficit (≤ -30%) | 19 |
| 7 | `SUMIF` | Total Actual Rainfall (NE Monsoon Dominant) | 12,760.9 mm |
| 8 | `AVERAGEIF` | Average Actual Rainfall (Severe Deficit) | 571.6 mm |
| 9 | `VLOOKUP` | Lookup Total Actual Rainfall for Chennai | 749.8 mm |
| 10 | `INDEX / MATCH` | District with Highest Annual Rainfall | The Nilgiris |

*(Nested `IF` formulas were also used in `Cleaned_Data` to classify each district's `Rainfall_Status` and `Dominant_Monsoon`.)*

---

## Summary Pivot Tables
1. **Pivot Table 1 — Rainfall Performance by Status (Answers Q2 & Q5):**
   - **Surplus (≥ Normal):** 3 districts | Avg Actual: 971.0 mm | Avg Variance: +30.4%
   - **Moderate Deficit (0% to -30%):** 10 districts | Avg Actual: 858.8 mm | Avg Variance: -21.5%
   - **Severe Deficit (≤ -30%):** 19 districts | Avg Actual: 571.6 mm | Avg Variance: -38.6%
2. **Pivot Table 2 — Seasonal Dominance (Answers Q3):**
   - **North East Monsoon Dominant:** 19 districts | NE Monsoon Sum: 7,930.0 mm | Avg Total: 671.6 mm
   - **South West Monsoon Dominant:** 13 districts | SW Monsoon Sum: 5,088.1 mm | Avg Total: 738.5 mm

---

## Key Findings (Answers to Week 1 Questions)
1. **Annual Extremes:** The Nilgiris recorded the highest rainfall (**1,516.7 mm**) while Karur recorded the lowest (**350.5 mm**)—a gap of 1,166.2 mm.
2. **Actual vs. Normal Deficit:** 19 of 32 districts faced Severe Deficit. Tiruchirappalli had the steepest percentage shortfall (**-53.2%**), while Chennai had the largest absolute shortfall (**-574.4 mm**).
3. **Seasonal Dominance:** 19 districts relied primarily on the North East Monsoon, while 13 districts depended more on the South West Monsoon and achieved a higher average annual total (738.5 mm vs. 671.6 mm).
4. **Dry-Season Anomalies:** 6 districts recorded **0.0 mm** in Winter (Jan–Feb 2019), and 1 district (Chennai) recorded **0.0 mm** in the Hot Weather season (Mar–May 2019).
5. **Statewide Benchmark:** Only **3 of 32 districts (9.4%)** met or exceeded normal rainfall. The recalculated 32-district average (**698.8 mm** actual vs. **960.0 mm** normal) matches the reported State Average exactly.

---

## Repository Contents
| File | Description |
| :--- | :--- |
| `Week2_Rainfall_Analysis_Formulas.xlsx` | 3-tab Excel workbook (`Cleaned_Data`, `Formula_Analysis`, `Pivot_Tables_Summary`) |
| `Week2_Analyse_with_Formulas_Report_Final.docx` | Full Week 2 submission report with formula snapshots, pivot tables, and answers |

---

## Links
- **Dataset Source:** [data.gov.in — Rainfall by Districts : SHB 2020](https://www.data.gov.in/resource/rainfall-districts-shb-2020)
- **Week 2 Google Sheet:** [View Analysis Sheet](#paste-your-google-sheets-link-here)
