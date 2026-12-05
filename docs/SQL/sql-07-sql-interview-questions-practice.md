# SQL Interview Questions Practice

**SQL dialect:** SQL Server is the primary dialect for this collection. Examples that use PostgreSQL-specific syntax or tooling are labeled explicitly; adapt schema names and diagnostics when using another database engine.

This supplementary collection keeps practical questions that add value beyond the canonical SQL topic series. Repeated explanations have been moved to their primary articles:

- [UNION vs UNION ALL](sql-01-fundamentals-keys-qa.md)
- [COUNT variants](sql-03-aggregates-subqueries-window-functions-qa.md)
- [LEFT JOIN filtering in ON vs WHERE](sql-02-joins-database-design-qa.md)
- [Finding the second-highest distinct salary](sql-04-coding-practice-qa.md)

---

## 1. What is the output of `SELECT 5` without a `FROM` and `WHERE` clause?

**Answer:**

```sql
SELECT 5;
```

**Output:**

| (No column name) |
|---:|
| 5 |

SQL Server allows `SELECT` statements without a `FROM` clause when selecting a constant or expression.

---


## 2. What is the output of `SELECT 'R'` without a `FROM` and `WHERE` clause?

**Answer:**

```sql
SELECT 'R';
```

**Output:**

| (No column name) |
|---|
| R |

SQL Server can return a literal value without requiring a table.

---


## 3. What is the output of `SELECT 1/0` without a `FROM` and `WHERE` clause?

**Answer:**

```sql
SELECT 1/0;
```

SQL Server returns a **divide-by-zero error**:

```text
Msg 8134, Level 16
Divide by zero error encountered.
```

---


## 4. How do you check an expensive query in a Stored Procedure?

**Answer:**

You can use:

- **Actual Execution Plan** to identify expensive operators such as scans, sorts, joins, and key lookups.
- `SET STATISTICS IO ON` to check logical and physical reads.
- `SET STATISTICS TIME ON` to check CPU time and elapsed time.
- **Query Store** to identify high-cost or frequently executed queries.
- SQL Server DMVs to investigate query execution statistics.

Example:

```sql
SET STATISTICS IO ON;
SET STATISTICS TIME ON;

EXEC dbo.YourStoredProcedure @Id = 10;

SET STATISTICS IO OFF;
SET STATISTICS TIME OFF;
```

---


## 5. What steps would you take to optimize a Stored Procedure to return results within milliseconds?

**Answer:**

1. Identify the slow query inside the stored procedure.
2. Check the **Actual Execution Plan**.
3. Check `STATISTICS IO` and `STATISTICS TIME`.
4. Identify expensive scans, joins, sorts, key lookups, and implicit conversions.
5. Verify that appropriate indexes exist.
6. Optimize `JOIN`, `WHERE`, `ORDER BY`, and `GROUP BY` conditions.
7. Return only required columns instead of using `SELECT *`.
8. Reduce unnecessary data processing and result sets.
9. Check for parameter sniffing when execution plans behave differently for different parameters.
10. Test the optimized procedure with realistic data and compare execution time, CPU usage, and logical reads.

**Important:** The performance target should depend on the query, data size, workload, and application requirements.

---


## 6. How can we pass a list of parameters to a Stored Procedure?

**Answer:**

A common approach in SQL Server is to use a **Table-Valued Parameter (TVP)**.

### Step 1: Create a table type

```sql
CREATE TYPE dbo.IdList AS TABLE
(
    Id INT
);
```

### Step 2: Use it in the Stored Procedure

```sql
CREATE PROCEDURE dbo.GetOrders
    @Ids dbo.IdList READONLY
AS
BEGIN
    SELECT *
    FROM Orders
    WHERE OrderId IN (SELECT Id FROM @Ids);
END;
```

### Step 3: Pass multiple values

```sql
DECLARE @Ids dbo.IdList;

INSERT INTO @Ids (Id)
VALUES (1), (2), (3), (4);

EXEC dbo.GetOrders @Ids = @Ids;
```

A **Table-Valued Parameter** allows multiple values to be passed to a stored procedure as a structured parameter.

Other approaches include JSON, XML, or comma-separated strings, but TVPs are generally cleaner for structured lists in SQL Server.

---


## 7. What happens with `WHERE salary = NULL`?

**Question:**

What will the following query return?

```sql
SELECT *
FROM dbo.Employees
WHERE salary = NULL;
```

**Answer:**

It returns **no rows**, even if an employee has `salary = NULL`.

In SQL, `NULL` represents an unknown or missing value. Comparisons involving `NULL` using `=` or `<>` do not evaluate to `TRUE`.

```text
NULL = NULL  → UNKNOWN
NULL = 100   → UNKNOWN
NULL <> 100  → UNKNOWN
```

The `WHERE` clause returns only rows where the condition evaluates to `TRUE`.

**Correct query:**

To find rows where `salary` is `NULL`, use:

```sql
SELECT *
FROM dbo.Employees
WHERE salary IS NULL;
```

To find rows where `salary` is not `NULL`, use:

```sql
SELECT *
FROM dbo.Employees
WHERE salary IS NOT NULL;
```

**Interview Point:**

> We cannot compare `NULL` using `=` or `<>`. We must use `IS NULL` or `IS NOT NULL` because `NULL` represents an unknown value, and comparisons involving `NULL` evaluate to `UNKNOWN`.

---


## 8. What happens when `NULL` is present in a `NOT IN` list?

### Scenario

We have an `employees` table with the following relevant data:

```text
employee_id | employee_name | department_id
------------+---------------+--------------
1           | Raj Sharma    | 1
2           | Priya Mehta   | 2
3           | Amit Verma    | 3
...
19          | Vijay More    | NULL
```

Suppose we want to find employees whose department is **not IT or HR**:

```sql
SELECT
    employee_name,
    department_id
FROM dbo.Employees
WHERE department_id NOT IN (1, 2);
```

An employee with `department_id = NULL` is **not returned** because comparisons involving `NULL` evaluate to `UNKNOWN`.

### Interview Cross-Question

Now consider:

```sql
SELECT *
FROM dbo.Employees
WHERE department_id NOT IN (1, 2, NULL);
```

Suppose an employee has:

```text
department_id = 3
```

Will that employee be returned?

**Answer: No.**

The condition is conceptually evaluated as:

```text
3 <> 1     → TRUE
3 <> 2     → TRUE
3 <> NULL  → UNKNOWN
```

Because the comparison with `NULL` produces `UNKNOWN`, the overall `NOT IN` condition does not evaluate to `TRUE`.

Therefore, **no rows are returned** when the `NOT IN` list contains `NULL`.

### Why is this dangerous?

This can cause unexpected results when `NOT IN` uses a subquery:

```sql
SELECT *
FROM dbo.Employees
WHERE department_id NOT IN
(
    SELECT department_id
    FROM dbo.Departments
);
```

If the subquery returns even one `NULL`, the `NOT IN` condition can produce unexpected results.

### Safer Alternative

When `NULL` values are possible, `NOT EXISTS` is generally safer:

```sql
SELECT e.*
FROM dbo.Employees AS e
WHERE NOT EXISTS
(
    SELECT 1
    FROM dbo.Departments AS d
    WHERE d.department_id = e.department_id
);
```

**NULL-semantics note:** The `NOT EXISTS` alternative does not automatically exclude an outer row whose `department_id` is `NULL`. Since `NULL = NULL` is not true, no matching department is found and that employee passes `NOT EXISTS`. Add `AND e.department_id IS NOT NULL` if unknown department IDs must be excluded.

### Interview Point

> **If a `NOT IN` list or subquery contains `NULL`, comparisons can evaluate to `UNKNOWN`, causing `NOT IN` to filter out otherwise nonmatching values. `NOT EXISTS` avoids that subquery-`NULL` trap, but outer `NULL` values need an explicit business-rule decision.**


## 9. How do you find employees earning more than their department average?

### Scenario

We have an `employees` table with the following relevant columns:

| employee_id | employee_name | salary | department_id |
|---:|---|---:|---:|
| 1 | Raj Sharma | 120000 | 1 |
| 5 | Sanjay Kumar | 90000 | 1 |
| 6 | Rahul Patil | 80000 | 1 |
| 7 | Sneha Joshi | 80000 | 1 |
| 8 | Vikram Rao | 70000 | 1 |
| 9 | Anjali | 70000 | 1 |
| 2 | Priya Mehta | 110000 | 2 |
| 10 | Pooja Shah | 75000 | 2 |
| 11 | Ravi Gupta | 65000 | 2 |
| 3 | Amit Verma | 120000 | 3 |
| 12 | Kiran Joshi | 85000 | 3 |
| 13 | Meena Rao | 75000 | 3 |
| 14 | Arjun Das | 65000 | 3 |
| 4 | Neha Singh | 100000 | 4 |
| 15 | Rohit Jain | 90000 | 4 |
| 16 | Divya Kapoor | 85000 | 4 |
| 17 | Manish Yadav | 75000 | 4 |

### Question

Find all employees whose salary is **greater than the average salary of their own department**.

Expected columns:

```text
employee_name
salary
department_id
department_average
```

For example, if the IT department's average salary is `85,000`, employees earning more than `85,000` should be returned, while employees earning `85,000` or less should not be returned.

### Solution Using a Window Function

```sql
WITH empCTE AS (
    SELECT
        employee_name,
        salary,
        department_id,
        AVG(salary) OVER (PARTITION BY department_id) AS department_average
    FROM dbo.Employees
)
SELECT *
FROM empCTE
WHERE salary > department_average;
```

### Why does this work?

The important part is:

```sql
AVG(salary) OVER (PARTITION BY department_id)
```

It calculates the average salary separately for each department while keeping every employee row in the result.

For example, the IT department can conceptually look like:

```text
employee | salary | department_average
---------+--------+-------------------
Raj      | 120000 | 85000
Sanjay   | 90000  | 85000
Rahul    | 80000  | 85000
Sneha    | 80000  | 85000
Vikram   | 70000  | 85000
Anjali   | 70000  | 85000
```

The outer query then filters the rows:

```sql
WHERE salary > department_average
```

Therefore, only employees earning more than their department's average salary are returned.

### Interview Point

> **A window function can calculate information across related rows while preserving the individual rows. Unlike `GROUP BY`, it does not collapse the rows into one row per group.**

### `GROUP BY` vs Window Function

```text
GROUP BY
→ Combines rows into groups
→ Usually returns one row per group

Window Function
→ Keeps individual rows
→ Calculates information across related rows
```



## 10. How do you find employees who have the same salary?

### Scenario

We have an `employees` table containing employee details and salary information.

Some employees may have the same salary.

For example:

```text
employee_name | salary
--------------+--------
Raj           | 120000
Amit          | 120000
Priya         | 110000
Sanjay        | 90000
Rohit         | 90000
```

We need to find the **actual employees** whose salary is shared with at least one other employee.

The result should include:

```text
employee_id
employee_name
salary
```

For example, the result should include:

```text
Raj
Amit
Sanjay
Rohit
```

but should not include `Priya` because `110000` occurs only once.

### Question

Write a SQL query to return every employee whose salary occurs **more than once** in the `employees` table.

### Solution Using a Subquery

```sql
SELECT
    employee_id,
    employee_name,
    salary
FROM dbo.Employees
WHERE salary IN (
    SELECT salary
    FROM dbo.Employees
    GROUP BY salary
    HAVING COUNT(*) > 1
)
ORDER BY salary ASC;
```

### How It Works

The inner query first finds the salary values that occur on more than one row. Use `COUNT(*)` so rows are counted even if an employee name is `NULL`:

```sql
SELECT salary
FROM dbo.Employees
GROUP BY salary
HAVING COUNT(*) > 1;
```

This returns the duplicate salary values.

The outer query then finds the actual employees whose salary is present in that duplicate-salary list:

```sql
WHERE salary IN (...)
```

### Alternative Solution Using a Window Function

The same problem can also be solved using `COUNT()` as a window function:

```sql
SELECT
    employee_id,
    employee_name,
    salary
FROM (
    SELECT
        employee_id,
        employee_name,
        salary,
        COUNT(*) OVER (PARTITION BY salary) AS salary_count
    FROM dbo.Employees
) AS e
WHERE salary_count > 1;
```

Here:

```sql
COUNT(*) OVER (PARTITION BY salary)
```

counts how many employees have each salary while keeping every employee row.

### Interview Point

> **A `GROUP BY` query can identify duplicate salary values, while a subquery or window function can be used to return the actual employee records having those duplicate values.**


## 11. How do you use `CASE WHEN` to categorize data and handle `NULL` values?

### Scenario

We have an `employees` table with these relevant columns:

```text
employee_id
employee_name
salary
department_id
status
```

We want to categorize each employee based on salary.

### Question

Write a query that returns:

```text
employee_name
salary
salary_category
```

The `salary_category` should follow these rules:

| Condition | `salary_category` |
|---|---|
| `salary >= 100000` | `High` |
| `salary >= 80000` | `Medium` |
| `salary < 80000` | `Low` |
| `salary IS NULL` | `Not Available` |

### Solution

```sql
SELECT
    employee_name,
    salary,
    CASE
        WHEN salary IS NULL THEN 'Not Available'
        WHEN salary >= 100000 THEN 'High'
        WHEN salary >= 80000 THEN 'Medium'
        ELSE 'Low'
    END AS salary_category
FROM dbo.Employees;
```

### Why is the order important?

The `CASE` expression is evaluated from top to bottom.

The `NULL` condition is checked explicitly first:

```sql
WHEN salary IS NULL THEN 'Not Available'
```

Then the numeric conditions are evaluated:

```sql
WHEN salary >= 100000 THEN 'High'
WHEN salary >= 80000 THEN 'Medium'
```

Anything remaining falls into:

```sql
ELSE 'Low'
```

### Interview Point

> **`CASE` evaluates conditions from top to bottom and returns the result for the first condition that is true. When handling `NULL`, use `IS NULL` rather than comparisons such as `salary = NULL`.**
