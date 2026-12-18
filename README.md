# Data Analysis – Excel Functions Practice and Tests

A practice and test workbook covering the main Excel lookup, text, counting and logic functions. File: `data_analysis_file-questions_fixed.xlsx` (the corrected version of `data_analysis_file-questions.xlsx`).

## What is inside

18 sheets in four groups.

| Group | Sheets | Skills practised |
|-------|--------|------------------|
| Functions and text | `Functions Exercises 1`, `Text Functions 1`, `Text Function Exercises 1`, `Text Function Exercises 2` | SUMIF, AVERAGEIF(S), SUMIFS, INDEX, UNIQUE, advanced filter, LEFT, RIGHT, MID, FIND, TRIM, CONCATENATE |
| Lookups | `Vlookup Exercises 1`, `Vlookup Exercises 2` | VLOOKUP with exact match (3 players, then 365 players matched to 32 teams) |
| Numbered questions | `Question1`, `Question3`, `Question4`, `Question5`, `Question7`, `Question8`, `Question10` | Totals and counts, MAX/MIN/LARGE/SMALL, COUNTIF by pin code, SUMIF revenue, PROPER names, 12 x 12 multiplication table, AND/OR grade logic |
| Tests | `Test1` to `Test5` | Text splitting, sales per customer, minimum-sales lookup, pin code lookup, voter lookup |

## Errors fixed

16 fixes in total. The main ones:

- **Missing flags:** `Functions Exercises 1!K4:K23` was missing formulas; three items that should be flagged showed nothing.
- **Wrong FIND:** `Text Functions 1!D38` searched for "i" instead of "l".
- **Unrounded average:** `Question1!G11` now rounds to a whole number as the question asks (82), and the above/below/equal criteria point to it.
- **Broken count:** `Question4!E11` used a two-cell range as criteria, which fails in Microsoft 365.
- **Incomplete table:** `Question8` right-hand multiplication table was missing 44 cells.
- **Hard-coded criteria:** `Question10` rows 15 to 38 had 80 and 75 typed into the formulas; they now use the criteria cells. The average criterion is now `>=90`, as the question says.
- **Zip code space:** `Test1` zip code had a leading space, and the stray formula in the last sheet row (1,048,576) is removed.
- **Approximate VLOOKUP:** `Test5!M11` now uses exact match.
- **Broken external link:** a link and a defined name pointing to a file on another computer are removed.

The full list with cell references is in `Project_Report.docx`.

## Key results

| Question | Answer |
|----------|--------|
| Division 2 inventory, average price, average cost | 332, 17.99, 6.00 |
| Question 1 total, average, above, below, equal | 2,038; 82; 10, 12, 3 |
| Question 3 max, min, 2nd highest, 3rd smallest | 992, 40, 806, 431 |
| Question 5 revenue for pin code 560001 | 732 |
| Question 10 Grade I true and Grade III false | 2 students |
| Test 2 sales per customer gap | 179 |
| Test 3 lowest-selling game | MLB 14-1P-80 |

## How to use

1. Open the file in Excel. It recalculates when opened, so values may take a second to appear.
2. `UNIQUE` (Functions Exercises 1) and `XLOOKUP` (Test2, Test3, Test4, Test5) need **Excel 2021 or Microsoft 365**. Older versions show `#NAME?` in those cells.
3. Change an input (for example the pin code in `Question5!H11`) and the answer cell updates.

## Known notes

- `Text Functions 1!D40` shows `#VALUE!` on purpose. It demonstrates what `FIND` returns when the text is not found.
- The distinct-combinations list asked for in `Functions Exercises 1` Question 1 is missing. Only the three separate lists exist.
- `Test3` part (b) has a heading but no question.
- `Vlookup Exercises 2` says 375 players; the data has 365.

## Files

| File | Purpose |
|------|---------|
| `data_analysis_file-questions_fixed.xlsx` | The corrected workbook |
| `Project_Report.docx` | Full project report |
| `README.md` | This file |
