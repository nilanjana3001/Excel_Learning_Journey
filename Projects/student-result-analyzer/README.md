# Student Result Analyzer

An automated student marks analysis workbook built in Excel that cleans raw student records, evaluates pass/fail results, assigns grades and merit flags, and generates dynamic ranking and failure lists.

## Problem It Solves
Manually grading student marksheets, checking subject-wise minimum pass criteria, and extracting top rankers or failing students is slow and error-prone. This workbook automates the entire grading, summary, and ranking pipeline from raw student data.

## Preview
[View Full-Size Screenshot](./student-result-analyzer.png)

![Student Result Analyzer Dashboard](./student-result-analyzer.png)

## Excel Functions & Features Used
* **Data Cleaning (`TRIM`, `PROPER`, Paste Values, Remove Duplicates):** Standardized messy student names and removed duplicate entries.
* **Totals & Averages (`SUM`, `AVERAGE`):** Calculated overall marks and percentage averages per student.
* **Pass/Fail Logic (`IF` + `AND`):** Assigned `"Pass"` only when all 4 subject scores are `35` or above; otherwise `"Fail"`.
* **Automated Grading (`IFS`):** Assigned letter grades from averages (`80+` = A, `60+` = B, `40+` = C, below `40` = D).
* **Merit Flag (`IF` + `OR`):** Flagged `"Yes"` if a student scored `90` or above in either Maths or Science.
* **Conditional Formatting:** Highlighted individual subject marks below `35` in red for quick visual identification.
* **Summary Metrics (`COUNTIF`, `SUMIF`):** Counted total Pass/Fail students, grade distributions, and total marks per section.
* **Dynamic Lists (`SORT`, `FILTER`, `TAKE`):** Generated a live ranked leaderboard (`SORT`), a filtered list of failing students (`FILTER`), and a Top 3 performers table (`TAKE`).

## How to Use It
1. Open [`student-result-analyzer.xlsx`](./student-result-analyzer.xlsx) in Microsoft Excel (Excel 365 / Excel 2021+ recommended for dynamic array formulas).
2. View the main cleaned student marks table on the left, summary count tables below, and live ranked/filtered lists on the right.

## What I Learned
* Combining `Paste Special > Values` before running `Remove Duplicates` prevents formula reference errors.
* Pairing logical functions (`IF`, `IFS`, `AND`, `OR`) with dynamic array formulas (`SORT`, `FILTER`, `TAKE`) turns a static marksheet into a live analytical report.

## What I'd Improve
* Separate the raw uncleaned student entries onto a dedicated `raw-data` tab and build an interactive dashboard summary tab.

All student names and marks are made up for practice.