# Excel Data Analyst Interview Cheatsheet

A quick-reference guide for Data Analyst interviews focusing on **Formulas**, **Data Analysis**, and **Automation**.

---

## 1. Essential Lookup & Reference Functions

These are the **most tested** functions in interviews.

| Function | Purpose | Syntax | Key Detail |
|---|---|---|---|
| **`XLOOKUP`** | Modern replacement for VLOOKUP | `=XLOOKUP(lookup_val, lookup_arr, return_arr, [not_found], [match_mode], [search_mode])` | Search right-to-left, default exact match, no column index # needed. **Best choice.** |
| **`VLOOKUP`** | Vertical lookup | `=VLOOKUP(lookup_val, table_arr, col_index, [range_lookup])` | Only looks **right**. `FALSE/0` for exact match. Breaks if columns inserted. |
| **`INDEX`** | Return value at position | `=INDEX(array, row_num, [col_num])` | Powerful base for dynamic lookups. |
| **`MATCH`** | Return position of value | `=MATCH(lookup_val, lookup_arr, [match_type])` | Returns row/column number. `0` for exact match. |
| **`INDEX-MATCH`** | Flexible lookup | `=INDEX(return_range, MATCH(lookup_val, lookup_range, 0))` | Faster than VLOOKUP, works left/right, doesn't break on column insert. |

### `INDEX` + `MATCH` Example (Two-Way Lookup)
```excel
=INDEX(DataRange, MATCH("ProductA", ProductCol, 0), MATCH("Jan", MonthRow, 0))
```

---

## 2. Logical & Conditional Functions

| Function | Purpose | Syntax | Example |
|---|---|---|---|
| **`IF`** | Conditional logic | `=IF(logical_test, value_if_true, value_if_false)` | `=IF(A1>100, "High", "Low")` |
| **`IFS`** | Multiple conditions (Excel 365) | `=IFS(cond1, val1, cond2, val2, ...)` | Cleaner than nested IFs. |
| **`AND` / `OR`** | Logical operators | `=AND(cond1, cond2)` / `=OR(cond1, cond2)` | Used inside IF: `=IF(AND(A1>10, B1<20), "Yes", "No")` |
| **`COUNTIF`** | Count with criteria | `=COUNTIF(range, criteria)` | `=COUNTIF(A:A, ">50")` |
| **`COUNTIFS`** | Multiple criteria count | `=COUNTIFS(range1, crit1, range2, crit2)` | `=COUNTIFS(A:A, "Sales", B:B, ">1000")` |
| **`SUMIF`** | Sum with criteria | `=SUMIF(range, criteria, [sum_range])` | `=SUMIF(A:A, "Electronics", B:B)` |
| **`SUMIFS`** | Multiple criteria sum | `=SUMIFS(sum_range, range1, crit1, ...)` | `=SUMIFS(C:C, A:A, "Sales", B:B, "North")` |
| **`AVERAGEIF`** | Average with criteria | `=AVERAGEIF(range, criteria, [avg_range])` | `=AVERAGEIF(A:A, "Yes", B:B)` |

---

## 3. Text & Date Functions

| Function | Purpose | Syntax | Example |
|---|---|---|---|
| **`LEFT` / `RIGHT` / `MID`** | Extract text | `=LEFT(text, num_chars)` | `=LEFT("Excel", 2)` → "Ex" |
| **`LEN`** | Text length | `=LEN(text)` | `=LEN("Excel")` → 5 |
| **`TRIM`** | Remove extra spaces | `=TRIM(text)` | Removes leading/trailing spaces |
| **`TEXT`** | Format number as text | `=TEXT(value, format)` | `=TEXT(TODAY(), "YYYY-MM")` |
| **`DATE`** | Create date | `=YEAR(num), MONTH(num), DAY(num)` | `=DATE(2023, 1, 15)` |
| **`DATEDIF`** | Difference between dates | `=DATEDIF(start, end, unit)` | Unit: "Y" (years), "M" (months), "D" (days) |
| **`EOMONTH`** | End of month | `=EOMONTH(start_date, months)` | Next month end: `=EOMONTH(TODAY(), 1)` |
| **`YEARFRAC`** | Fractional years | `=YEARFRAC(start, end)` | Useful for age/tenure calc |

---

## 4. Data Analysis & Aggregation

| Feature | Description | Best For |
|---|---|---|
| **Pivot Tables** | Summarize large data quickly | Aggregations, grouping, cross-tabs |
| **Slicers** | Visual filters for Pivot Tables | Dashboards, user-friendly filtering |
| **Remove Duplicates** | Data Cleanup tab | Quick duplicate removal |
| **Text to Columns** | Split text into columns | Cleaning imported CSV/Excel data |
| **Flash Fill** (`Ctrl+E`) | AI-like pattern recognition | Splitting names, formatting IDs, extracting emails |
| **Conditional Formatting** | Visual highlights | Highlighting duplicates, top 10%, data bars |

### Pivot Table Tips
- **Group Dates**: Right-click date field → Group → By Months/Quarters/Years.
- **Calculated Fields**: Insert → Calculated Field (for simple metrics inside Pivot).
- **Show Values As**: Right-click value → Show Values As → % of Grand Total, % of Parent, Running Total.

---

## 5. Advanced Formulas (Interview Favorites)

### 1. Dynamic Array Functions (Excel 365/2021+)

| Function | Description | Example |
|---|---|---|
| **`UNIQUE`** | Extract unique values | `=UNIQUE(A2:A100)` |
| **`FILTER`** | Filter array based on criteria | `=FILTER(A2:C100, B2:B100="Sales")` |
| **`SORT`** | Sort array | `=SORT(A2:C100, 2, -1)` (Sort by col 2 desc) |
| **`SORTBY`** | Sort by another range | `=SORTBY(B2:B100, A2:A100)` |
| **`SEQUENCE`** | Generate number list | `=SEQUENCE(10)` → 1 to 10 |
| **`XLOOKUP`** | Modern lookup (see above) | Best for most lookups |

### 2. Error Handling
```excel
=IFERROR(VLOOKUP(A1, Sheet2!A:B, 2, FALSE), "Not Found")
=IFNA(XLOOKUP(...), "Default Value")
```

### 3. Nested IF vs. IFS vs. SWITCH
- **`IF`**: Good for 2-3 conditions.
- **`IFS`**: Cleaner for many conditions (Excel 365).
- **`SWITCH`**: Best for matching exact values to results.
  ```excel
  =SWITCH(A1, 1, "One", 2, "Two", 3, "Three", "Other")
  ```

---

## 6. Power Query in Excel (Get & Transform)

**This is the modern ETL tool in Excel.** Replaces complex macros for data cleaning.

| Task | Power Query Step |
|---|---|
| **Import Data** | Data → Get Data → From Table/Range or CSV |
| **Unpivot** | Select columns → Transform → Unpivot Columns |
| **Merge Queries** | Home → Merge Queries (Like SQL JOIN) |
| **Append Queries** | Home → Append Queries (Like SQL UNION) |
| **Clean Data** | Remove Rows, Replace Values, Split Column |
| **Load** | Home → Close & Load |

**Interview Tip:** Always mention **Power Query** when asked about "cleaning large datasets in Excel." It’s faster and more reliable than VBA or manual formulas.

---

## 7. VBA Macros (Automation)

Less common now due to Power Query/Office Scripts, but still asked.

| Concept | Description |
|---|---|
| **Record Macro** | Record steps to generate VBA code |
| **`Sub` / `End Sub`** | Basic macro structure |
| **`Range` Object** | `Range("A1").Value = "Hello"` |
| **`Cells` Object** | `Cells(1, 1).Value = "Hello"` (Row, Col) |
| **`For Loop`** | `For i = 1 To 10 ... Next i` |
| **`If` Statement** | `If Range("A1").Value > 10 Then ... End If` |
| **`Application.ScreenUpdating`** | Set to `False` for speed |

**Basic Macro Example:**
```vba
Sub HighlightHighValues()
    Dim rng As Range
    Set rng = Selection
    For Each cell In rng
        If cell.Value > 100 Then
            cell.Interior.Color = RGB(255, 0, 0)
        End If
    Next cell
End Sub
```

---

## 8. Keyboard Shortcuts (Speed Matters)

| Shortcut | Action |
|---|---|
| `Ctrl + Arrow Keys` | Jump to edge of data region |
| `Ctrl + Shift + Arrow Keys` | Select to edge of data region |
| `Ctrl + T` | Create Table (best practice for dynamic ranges) |
| `Alt + =` | AutoSum |
| `Ctrl + ;` | Insert current date |
| `Ctrl + Shift + :` | Insert current time |
| `Ctrl + 1` | Format Cells dialog |
| `Alt + E + S + V` | Paste Special → Values |
| `Ctrl + PageUp/PageDown` | Switch between sheets |

---

## 9. Common Interview Scenarios & Solutions

### 1. Remove Duplicates
- **Simple:** Data → Remove Duplicates.
- **Formula:** `=UNIQUE(A2:A100)` (Excel 365).

### 2. Count Unique Values
- **Formula:** `=COUNTA(UNIQUE(A2:A100))` (Excel 365).
- **Old Way:** `=SUMPRODUCT(1/COUNTIF(A2:A100, A2:A100))` (Array formula).

### 3. Look Up Multiple Values
- **Formula:** `=FILTER(B2:B100, A2:A100="Sales")` (Excel 365).
- **Old Way:** Helper column + VLOOKUP/INDEX-MATCH.

### 4. Extract Domain from Email
- **Formula:** `=MID(A2, FIND("@", A2)+1, LEN(A2)-FIND("@", A2))`
- **Better:** Text to Columns or Power Query.

### 5. Calculate Age
- **Formula:** `=DATEDIF(B2, TODAY(), "Y")` (Where B2 is DOB).

### 6. Sum if Cell is Not Blank
- **Formula:** `=SUMPRODUCT(--(A2:A100<>""), B2:B100)`

---

## 10. Best Practices for Interviews

| Practice | Why? |
|---|---|
| **Use Tables (`Ctrl+T`)** | Dynamic ranges, auto-expanding formulas, structured references |
| **Avoid Hardcoding** | Use cell references or named ranges instead of `"2023"` in formulas |
| **Use Power Query** | For cleaning, merging, and unstructuring data |
| **Minimize Volatile Functions** | `INDIRECT`, `OFFSET`, `TODAY`, `RAND` recalculate often → slow performance |
| **Use Named Ranges** | Makes formulas readable (`=SUMIF(Region, "North", Sales)`) |
| **Validate Data** | Data Validation for dropdowns, error checking |

---

Print this or save it. It covers **90% of Excel Data Analyst interview questions**.