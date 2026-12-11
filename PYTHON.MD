# Python Data Analyst Interview Cheatsheet

A quick-reference guide for Data Analyst interviews focusing on **Core Python**, **Pandas**, **NumPy**, and **Data Visualization**.

---

## 1. Core Python Essentials

### Data Structures

| Structure | Mutable? | Ordered? | Duplicates? | Syntax | Use Case |
|---|---|---|---|---|---|
| **List** | Yes | Yes | Yes | `[1, 2, 3]` | Ordered collections, sequences |
| **Tuple** | No | Yes | Yes | `(1, 2, 3)` | Immutable data, dictionary keys |
| **Set** | Yes | No | No | `{1, 2, 3}` | Unique values, math operations |
| **Dict** | Yes | Yes (3.7+) | Keys Unique | `{'a': 1}` | Key-value pairs, fast lookups |

### Key Operations

```python
# List Comprehension (Fast, Pythonic)
squares = [x**2 for x in range(10) if x % 2 == 0]

# Dictionary Comprehension
upper_keys = {k.upper(): v for k, v in my_dict.items()}

# Unpacking
a, b, c = [1, 2, 3]
first, *rest = [1, 2, 3, 4]  # first=1, rest=[2,3,4]

# Enumerate (Index + Value)
for i, val in enumerate(my_list):
    print(i, val)

# Zip (Combine lists)
names = ['Alice', 'Bob']
ages = [25, 30]
for name, age in zip(names, ages):
    print(name, age)
```

### Useful Built-ins

| Function | Description | Example |
|---|---|---|
| `len()` | Length | `len([1,2,3])` → `3` |
| `sorted()` | Sorted iterable | `sorted([3,1,2])` → `[1,2,3]` |
| `enumerate()` | Index + Value | `list(enumerate(['a','b']))` |
| `zip()` | Pair elements | `list(zip([1,2],['a','b']))` |
| `map()` | Apply function | `list(map(str, [1,2]))` |
| `filter()` | Filter elements | `list(filter(lambda x: x>2, [1,2,3]))` |
| `lambda` | Anonymous function | `lambda x: x*2` |
| `any()` | If any True | `any([False, True])` → `True` |
| `all()` | If all True | `all([True, True])` → `True` |

---

## 2. NumPy (Numerical Computing)

### Array Creation

```python
import numpy as np

# Create arrays
arr = np.array([1, 2, 3])
zeros = np.zeros((3, 3))
ones = np.ones((2, 4))
range_arr = np.arange(0, 10, 2)  # 0, 2, 4, 6, 8
linspace = np.linspace(0, 1, 5)  # 5 evenly spaced between 0 and 1
rand = np.random.rand(3, 3)      # Random 0-1
```

### Array Operations

```python
# Math (Element-wise)
a + b, a - b, a * b, a / b
a ** 2, np.sqrt(a), np.sin(a)

# Reshaping
arr.reshape(2, 3)  # Must have same total elements

# Slicing
arr[1:4], arr[:3], arr[-1]

# Filtering (Boolean Indexing)
arr[arr > 5]

# Aggregations
np.mean(arr), np.sum(arr), np.std(arr), np.min(arr), np.max(arr)

# Dot Product
np.dot(a, b)
```

---

## 3. Pandas (Data Manipulation) – **Most Important**

### DataFrame Creation

```python
import pandas as pd

# From dict
df = pd.DataFrame({'Name': ['Alice', 'Bob'], 'Age': [25, 30]})

# From CSV/Excel
df = pd.read_csv('file.csv')
df = pd.read_excel('file.xlsx')

# To CSV/Excel
df.to_csv('output.csv', index=False)
```

### Inspection

```python
df.head()           # First 5 rows
df.tail()           # Last 5 rows
df.info()           # Column types, non-null counts
df.describe()       # Stats for numeric cols
df.shape            # (rows, cols)
df.columns          # Column names
df.dtypes           # Data types
df.isnull().sum()   # Missing values per column
```

### Selection & Filtering

```python
# Select column
df['col_name']

# Select multiple columns
df[['col1', 'col2']]

# Select rows by index
df.iloc[0]          # First row by position
df.loc['label']     # First row by label

# Filter rows
df[df['Age'] > 25]
df[(df['Age'] > 25) & (df['City'] == 'NYC')]

# Filter with isin
df[df['City'].isin(['NYC', 'LA'])]

# Filter with string methods
df[df['Name'].str.contains('A', case=False)]
```

### Data Cleaning

```python
# Drop missing values
df.dropna()
df.dropna(subset=['col'])

# Fill missing values
df.fillna(0)
df.fillna({'Age': df['Age'].mean(), 'City': 'Unknown'})

# Drop duplicates
df.drop_duplicates()
df.drop_duplicates(subset=['col'])

# Rename columns
df.rename(columns={'old': 'new'})

# Change data type
df['Age'] = df['Age'].astype(int)

# Apply function
df['NewCol'] = df['Age'].apply(lambda x: x*2)
```

### Group By & Aggregation

```python
# Basic groupby
df.groupby('Department')['Salary'].mean()
df.groupby('Department')['Salary'].agg(['mean', 'sum', 'count'])

# Multiple aggregations
df.groupby('Department').agg({
    'Salary': ['mean', 'max'],
    'Bonus': 'sum'
})

# Pivot Table
pd.pivot_table(df, values='Sales', index='Region', columns='Product', aggfunc='sum')
```

### Merging & Joining

```python
# Merge (like SQL JOIN)
pd.merge(df1, df2, on='key', how='inner')  # inner, left, right, outer

# Append (deprecated, use concat)
pd.concat([df1, df2], ignore_index=True)

# Join by index
df1.join(df2, on='key', how='left')
```

### Sorting

```python
df.sort_values('Salary', ascending=False)
df.sort_values(['Department', 'Salary'], ascending=[True, False])
```

---

## 4. Data Visualization (Matplotlib & Seaborn)

### Matplotlib Basics

```python
import matplotlib.pyplot as plt

plt.figure(figsize=(10, 6))
plt.plot(x, y, label='Line')
plt.bar(x, y, label='Bar')
plt.scatter(x, y, label='Scatter')
plt.title('Title')
plt.xlabel('X Axis')
plt.ylabel('Y Axis')
plt.legend()
plt.show()
```

### Seaborn (Statistical Visualization)

```python
import seaborn as sns

# Heatmap (Correlation)
sns.heatmap(df.corr(), annot=True)

# Distribution
sns.histplot(df['Salary'], kde=True)
sns.boxplot(data=df, x='Department', y='Salary')

# Relationship
sns.scatterplot(data=df, x='Experience', y='Salary')
sns.regplot(data=df, x='Experience', y='Salary')

# Categorical
sns.barplot(data=df, x='Department', y='Salary', estimator='mean')
sns.countplot(data=df, x='Status')

# Pairplot (Multiple variables)
sns.pairplot(df[numerical_cols])
```

---

## 5. Common Interview Scenarios & Solutions

### 1. Handle Missing Values

```python
# Option 1: Drop
df.dropna(subset=['Age'], inplace=True)

# Option 2: Fill with Mean/Median/Mode
df['Age'].fillna(df['Age'].median(), inplace=True)

# Option 3: Forward/Backward Fill (Time Series)
df['Value'].fillna(method='ffill', inplace=True)
```

### 2. Create New Columns

```python
# Conditional column
df['Category'] = np.where(df['Sales'] > 1000, 'High', 'Low')

# Extract part of string
df['Year'] = pd.to_datetime(df['Date']).dt.year

# Encode categorical
df['Gender_Encoded'] = df['Gender'].map({'Male': 0, 'Female': 1})
# Or use One-Hot Encoding
df = pd.get_dummies(df, columns=['City'], drop_first=True)
```

### 3. Find Duplicates

```python
# Identify duplicates
duplicates = df[df.duplicated(subset=['Email'], keep=False)]

# Remove duplicates
df = df.drop_duplicates(subset=['Email'], keep='first')
```

### 4. Calculate Growth Rate

```python
# Month-over-Month Growth
df['Growth'] = df['Sales'].pct_change() * 100

# Year-over-Year Growth
df['YoY'] = df.groupby('Product')['Sales'].transform(lambda x: x.pct_change(periods=12))
```

### 5. Rolling Window Calculations

```python
# 7-Day Moving Average
df['RollingAvg'] = df['Sales'].rolling(window=7).mean()

# Cumulative Sum
df['CumulativeSales'] = df['Sales'].cumsum()
```

### 6. Pivot Data

```python
# From long to wide
pivoted = df.pivot_table(index='Date', columns='Product', values='Sales', aggfunc='sum')

# From wide to long (Unpivot)
melted = df.melt(id_vars=['Date'], value_vars=['ProductA', 'ProductB'],
                 var_name='Product', value_name='Sales')
```

---

## 6. Pandas vs. SQL Comparison

| SQL Concept | Pandas Equivalent |
|---|---|
| `SELECT col1, col2` | `df[['col1', 'col2']]` |
| `WHERE col > 10` | `df[df['col'] > 10]` |
| `GROUP BY col` | `df.groupby('col')` |
| `ORDER BY col` | `df.sort_values('col')` |
| `JOIN` | `pd.merge()` |
| `UNION ALL` | `pd.concat()` |
| `LIMIT n` | `df.head(n)` |
| `COUNT(*)` | `len(df)` |
| `IS NULL` | `df.isnull()` |

---

## 7. Performance Tips

| Tip | Why? |
|---|---|
| **Use Vectorization** | `df['A'] + df['B']` is faster than `apply()` |
| **Avoid `iterrows()`** | Use `apply()` or vectorized operations instead |
| **Use `category` dtype** | For columns with few unique string values |
| **Use `query()`** | Faster filtering for large DataFrames |
| **Chain methods** | `df.dropna().groupby().mean()` for readability |
| **Use `inplace=False`** | Returns new DataFrame (better for debugging) |

---

## 8. Common Interview Questions

**Q: Difference between `loc` and `iloc`?**
- `loc`: Label-based selection. `df.loc[row_label, col_label]`
- `iloc`: Integer-position-based selection. `df.iloc[row_index, col_index]`

**Q: Difference between `merge()` and `concat()`?**
- `merge()`: SQL-style join (horizontal merge on keys).
- `concat()`: Stack DataFrames (vertical append or horizontal side-by-side).

**Q: How do you handle outliers?**
- Identify using IQR (`Q3 - Q1`), Boxplots, or Z-Score.
- Remove, cap (winsorize), or transform (log).

**Q: What is the difference between `map()`, `apply()`, and `applymap()`?**
- `map()`: Series only (element-wise).
- `apply()`: Series or DataFrame (row/column-wise or element-wise).
- `applymap()`: DataFrame only (element-wise).

**Q: How do you create a correlation matrix?**
```python
df.corr()  # Pearson correlation by default
sns.heatmap(df.corr(), annot=True)
```

---

Print this or save it. It covers **90% of Python Data Analyst interview questions**.