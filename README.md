# Excel Functions Practice – Data Analysis Exercises

## Objective
Practise the Excel functions used every day by a data analyst: aggregation, conditional counting and summing, text cleaning, lookups and logical tests. The workbook has **18 sheets** of exercises and tests, each solved with formulas.

## Workbook Overview
| Topic | Sheets | Functions used |
|---|---|---|
| Aggregation and conditional functions | Functions Exercises 1, Question1, Question3 | SUM, AVERAGE, COUNT, COUNTIF, SUMIF, AVERAGEIFS, MAX, MIN, LARGE, SMALL, IF, AND, INDEX |
| Text functions | Text Functions 1, Text Function Exercises 1 and 2, Question7, Test1 | LEFT, RIGHT, MID, FIND, LEN, CONCATENATE, CONCAT, `&`, PROPER |
| Lookup functions | Vlookup Exercises 1 and 2, Test3, Test4, Test5 | VLOOKUP, XLOOKUP |
| Counting and summing by key | Question4, Question5 | COUNTIF, SUMIF (pin code count and revenue) |
| Cell references | Question8 | Mixed references (`$D11`, `E$10`) to build a multiplication table |
| Logical tests | Question10 | OR, AND, IF, COUNTIFS, AVERAGEIFS |
| Test questions | Test1 – Test5 | Mixed (text, lookup, ranking, conditions) |

## Selected Results
| Sheet | Task | Result |
|---|---|---|
| Question1 | Total / average score (25 people) | 2,038 / 81.52 |
| Question1 | People above / below / equal to average (82) | 10 / 12 / 3 |
| Question3 | Max Value1, 2nd highest Value4, 3rd smallest Value2 | 992, 806, 431 |
| Question5 | Revenue for pin code 560001 | 732 |
| Functions Exercises 1 | Average cost where inventory > 100 | 8.73 |
| Test2 | Sales-per-customer gap (highest vs lowest) | 179 |
| Test2 | Second highest net sales | sultan (2,277) |

## Review Notes (corrections to make before publishing)
The formulas below give wrong or incomplete answers. Correct answers are shown, verified by recalculating the data separately.

| Sheet | Issue | Correct answer |
|---|---|---|
| Functions Exercises 1, Q2 | Formulas sum / average the whole table, not Division 2 | Inventory **332**, avg reg price **17.99**, avg cost **6.00** |
| Functions Exercises 1, Q5 | `AVERAGEIFS` used, but the question asks for a sum (290.75 is the average) | Sum of inventory = **2,326** |
| Text Function Exercises 1, G9 | Formula points to rows 21–22 instead of row 9 | Use the same row references as G10 |
| Text Function Exercises 1, G10:G22 | Missing space, so output reads "electionwith" | Add a space before "with" |
| Question10, Grade III (H15:H38) | Logic is inverted (TRUE when English = 72) and values are text; the count in M15 / L25 shows 0 | Grade III = `E<>72`; count of Grade I TRUE and Grade III FALSE = **2** |
| Test2, Q3 | Shows a count (3) instead of TRUE / FALSE | `=COUNTIF(G6:G19,">800")=5` gives **FALSE** |
| Test3 | `VLOOKUP` without exact match returns "3P" for MLB 14 | Party type is **1P**; final answer: **MLB 14-1P-80** |

Tip: always use exact match (`FALSE` or `0`) in `VLOOKUP`, or use `XLOOKUP`.

## Files
- `data_analysis_file-questions.xlsx` – workbook with all exercises
- `Project_Report.pdf` – project report
- `README.md` – this file

## Author
Avani Vyas – [GitHub](https://github.com/AvaniVyasSurat)
