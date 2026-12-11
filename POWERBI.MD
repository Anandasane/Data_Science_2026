# Power BI Interview Cheatsheet

A quick-reference guide for Data Analyst interviews focusing on **Power BI Desktop**, **DAX**, and **Power Query (M)**.

---

## 1. Power Query (M Language) Essentials

Used for **data transformation** before loading into the model.

| Task | M Function / Step | Example |
|---|---|---|
| **Remove Columns** | `Table.RemoveColumns` | `Table.RemoveColumns(Source, {"Col1"})` |
| **Rename Columns** | `Table.RenameColumns` | `Table.RenameColumns(Source, {{"Old", "New"}})` |
| **Change Type** | `Table.TransformColumnTypes` | `Table.TransformColumnTypes(Source, {{"Date", type date}})` |
| **Split Column** | `SplitColumn` | Split "First Last" into two columns |
| **Pivot Column** | `Pivot` | Turn rows into columns (e.g., Months as columns) |
| **Unpivot Column** | `Unpivot` | Turn columns into rows (e.g., Jan, Feb → Month/Value) |
| **Merge Queries** | `Table.Join` | Like SQL `JOIN` (Inner, Left, Full, etc.) |
| **Append Queries** | `Table.Combine` | Like SQL `UNION ALL` |
| **Group By** | `Table.Group` | Aggregations (Sum, Count, Average) |
| **Add Custom Column** | `Table.AddColumn` | Add logic: `if [Sales] > 100 then "High" else "Low"` |
| **Replace Values** | `Table.ReplaceValue` | Replace NULLs with 0, or text substitutions |
| **Trim/Clean Text** | `Text.Trim`, `Text.Clean` | Remove extra spaces and non-printable chars |

**Key Concept:** Power Query is **ETL** (Extract, Transform, Load). It runs once (or refreshes) and stores the transformed data.

---

## 2. DAX (Data Analysis Expressions) Basics

Used for **calculations** on the loaded data model.

### Core Syntax
```dax
MeasureName = CALCULATE(
    Expression,       -- e.g., SUM(Sales[Amount])
    Filter1,          -- e.g., Sales[Year] = 2023
    Filter2           -- e.g., Products[Category] = "Electronics"
)
```

### Essential Functions

| Category | Function | Description | Example |
|---|---|---|---|
| **Aggregation** | `SUM`, `AVERAGE`, `COUNT`, `DISTINCTCOUNT`, `MIN`, `MAX` | Basic math | `SUM(Sales[Amount])` |
| **Counting** | `COUNTROWS(Table)` | Count rows | `COUNTROWS(Sales)` |
| **Counting** | `COUNT(Table[Col])` | Count non-blanks | `COUNT(Sales[Email])` |
| **Counting** | `DISTINCTCOUNT(Table[Col])` | Unique values | `DISTINCTCOUNT(Sales[CustomerID])` |
| **Filtering** | `CALCULATE(expr, filters...)` | **Most important function**. Modifies filter context. | `CALCULATE(SUM(Sales), Sales[Year]=2023)` |
| **Filtering** | `FILTER(Table, condition)` | Returns a table | `FILTER(Products, Products[Price]>100)` |
| **Filtering** | `ALL(Table/Column)` | Removes filters | `ALL(Sales)` |
| **Filtering** | `ALLEXCEPT(Table, col)` | Removes all filters except specified | `ALLEXCEPT(Sales, Sales[Year])` |
| **Time Intelligence** | `TOTALYTD(expr, date)` | Year-to-date | `TOTALYTD(SUM(Sales), Dates[Date])` |
| **Time Intelligence** | `SAMEPERIODLASTYEAR(date)` | Compare to last year | `CALCULATE(SUM(Sales), SAMEPERIODLASTYEAR(Dates[Date]))` |
| **Time Intelligence** | `DATEADD(date, n, unit)` | Shift dates | `DATEADD(Dates[Date], -1, MONTH)` |
| **Logical** | `IF(condition, true, false)` | Standard logic | `IF([Sales]>1000, "High", "Low")` |
| **Logical** | `SWITCH(expression, val1, res1, ..., default)` | Multi-way if | `SWITCH([Status], "A", "Active", "I", "Inactive", "Unknown")` |
| **Text** | `CONCATENATEX(Table, col, delimiter)` | Join text with delimiter | `CONCATENATEX(Products, [Name], ", ")` |
| **Logical** | `ISBLANK(value)` | Check for NULL | `ISBLANK([Sales])` |
| **Logical** | `COALESCE(val1, val2...)` | First non-blank | `COALESCE([Bonus], 0)` |

---

## 3. Key DAX Concepts

### Filter Context vs. Row Context

| Concept | Description | Where it exists |
|---|---|---|
| **Row Context** | "Current row" awareness | Calculated Columns, Iterators (`SUMX`, `FILTER`) |
| **Filter Context** | Active filters from slicers, visuals, pages | Measures in visuals |
| **Transition** | `CALCULATE` converts Row Context to Filter Context | Only in `CALCULATE` |

### Variables (`VAR` / `RETURN`)
Always use variables for readability and performance.

```dax
Total Sales YTD = 
VAR CurrentDate = MAX(Dates[Date])
VAR YearStart = DATE(YEAR(CurrentDate), 1, 1)
RETURN
    CALCULATE(
        SUM(Sales[Amount]),
        Dates[Date] >= YearStart,
        Dates[Date] <= CurrentDate
    )
```

---

## 4. Data Modeling Best Practices

| Concept | Description | Interview Tip |
|---|---|---|
| **Star Schema** | Fact tables (transactions) + Dimension tables (attributes) | **Always** use Star Schema. Avoid Snowflake if possible. |
| **Fact Table** | Numeric metrics, foreign keys, granular rows | `Sales`, `Orders`, `Inventory` |
| **Dimension Table** | Descriptive attributes, primary key | `Customers`, `Products`, `Dates` |
| **Many-to-Many** | Two tables linked by a bridge table | Common in role-playing dimensions or many-to-many relationships |
| **One-to-Many** | Standard relationship direction | Dimension (1) → Fact (Many) |
| **Date Table** | Separate table with continuous dates | **Required** for Time Intelligence functions |
| **Active/Inactive Relationship** | Multiple relationships between same tables | Use `USERELATIONSHIP()` to activate inactive ones |

### Date Table Requirements
- Must have **unique, continuous dates**.
- Must be marked as a **Date Table** in Power BI.
- Columns: `Date`, `Year`, `Month`, `Quarter`, `DayOfWeek`, etc.

---

## 5. Common Interview Scenarios & Solutions

### 1. Year-over-Year (YoY) Growth
```dax
Sales LY = 
CALCULATE(
    SUM(Sales[Amount]),
    SAMEPERIODLASTYEAR('Dates'[Date])
)

YoY Growth % = 
DIVIDE(
    [Total Sales] - [Sales LY],
    [Sales LY]
)
```

### 2. Running Total (Cumulative)
```dax
Cumulative Sales = 
CALCULATE(
    SUM(Sales[Amount]),
    FILTER(
        ALL(Dates),
        Dates[Date] <= MAX(Dates[Date])
    )
)
```

### 3. Top N Products (Dynamic)
```dax
Top N Products = 
VAR TopN = 10
RETURN
CALCULATE(
    SUM(Sales[Amount]),
    TOPN(TopN, ALL(Products[ProductName]), [Total Sales])
)
```

### 4. Handling Blank Values
```dax
Sales with Default = 
IF(ISBLANK([Total Sales]), 0, [Total Sales])
```

### 5. Distinct Count of Customers
```dax
Unique Customers = 
DISTINCTCOUNT(Sales[CustomerID])
```

### 6. Weighted Average
```dax
Weighted Avg Price = 
DIVIDE(
    SUMX(Sales, Sales[Quantity] * Sales[Price]),
    SUM(Sales[Quantity])
)
```

### 7. Dynamic Measure (What-If Parameter)
1. Create a **What-If Parameter** (e.g., Discount %).
2. Use it in a measure:
```dax
Sales with Discount = 
SUM(Sales[Amount]) * (1 - [Discount Value])
```

---

## 6. Power BI Service (Cloud) Concepts

| Feature | Description |
|---|---|
| **Workspace** | Collection of reports, datasets, dashboards |
| **App** | Packaged workspace for end-users |
| **Gateway** | Connects Power BI to on-premise data sources |
| **Refresh** | Pulls new data from source |
| **Row-Level Security (RLS)** | Restrict data access by user role |
| **DirectQuery** | Query source live (no import) |
| **Import Mode** | Data loaded into Power BI memory (faster) |
| **Composite Models** | Combine Import and DirectQuery in one dataset |
| **Deployment Pipelines** | Dev → Test → Prod workflow |

---

## 7. Performance Optimization Tips

| Tip | Why? |
|---|---|
| **Use Star Schema** | Simpler relationships = faster performance |
| **Minimize Calculated Columns** | They consume RAM; use Measures instead |
| **Use Variables in DAX** | Improves readability and sometimes performance |
| **Avoid `ALL()` on Large Tables** | `ALL(Columns)` is better than `ALL(Table)` |
| **Use DirectQuery only when necessary** | Import mode is much faster for most cases |
| **Remove Unused Columns/Tables** | Reduces file size and memory usage |
| **Use `SUMX` sparingly** | Iterators are slower than `SUM()` |
| **Enable Aggregations** | For large datasets, aggregate data first |

---

## 8. Common DAX Mistakes

| Mistake | Correction |
|---|---|
| Using `SUM()` on a text column | Convert column to numeric first |
| Using `CALCULATE` without filter context change | Use `SUM()` if no filter needed |
| Ignoring filter context in measures | Always test measures with slicers |
| Creating calculated columns for filtering | Use measures or filter pane instead |
| Not marking Date Table | Time intelligence functions fail |
| Using `BLANK()` instead of `0` | Decide based on business logic |

---

## 9. Visuals & Reporting Best Practices

| Visual | Best Used For |
|---|---|
| **Line Chart** | Trends over time |
| **Bar/Column Chart** | Comparisons across categories |
| **Card** | Single key metric (KPI) |
| **Matrix** | Hierarchical data with aggregations |
| **Map** | Geographical data |
| **Slicer** | Filtering (Date, Category, etc.) |
| **Tooltip** | Hover details |
| **Drill-through** | Detailed view of a specific item |
| **Bookmarks** | Navigation, custom buttons |

---

## 10. Interview Questions Quick Answers

**Q: Difference between Calculated Column and Measure?**
- **Calculated Column:** Computed at refresh, stored in memory, row-level, used for filtering/slicing.
- **Measure:** Computed at query time, dynamic, context-sensitive, used for aggregation.

**Q: What is the difference between `SUM()` and `SUMX()`?**
- `SUM()`: Aggregates a column.
- `SUMX()`: Iterator. Goes row-by-row, computes an expression, then sums.

**Q: What is `USERELATIONSHIP()`?**
- Activates an inactive relationship between two tables in a `CALCULATE` statement (e.g., for Ship Date vs. Order Date).

**Q: How do you handle Many-to-Many relationships?**
- Use a **bridge table** or **bi-directional filtering** (use with caution).

**Q: What is RLS (Row-Level Security)?**
- Restricts data access for given users. Filters rows based on user identity (e.g., `Region` = `UserRegion`).

---

Print this or save it. It covers **90% of Power BI Data Analyst interview questions**.