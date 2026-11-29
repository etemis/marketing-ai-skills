---
name: "business-records-report"
description: "Analyse hand-kept business spreadsheets (customers, registrations, orders, leads, staff schedules) for any business, and report counts by category, period and person without the usual counting errors."
---

# Business records report

Counts customers, sales, registrations, leads or workload from a business's working spreadsheets. Hand-kept files are messy; each step below prevents a specific wrong number.

## Inputs

- The workbooks: attached to the message, or copies in the project. When both exist, the attached file is newer; use it.
- The question: the period (week, month, year-on-year) and the split (product, category, staff member, channel).
- If it is unclear what one row represents or which sheets belong together, ask once before counting.

## Step 1. Load the original files in code

- Open the spreadsheet file itself. Never count from a text preview or extract: previews are often cut off after a fixed number of rows.
- Work on a copy. Never edit their files.
- Print every sheet's name and dimensions before using it.

## Step 2. Map the workbook

For each sheet, write down:

- What one row is (a customer, an order, an enquiry, a time slot).
- Whether it is data or a summary. Dashboards, legends and pivot sheets are not data.
- Which sheets together make the full set (for example active + finished, open + closed).
- The header row and the columns you need: name, category, date, owner or staff member, status, amount.
- Traps: headers spelt differently between sheets; an extra column that shifts positions; the same record repeated in extra column blocks to the right; merged or grid layouts (timetables).

Select columns by header name after stripping spaces, lower-casing and removing accents. Never by position.

## Step 3. Clean

- Dates: spreadsheet serial numbers convert from origin 1899-12-30. Some cells hold dates typed as text. Parse with coercion, then count and report the rows that failed. Report dates far outside the file's range as outliers; do not silently drop them.
- Phone numbers, postcodes and IDs stored as numbers lose leading zeros. Treat them as text.
- Categories: build an ordered list of rules from the values actually in the file. Test more specific patterns first, and check for one category name hiding inside another. When the main category field is blank, fall back to the next most specific field.
- Print the raw value to category table and the count left unmapped.

## Step 4. Count

- State the unit. Default: rows (transactions or registrations). One person appearing twice is two.
- If they ask for people or companies, de-duplicate on normalised name plus one more field (phone, email or ID), and say so.
- State the file's cut-off: the latest date found. Mark the current week or month as partial.
- Period comparisons: compare the same calendar span, and for a partial period say how many days are in.
- Amounts: keep currencies separate; never add different currencies together.
- Workload from a timetable grid: filled slots multiplied by slot length.
- Results from ads or campaigns: compare only within the same goal, as cost per result.

## Step 5. Cross-check

- Rows per category add up to the total.
- Parts add up to the whole (active + finished = all).
- Where the file has its own summary sheet, compare and explain any difference.

## Step 6. Report

- First line: source file, sheets used, cut-off date, unit, whether de-duplicated.
- Then a table, then at most 5 takeaways, each with a number.
- Then `Not included`: rows with unreadable dates, blank categories, and anything the data cannot show.
- Aggregates only. No names, phone numbers, emails, addresses or birth dates, unless they explicitly ask for a contact list.
- If a figure differs from one reported earlier, say why: newer file, de-duplication, category fix.

## Checklist - every line must pass

- Counted from the original file, not a preview.
- Columns selected by header name.
- Data sheets separated from summary sheets; repeated column blocks excluded.
- Category mapping and unmapped count shown.
- Unit, de-duplication and cut-off date stated; partial periods marked.
- Totals re-add.
- No personal data in the output.