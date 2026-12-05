# Shop Sales & Stock System

A made-up stationery shop's messy sales register, cleaned and turned into a stock and sales report in Excel.

## Screenshot
![Products sheet](products-sheet.png)

## What I did
- Cleaned 150 sales rows with TRIM and Remove Duplicates (144 left)
- VLOOKUP to pull category and price from the Products sheet, with IFERROR for wrong IDs
- SUMIF and COUNTIF for units sold, revenue and sales count per product
- IF, AND and RANK to flag products to Reorder, and Urgent ones
- Conditional formatting for low stock

## What I found
- Paper brings in about half of all revenue (₹12,010 of ₹23,005).
- Blue Ball Pen sells the most units (80), but A4 Paper Ream earns the most money (₹4,290).
- Spiral Notebook is the one urgent item: low stock and a top 5 earner.

## What I learned
- VLOOKUP needs clean IDs. One stray space gives #N/A.
- Check that the parts add up to the whole (revenue ₹23,005).
- My clean sheet got out of line with the raw sheet once, and I fixed it by keeping the three columns together.

## What I'd improve
Add a dashboard, a pivot table and charts once I learn them.
- Dashboard with totals, top 5 products, reorder list and a VLOOKUP lookup box