# SQL Interview Cheatsheet (Oracle SQL)

A quick-reference guide for Data Analyst interviews.

---

## 1. String Functions

| Function | Description | Example |
|---|---|---|
| `CONCAT(a, b)` | Concatenate strings | `CONCAT(ename, ' - ', job)` |
| `||` | Concatenate (shorter) | `ename || ' - ' || job` |
| `UPPER(s)` | Uppercase | `UPPER('oracle')` → `'ORACLE'` |
| `LOWER(s)` | Lowercase | `LOWER('ORACLE')` → `'oracle'` |
| `INITCAP(s)` | Title Case | `INITCAP('oracle')` → `'Oracle'` |
| `LENGTH(s)` | String length | `LENGTH('abc')` → `3` |
| `SUBSTR(s, n, m)` | Substring (1-indexed) | `SUBSTR('Oracle', 1, 3)` → `'Ora'` |
| `INSTR(s, t)` | Position of substring | `INSTR('Oracle', 'c')` → `5` |
| `TRIM(s)` | Remove spaces | `TRIM(' abc ')` → `'abc'` |
| `REPLACE(s, f, r)` | Replace | `REPLACE('Oracle', 'c', 'k')` → `'Orakle'` |
| `LPAD(s, n, c)` | Left pad | `LPAD('1', 5, '0')` → `'00001'` |
| `RPAD(s, n, c)` | Right pad | `RPAD('1', 5, '0')` → `'10000'` |

---

## 2. Date Functions

| Function | Description | Example |
|---|---|---|
| `SYSDATE` | Current date & time | `SELECT SYSDATE FROM dual;` |
| `ADD_MONTHS(d, n)` | Add months | `ADD_MONTHS(hiredate, 6)` |
| `MONTHS_BETWEEN(d1, d2)` | Months between dates | `MONTHS_BETWEEN(SYSDATE, hiredate)` |
| `NEXT_DAY(d, day)` | Next occurrence | `NEXT_DAY(SYSDATE, 'MONDAY')` |
| `LAST_DAY(d)` | Last day of month | `LAST_DAY(hiredate)` |
| `TRUNC(d, fmt)` | Truncate date | `TRUNC(hiredate, 'MM')` → 1st of month |
| `EXTRACT(part FROM d)` | Extract part | `EXTRACT(YEAR FROM hiredate)` |
| `TO_DATE(s, fmt)` | String to date | `TO_DATE('01-JAN-2020', 'DD-MON-YYYY')` |
| `TO_CHAR(d, fmt)` | Date to string | `TO_CHAR(hiredate, 'YYYY-MM')` |
| `ROUND(d)` | Round date | `ROUND(hiredate, 'MONTH')` |

**Common Date Formats:**
- `YYYY` → 2020
- `MM` → 01–12
- `MON` → JAN, FEB
- `DD` → 01–31
- `HH24:MI:SS` → 24-hour time

---

## 3. Number Functions

| Function | Description | Example |
|---|---|---|
| `ROUND(n, decimals)` | Round | `ROUND(123.456, 1)` → `123.5` |
| `TRUNC(n, decimals)` | Truncate | `TRUNC(123.456, 1)` → `123.4` |
| `MOD(n, m)` | Modulo | `MOD(10, 3)` → `1` |
| `ABS(n)` | Absolute value | `ABS(-5)` → `5` |
| `CEIL(n)` | Ceiling | `CEIL(3.2)` → `4` |
| `FLOOR(n)` | Floor | `FLOOR(3.8)` → `3` |
| `POWER(n, p)` | Exponent | `POWER(2, 3)` → `8` |
| `SQRT(n)` | Square root | `SQRT(16)` → `4` |

---

## 4. Conditional Functions

| Function | Description | Example |
|---|---|---|
| `NVL(col, val)` | Replace NULL | `NVL(commission, 0)` |
| `NVL2(col, v1, v2)` | If not null→v1, else→v2 | `NVL2(comm, 'Yes', 'No')` |
| `COALESCE(a, b, c)` | First non-NULL | `COALESCE(comm, bonus, 0)` |
| `DECODE(col, v1, r1, v2, r2, default)` | Switch-case | `DECODE(deptno, 10, 'A', 20, 'B', 'C')` |
| `CASE WHEN` | SQL-standard switch | `CASE WHEN sal > 5000 THEN 'High' ELSE 'Low' END` |

---

## 5. Aggregate Functions

| Function | Description | Example |
|---|---|---|
| `COUNT(*)` | Total rows | `SELECT COUNT(*) FROM emp;` |
| `COUNT(col)` | Non-NULL values | `SELECT COUNT(comm) FROM emp;` |
| `SUM(col)` | Sum | `SELECT SUM(sal) FROM emp;` |
| `AVG(col)` | Average | `SELECT AVG(sal) FROM emp;` |
| `MIN(col)` | Minimum | `SELECT MIN(sal) FROM emp;` |
| `MAX(col)` | Maximum | `SELECT MAX(sal) FROM emp;` |

---

## 6. Window Functions

| Function | Syntax | Purpose |
|---|---|---|
| `ROW_NUMBER()` | `ROW_NUMBER() OVER (ORDER BY col)` | Unique sequential number |
| `RANK()` | `RANK() OVER (ORDER BY col)` | Rank with gaps for ties |
| `DENSE_RANK()` | `DENSE_RANK() OVER (ORDER BY col)` | Rank without gaps for ties |
| `LAG(col, n)` | `LAG(sal, 1) OVER (ORDER BY col)` | Value from n rows before |
| `LEAD(col, n)` | `LEAD(sal, 1) OVER (ORDER BY col)` | Value from n rows after |
| `SUM() OVER` | `SUM(sal) OVER (PARTITION BY dept ORDER BY hiredate)` | Running/cumulative sum |
| `AVG() OVER` | `AVG(sal) OVER (PARTITION BY dept)` | Moving/group average |
| `MIN/MAX() OVER` | `MIN(sal) OVER (PARTITION BY dept)` | Group min/max per row |

**Key Syntax:**
```sql
FUNCTION() OVER (
    PARTITION BY grouping_column  -- optional: groups
    ORDER BY sorting_column       -- optional: order within group
)
```

---

## 7. Common Query Patterns

### Top N per Group
```sql
SELECT * FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY sal DESC) AS rn
    FROM emp
) WHERE rn <= 3;
```

### Nth Highest Salary
```sql
SELECT DISTINCT sal FROM (
    SELECT sal, DENSE_RANK() OVER (ORDER BY sal DESC) AS rnk FROM emp
) WHERE rnk = 3;
```

### Employee + Manager Name
```sql
SELECT e.ename AS emp, m.ename AS mgr
FROM emp e LEFT JOIN emp m ON e.mgr = m.empno;
```

### Department with Highest Avg Salary
```sql
SELECT dept_id FROM emp
GROUP BY dept_id
HAVING AVG(sal) = (
    SELECT MAX(avg_sal) FROM (
        SELECT AVG(sal) AS avg_sal FROM emp GROUP BY dept_id
    )
);
```

### Duplicate Records
```sql
SELECT emp_id, COUNT(*)
FROM emp
GROUP BY emp_id
HAVING COUNT(*) > 1;
```

### Remove Duplicates
```sql
DELETE FROM emp a
WHERE ROWID > (
    SELECT MIN(ROWID) FROM emp b
    WHERE a.emp_id = b.emp_id
);
```

### Running Total
```sql
SELECT sal, SUM(sal) OVER (ORDER BY emp_id) AS running_total FROM emp;
```

### Month-over-Month Growth
```sql
SELECT month, sales,
       (sales - LAG(sales) OVER (ORDER BY month)) / LAG(sales) OVER (ORDER BY month) * 100 AS growth_pct
FROM monthly_sales;
```

---

## 8. Join Types

| Type | Description | Syntax |
|---|---|---|
| **INNER JOIN** | Matching rows only | `A JOIN B ON ...` |
| **LEFT JOIN** | All from A, match from B | `A LEFT JOIN B ON ...` |
| **RIGHT JOIN** | All from B, match from A | `A RIGHT JOIN B ON ...` |
| **FULL OUTER JOIN** | All from both | `A FULL OUTER JOIN B ON ...` |
| **CROSS JOIN** | Cartesian product | `A CROSS JOIN B` |
| **Self Join** | Table joined to itself | `A JOIN A ON ...` |

---

## 9. Set Operators

| Operator | Description | Rules |
|---|---|---|
| `UNION` | All rows, remove duplicates | Same columns, compatible types |
| `UNION ALL` | All rows, keep duplicates | Faster than UNION |
| `INTERSECT` | Rows in both queries | Same columns |
| `MINUS` | Rows in A but not B | Oracle-specific |

```sql
SELECT dept_id FROM emp
MINUS
SELECT dept_id FROM dept;
-- Departments in emp but not in dept table
```

---

## 10. Constraints & Keys

| Keyword | Description | Example |
|---|---|---|
| `NOT NULL` | Column must have value | `emp_id NUMBER NOT NULL` |
| `UNIQUE` | No duplicate values | `email VARCHAR2(50) UNIQUE` |
| `PRIMARY KEY` | Unique + Not Null | `emp_id NUMBER PRIMARY KEY` |
| `FOREIGN KEY` | References another table | `dept_id NUMBER REFERENCES dept(dept_id)` |
| `CHECK` | Condition must be true | `sal NUMBER CHECK (sal > 0)` |
| `DEFAULT` | Default value | `status VARCHAR2(10) DEFAULT 'ACTIVE'` |

---

## 11. Indexes

```sql
-- Create
CREATE INDEX idx_emp_ename ON emp(ename);

-- Drop
DROP INDEX idx_emp_ename;

-- When to use:
-- - Frequently searched columns (WHERE clause)
-- - JOIN columns
-- - ORDER BY columns
-- Avoid on:
-- - Small tables
-- - Columns with many NULLs
-- - Columns updated frequently
```

---

## 12. Common Interview Tips

| Scenario | Best Approach |
|---|---|
| Nth highest salary | `DENSE_RANK()` |
| Top N per group | `ROW_NUMBER() + PARTITION BY` |
| Running total | `SUM() OVER (ORDER BY ...)` |
| Month-over-month | `LAG()` |
| Employee/Manager | Self `LEFT JOIN` |
| Department summary with details | `AVG() OVER (PARTITION BY ...)` |
| Delete duplicates | `ROWID` or `CTE + ROW_NUMBER()` |
| Pivot rows to columns | `DECODE/CASE` with `MAX` or `PIVOT` |
| Handle NULLs | `NVL()`, `NVL2()`, `COALESCE()` |

---

## 13. Execution Order (Mental Model)

```
1. FROM / JOIN          → Which tables?
2. WHERE                → Filter rows (before grouping)
3. GROUP BY             → Group rows
4. HAVING               → Filter groups (after grouping)
5. SELECT               → Pick columns, compute expressions
6. WINDOW FUNCTIONS     → Calculate on result of above
7. DISTINCT             → Remove duplicates
8. UNION / INTERSECT    → Combine result sets
9. ORDER BY             → Sort final result
10. FETCH FIRST / ROWNUM → Limit rows
```

> **Remember:** `WHERE` filters rows **before** `GROUP BY`. `HAVING` filters **after** `GROUP BY`. You can't use `WHERE` on aggregate results.

---

Print this or save it — it covers **90% of Data Analyst SQL interview questions**.