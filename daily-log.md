# Excel Daily Learning Log

### Day 1 — November 16, 2026
* **What I did:**
 Created the `excel-learning-journey` repository, added `.gitignore` for Excel temporary files, and set up `README.md` and `daily-log.md`.

* **What confused me:**
 How `git clone` connects an online GitHub repository to a local folder in VS Code.

### Day 2 — November 17, 2026
* **What I did:** Learned basic Excel interface fundamentals and practiced my first 10 keyboard shortcuts. Created `cheatsheets/shortcuts.md` to document them.

* **What confused me:** Remembering the difference between `Ctrl + Arrow` (moving) and `Ctrl + Shift + Arrow` (selecting).


### Day 3 — November 18, 2026
* **What I did:** Practiced basic data entry, Autofill for Employee IDs and names, and extra data entry shortcut tips.

* **What confused me:** Nothing major today, though I paused before the currency and date formatting section to keep my focus sharp.

### Day 4 — November 19, 2026
* **What I did:** Completed the full basic data entry and formatting module—practiced currency and `DD-MM-YYYY` date formatting, borders, basic formulas, and advanced conditional formatting rules.

* **What confused me:** Writing custom formula rules inside Conditional Formatting (locking columns with `$`). Also forgot to save my practice `.xlsx` file after practicing!

* **Next step:** Recreate and save the formatting & conditional formatting `.xlsx` workbook inside a new `01-basics` folder as a quick revision.

### Day 5 — November 20, 2026
* **What I did:** Built and saved `formatting-and-formulas-practice.xlsx.` with student records, conditional formatting rules, dates, basic summary formulas (`SUM`, `AVERAGE`, `COUNT`), and `COUNTIF` counts. Added a visual preview screenshot (`01-basics/formatting-and-formulas-practice.png`) so visitors can view the sheet directly on GitHub.

* **What confused me:** `COUNTIF` initially didn't match values stored as text, so I used the **Text to Columns** data tool to clean and convert the column properly.

 ### Day 6 (Project Milestone) — November 21, 2026
* **What I did:** Built and completed my first Excel mini-project (`projects/messy-customer-list-cleanup/`), transforming a raw customer list with extra spaces, mixed text cases, and duplicates into a clean, formatted directory.
* **What confused me:** Keeping track of intermediate helper columns while moving from raw text to deduplicated final rows.
* **Next step:** Write a Week 1 review in `daily-log.md` and share my first mini-project on LinkedIn.

## Day 7 - 22 Nov 2026
- **Learned:** SUMIF and COUNTIF (range, criteria, sum_range)
- **Built:** Monthly Expense Tracker (project 2), with 30 made-up expenses, totals per category, and red highlights for anything above ₹500
- **Mistakes:** my Study total was wrong (1720 instead of 2204), and a circular reference in A3 turned a date into 00-01-1900
- **How I fixed it:** I compared my category totals with the grand total, then cleared the formula that pointed at its own cell
- **Takeaway:** always check that the parts add up to the whole.


### Day 8 — November 23, 2026
* **What I did:** Learned IF, IFS, AND, OR and SORT, FILTER, TAKE from my course. Completed 2 practice exams (Introduction and Data Entry.**100/100** in Data Entry and **60/100** in Excel Introduction).

* **What confused me:** Remembering the syntax order when combining `AND` / `OR` inside `IF` statements.

* **What I learned:** [one real thing, like how IFS checks conditions in order]

* **Next step:** Build the practice file for these functions.

### Days 9–10 — November 24–25, 2026
* **What I did:** Family festival, so I took a break from practice.

* **Next step:** Practise IF, IFS, AND, OR and SORT, FILTER, TAKE after the hackathon.

### December 2, 2026 — Project Milestone: Student Result Analyzer
* **What I did:** Built and completed my third Excel project (`projects/student-result-analyzer/`), combining data cleaning (`TRIM`, `PROPER`, `Remove Duplicates`), logical evaluation (`IF` + `AND`, `IFS`, `IF` + `OR`), conditional formatting, summary aggregations (`COUNTIF`, `SUMIF`), and dynamic array lists (`SORT`, `FILTER`, `TAKE`).
* **What confused me:** Making sure formulas were converted via `Paste Special > Values` before removing duplicates so rows stayed aligned, and getting the column index numbers right inside `SORT` and `TAKE`.

### December 3, 2026
* **What I did:**  Revision day — documented quick-reference syntax notes for `SORT`, `FILTER`, and `TAKE` in my cheatsheet after completing the Student Result Analyzer project.
* **Next step:** Start practicing lookup functions (`VLOOKUP` and `XLOOKUP`) in a new `04-lookups` folder.

## Day 8 - 5 Dec 2026
- Built: Shop Sales & Stock System (VLOOKUP, SUMIF, COUNTIF, IF/AND/RANK)
- Mistake: clean sheet columns got out of line; fixed by keeping them together

### December 9, 2026
* **What I did:** Completed 13 of 18 practice exams on my Excel course. Today's: 31 Excel Formulas exam (100/100), after finishing exams 7 to 12 on sorting, filtering, data validation, remove duplicates, text to columns, flash fill, paste special and GoTo special.

* **What I learned:** Reviewed the 31 essential Excel formulas, including how `IFERROR` catches formula errors cleanly and returns a custom message instead of `#N/A` or `#VALUE!`.

* **What confused me:** Nothing major today—scored 100/100 on the formulas exam.

* **Next step:** Practise VLOOKUP in my own file, then the last 5 course exams. Semester exams are on until January 30, so I'm keeping daily updates short.
* 
### December 10, 2026
* **What I did:** Focused on BCA semester exam preparation today; did a quick 2-minute mental review of `VLOOKUP` syntax to keep my daily streak alive.

* **What I learned:** Confirmed the four `VLOOKUP` arguments (`lookup_value`, `table_array`, `col_index_num`, `range_lookup`) before sleeping.
* **What confused me:** Nothing major today—kept it minimal due to practical and theory exam schedules.
* **Next step:** Try a quick 5-minute practice drill tomorrow if time permits between exam study blocks.
* 
### December 11, 2026
* **What I did:** Focused on BCA semester exam prep; did a 2-minute mental review of `IF` and `IFERROR` syntax to protect my daily streak.
* 
* **What I learned:** `IFERROR(value, value_if_error)` wraps around any lookup or division formula to replace ugly `#N/A` or `#DIV/0!` errors with clean text or `0`.
* 
* **What confused me:** Nothing major today—kept it short to prioritize practical and theory exam revision.
* 
* **Next step:** Take Exam 14 of 18 (or run a 5-minute `VLOOKUP` test) tomorrow between study sessions.


### December 12, 2026
* **What I did:** Built my first end-to-end Excel dashboard following Chapter 10 of my course: pivot tables, pivot charts and city slicers, laid out on one dashboard sheet.

* **What I learned:** How an Excel project flows from raw data to pivot tables, then pivot charts, then a dashboard,how a slicer filters several pivots at once.

* **What confused me:**  nothing major today

* **Next step:** Add the remaining dashboard features, then push the file with a screenshot and README.


### December 14, 2026
* **What I did:** Completed my first end-to-end Excel Pivot Dashboard practice build by recreating a reference dashboard layout from scratch—building four summary Pivot Tables, custom headers, and three Pivot Charts (bar, pie/donut, and trend line).
* **What I learned:** Learned how dashboard grid layout, chart consistency, and visual alignment turn raw Pivot Tables into a readable report.
* **What confused me:** Balancing chart themes and spacing across dark and light styles—will polish the visual styling and upload the `.xlsx` practice file once my laptop is charged.
* **Next step:** Upload the practice dashboard `.xlsx` file and screenshot into my practice folder, then keep daily updates light for BCA semester exams.
* 
### Dec 26, 2026
- Finalized the `Risk Group` chart on the HR Attrition Dashboard (42.9% attrition for lower-paid overtime vs. 11.8% for everyone else).
- Completed Stage 1 interview Q&A prep and moved the project toward a standalone repository.
- Cleaned up accidental repository setup.
- **Next:** Fix the `Practrice.xlsx` typo, format backend helper sheets (`HR_Summary` decimals and `Employee_Lookup` currency), and draft Stage 2 interview answers.
- 
