---
Status: 🌳 Evergreen
Created: 2026-12-12
Last Updated: 2026-12-12
---

# Query Execution Order

## Table Of Contents

1. [Logical Processing Order](#logical-processing-order)
2. [Walkthrough On A Small Table](#walkthrough-on-a-small-table)
3. [What Each Clause Can See](#what-each-clause-can-see)
4. [Three-Valued Logic And NULL](#three-valued-logic-and-null)
5. [CASE Expressions](#case-expressions)
6. [Problems](#problems)
7. [References](#references)

## Logical Processing Order

SQL is written in one order and evaluated in another. Every rule in this file (which alias works where, why an aggregate cannot go in `WHERE`, why a window function cannot be filtered directly) falls out of this one sequence:

| Step | Clause | Input → Output |
|---|---|---|
| 1 | `FROM` / `JOIN ... ON` | Tables → one combined row set |
| 2 | `WHERE` | Rows → rows where the condition is TRUE |
| 3 | `GROUP BY` | Rows → one row per group |
| 4 | `HAVING` | Groups → groups where the condition is TRUE |
| 5 | `SELECT` | Rows or groups → output columns (aliases and window functions are computed here) |
| 6 | `DISTINCT` | Output rows → duplicate output rows removed |
| 7 | `ORDER BY` | Output rows → sorted output rows |
| 8 | `LIMIT` / `OFFSET` | Sorted rows → the requested slice |

```
FROM / JOIN ... ON     build the input row set
        |
      WHERE            filter individual rows
        |
     GROUP BY          collapse rows into groups
        |
      HAVING           filter groups
        |
      SELECT           compute output columns, aliases, window functions
        |
     DISTINCT          drop duplicate output rows
        |
     ORDER BY          sort the output
        |
   LIMIT / OFFSET      cut the slice
```

> [!TIP]
> **Fred Was Getting Hungry, So Dad Ordered Lunch**: From, Where, Group by, Having, Select, Distinct, Order by, Limit.

> [!NOTE]
> This is the logical order: it defines what the result must be and which names each clause can see. The planner is free to execute differently (push a `WHERE` filter into an index scan, stop sorting early for `LIMIT`) as long as the result matches this order.

Two consequences worth stating on their own:

- Window functions run in step 5, after `WHERE`, `GROUP BY`, and `HAVING`. So they can see aggregates (`RANK() OVER (ORDER BY COUNT(*) DESC)` is legal), but no earlier clause can see them.
- `ORDER BY` is only guaranteed on the outermost query. An `ORDER BY` inside a derived table or CTE does not promise that the outer query keeps that order.

## Walkthrough On A Small Table

Input table `employees`:

| name | dept | salary |
|---|---|---|
| Asha | Eng | 90000 |
| Ben | Eng | 70000 |
| Chen | Eng | 40000 |
| Dev | Sales | 60000 |
| Eva | Sales | 55000 |
| Farah | HR | 80000 |
| Gil | NULL | 65000 |

Query, with each clause tagged by its logical step:

```sql
SELECT dept, COUNT(*) AS headcount   -- 5
FROM employees                       -- 1
WHERE salary > 50000                 -- 2
GROUP BY dept                        -- 3
HAVING COUNT(*) >= 2                 -- 4
ORDER BY headcount DESC, dept        -- 7
LIMIT 1;                             -- 8
```

**Step 1, `FROM`:** all 7 rows.

**Step 2, `WHERE salary > 50000`:** Chen is dropped. 6 rows remain.

**Step 3, `GROUP BY dept`:** 4 groups. Gil's NULL department forms its own group: `GROUP BY` (and `DISTINCT`) treat all NULLs as one value, unlike `=`.

| dept | rows in group |
|---|---|
| Eng | Asha, Ben |
| Sales | Dev, Eva |
| HR | Farah |
| NULL | Gil |

**Step 4, `HAVING COUNT(*) >= 2`:** only Eng and Sales survive. `HAVING` has to repeat `COUNT(*)` because the alias `headcount` does not exist yet.

**Step 5, `SELECT`:** the alias `headcount` is created here.

| dept | headcount |
|---|---|
| Eng | 2 |
| Sales | 2 |

**Step 6, `DISTINCT`:** not in this query.

**Step 7, `ORDER BY headcount DESC, dept`:** the alias is visible because `SELECT` already ran. Eng and Sales tie on `headcount`, so `dept` breaks the tie.

**Step 8, `LIMIT 1`:**

| dept | headcount |
|---|---|
| Eng | 2 |

> [!WARNING]
> Without the `dept` tiebreaker, the order between tied rows is unspecified, and `LIMIT 1` can return Eng on one run and Sales on another. Any `LIMIT` question with possible ties needs a full tiebreaker in `ORDER BY`, or a ranking function if all tied rows should be returned.

## What Each Clause Can See

A clause can only reference what exists at its step. A `SELECT` alias is born in step 5, so only steps 6 to 8 can use it in standard SQL. Both dialects bend this in places:

| Clause | `SELECT` Alias In PostgreSQL | `SELECT` Alias In MySQL 8 |
|---|---|---|
| `WHERE` | Error | Error |
| `GROUP BY` | Allowed (extension) | Allowed (extension) |
| `HAVING` | Error | Allowed (extension) |
| `ORDER BY` | Allowed, but only as a bare name: `ORDER BY c` works, `ORDER BY c * 2` errors | Allowed |

The errors PostgreSQL gives, and the step that explains each one:

| Query Fragment | PostgreSQL Error | Why |
|---|---|---|
| `SELECT salary * 12 AS annual ... WHERE annual > 1` | `column "annual" does not exist` | `WHERE` (2) runs before `SELECT` (5) |
| `WHERE COUNT(*) > 1` | `aggregate functions are not allowed in WHERE` | Groups do not exist until step 3 |
| `WHERE RANK() OVER (...) <= 2` | `window functions are not allowed in WHERE` | Window functions are computed in step 5 |
| `SELECT DISTINCT dept ... ORDER BY salary` | `for SELECT DISTINCT, ORDER BY expressions must appear in select list` | After `DISTINCT` (6) collapses rows, one `dept` can stand for several salaries, so there is no single value to sort by |

The usual fix is to move the condition to a clause that runs late enough to see what it needs:

```sql
-- Fails: the alias does not exist yet when WHERE runs
SELECT name, salary * 12 AS annual
FROM employees
WHERE annual > 900000;

-- Works: repeat the expression instead of the alias
SELECT name, salary * 12 AS annual
FROM employees
WHERE salary * 12 > 900000;          -- Asha, Farah

-- Fails: groups do not exist yet when WHERE runs
SELECT dept, COUNT(*) AS headcount
FROM employees
WHERE COUNT(*) >= 2
GROUP BY dept;

-- Works: filter groups in HAVING, which runs after GROUP BY
SELECT dept, COUNT(*) AS headcount
FROM employees
GROUP BY dept
HAVING COUNT(*) >= 2;                -- Eng 3, Sales 2
```

A window function cannot be fixed by moving it to another clause, because only `SELECT` and `ORDER BY` accept it. Filtering on one takes a subquery or CTE, covered in `sql/querying/window-functions.md`.

In an interview, never rely on an alias in `HAVING`: it passes on MySQL and fails on PostgreSQL. Repeating the aggregate works everywhere.

## Three-Valued Logic And NULL

NULL means "unknown". Any comparison involving an unknown value has an unknown result, so SQL predicates have three outcomes: TRUE, FALSE, and UNKNOWN.

| Expression | Result |
|---|---|
| `NULL = NULL` | UNKNOWN |
| `NULL <> 2` | UNKNOWN |
| `UNKNOWN AND FALSE` | FALSE |
| `UNKNOWN AND TRUE` | UNKNOWN |
| `UNKNOWN OR TRUE` | TRUE |
| `UNKNOWN OR FALSE` | UNKNOWN |
| `NOT UNKNOWN` | UNKNOWN |

To recall the `AND`/`OR` rows, treat UNKNOWN as "could be either": if flipping it between TRUE and FALSE cannot change the result, the result is known (`FALSE AND anything` is FALSE); otherwise it stays UNKNOWN.

What each clause does with UNKNOWN:

- `WHERE`, `HAVING`, and `ON` keep a row only when the condition is TRUE. UNKNOWN is dropped exactly like FALSE.
- `CASE WHEN` treats UNKNOWN as "did not match" and falls through to the next branch.
- `GROUP BY` and `DISTINCT` treat all NULLs as equal (one group, one output row).

> [!WARNING]
> `WHERE dept <> 'Eng'` on the table above returns 3 rows, not 4. Gil's NULL department makes the comparison UNKNOWN, so Gil disappears from both `dept = 'Eng'` and `dept <> 'Eng'`. Any `<>` or `NOT` on a nullable column needs a decision about NULL rows.

The NULL-safe tools:

| Need | PostgreSQL | MySQL 8 |
|---|---|---|
| Test for NULL | `col IS NULL`, `col IS NOT NULL` | Same |
| Not equal, with NULL counted as a different value | `col IS DISTINCT FROM 2` | `NOT (col <=> 2)` |
| Equal, with NULL equal to NULL | `a IS NOT DISTINCT FROM b` | `a <=> b` |

NULL placement in `ORDER BY` differs by dialect. PostgreSQL sorts NULL as larger than every value (last in `ASC`, first in `DESC`) and lets you override it with `NULLS FIRST` / `NULLS LAST`. MySQL sorts NULL as smaller than every value (first in `ASC`, last in `DESC`).

Two NULL topics live in other files: the `NOT IN` trap (a single NULL in the subquery makes `NOT IN` return no rows) in `sql/querying/joins.md`, and how aggregates skip NULLs (`COUNT(col)` vs `COUNT(*)`) in `sql/querying/aggregation.md`.

## CASE Expressions

`CASE` is SQL's if/else. It is an expression, so it can go anywhere a value can: `SELECT`, `WHERE`, `ORDER BY`, and inside aggregates.

```sql
-- Searched CASE: each WHEN is its own condition
SELECT name,
       CASE
           WHEN salary >= 80000 THEN 'high'
           WHEN salary >= 60000 THEN 'mid'
           ELSE 'low'
       END AS band
FROM employees;

-- Simple CASE: compares one expression with = against each value
SELECT name,
       CASE dept
           WHEN 'Eng'   THEN 'Engineering'
           WHEN 'Sales' THEN 'Sales'
       END AS dept_name
FROM employees;
```

Rules that decide the output:

- Branches are checked top to bottom, and the first TRUE one wins. In the searched example, 90000 matches `>= 80000` and never reaches the `'mid'` branch, so order the branches from most to least specific.
- A missing `ELSE` means NULL. In the simple example, Farah (HR) and Gil (NULL) both get a NULL `dept_name`.
- Simple `CASE` compares with `=`, so `CASE dept WHEN NULL THEN ...` never matches. Use the searched form: `CASE WHEN dept IS NULL THEN ...`.
- All branches must resolve to one type. `THEN 'Yes' ELSE 1` is an error.

A custom sort order is a common use of `CASE` outside `SELECT`:

```sql
ORDER BY CASE dept WHEN 'Eng' THEN 1 WHEN 'Sales' THEN 2 ELSE 3 END, name
```

## Problems

**595. Big Countries** · [LeetCode](https://leetcode.com/problems/big-countries/) · Easy

**Brute Force:** Two queries, one per condition, glued with `UNION`. Correct, because `UNION` removes the duplicate when a country meets both conditions, but it reads the table twice and pays a sort or hash to deduplicate. With `UNION ALL` instead, a country meeting both conditions appears twice, which is wrong.

<details>
<summary>Hint 1</summary>
A country qualifies on either of two independent conditions. Can one filter express both?
</details>

<details>
<summary>Hint 2</summary>
Read the thresholds carefully: is "at least" strict or inclusive?
</details>

<details>
<summary>Solution</summary>

```sql
SELECT name, population, area
FROM World
WHERE area >= 3000000
   OR population >= 25000000;
```

**Why this works:** `WHERE` evaluates the `OR` once per row in a single pass, and a row that meets both conditions is still one row, so there is nothing to deduplicate. "At least" means `>=`; writing `>` silently drops countries sitting exactly on a threshold.
</details>

**584. Find Customer Referee** · [LeetCode](https://leetcode.com/problems/find-customer-referee/) · Easy

**Brute Force:** `WHERE referee_id <> 2`. It looks right and returns only Zack on the sample. Customers with no referee have `referee_id` NULL, `NULL <> 2` is UNKNOWN, and `WHERE` drops UNKNOWN rows, so Will, Jane, and Bill vanish.

<details>
<summary>Hint 1</summary>
Some customers were referred by nobody. What does comparing a missing value with 2 return?
</details>

<details>
<summary>Hint 2</summary>
The filter has to keep two kinds of rows: those referred by someone other than 2, and those referred by nobody.
</details>

<details>
<summary>Solution</summary>

```sql
SELECT name
FROM Customer
WHERE referee_id <> 2
   OR referee_id IS NULL;
```

**Why this works:** For a NULL row the first condition is UNKNOWN and the second is TRUE, and `UNKNOWN OR TRUE` is TRUE, so the row is kept. In PostgreSQL, `WHERE referee_id IS DISTINCT FROM 2` says the same thing in one predicate (MySQL: `WHERE NOT (referee_id <=> 2)`). In an interview, write the `OR ... IS NULL` form: it works in every dialect and shows the interviewer you saw the NULL case.
</details>

**1148. Article Views I** · [LeetCode](https://leetcode.com/problems/article-views-i/) · Easy

**Brute Force:** `SELECT author_id AS id FROM Views WHERE author_id = viewer_id ORDER BY id`. Wrong: the table can hold duplicate rows and an author can view several of their own articles, so the same id appears more than once (author 4 appears twice on the sample).

<details>
<summary>Hint 1</summary>
What single condition on one row says "the author viewed their own article"?
</details>

<details>
<summary>Hint 2</summary>
The output should list each author once, however many matching rows they have.
</details>

<details>
<summary>Solution</summary>

```sql
SELECT DISTINCT author_id AS id
FROM Views
WHERE author_id = viewer_id
ORDER BY id;
```

**Why this works:** `WHERE` keeps self-views, `SELECT` renames the column to `id`, `DISTINCT` collapses repeated ids, and `ORDER BY` can use the alias because it runs after `SELECT`. The order also explains a trap: `ORDER BY view_date` here fails in PostgreSQL, because after `DISTINCT` one id can stand for several dates. `GROUP BY author_id` gives the same result; `DISTINCT` states the intent more directly when no aggregate is needed.
</details>

**620. Not Boring Movies** · [LeetCode](https://leetcode.com/problems/not-boring-movies/) · Easy

**Brute Force:** Sort first, then filter: `SELECT * FROM (SELECT * FROM Cinema ORDER BY rating DESC) t WHERE ...`. It often happens to return the right order, but only the outermost `ORDER BY` is guaranteed, so the outer query may return rows in any order. It also sorts rows that the filter then throws away.

<details>
<summary>Hint 1</summary>
Two filters apply to each row independently: one on the id, one on the description.
</details>

<details>
<summary>Hint 2</summary>
An odd number leaves a remainder of 1 when divided by 2. Where does sorting belong so the order is guaranteed?
</details>

<details>
<summary>Solution</summary>

```sql
SELECT *
FROM Cinema
WHERE id % 2 = 1
  AND description <> 'boring'
ORDER BY rating DESC;
```

**Why this works:** `WHERE` filters first, so `ORDER BY` sorts only the surviving rows, and as the outermost `ORDER BY` its order is guaranteed. `MOD(id, 2) = 1` is equivalent and works in both dialects. If `description` were nullable, `<>` would also drop rows with a NULL description; this table does not need that case, but a real schema might.
</details>

**610. Triangle Judgement** · [LeetCode](https://leetcode.com/problems/triangle-judgement/) · Easy

**Brute Force:** Two queries glued with `UNION ALL`: one selects `'Yes'` with `WHERE <triangle condition>`, the other selects `'No'` with `WHERE NOT (<triangle condition>)`. It reads the table twice, and it silently loses rows: if any side is NULL, both the condition and its `NOT` are UNKNOWN, so the row appears in neither half. A related mistake is checking only `x + y > z`, which wrongly accepts (1, 10, 2).

<details>
<summary>Hint 1</summary>
Three lengths form a triangle exactly when every pair sums to more than the remaining side.
</details>

<details>
<summary>Hint 2</summary>
The output keeps every input row and adds a computed column. Which expression turns a condition into a value?
</details>

<details>
<summary>Solution</summary>

```sql
SELECT x, y, z,
       CASE
           WHEN x + y > z AND x + z > y AND y + z > x THEN 'Yes'
           ELSE 'No'
       END AS triangle
FROM Triangle;
```

**Why this works:** The `CASE` is computed per row in the `SELECT` step, so every row appears exactly once. A row whose condition is FALSE or UNKNOWN does not match the `WHEN` and falls through to `ELSE 'No'`, so no row is lost even when a side is NULL. Checking all three inequalities is required, because any one pair may be the short pair.
</details>

## References

- [PostgreSQL Documentation: SELECT](https://www.postgresql.org/docs/current/sql-select.html): describes the processing sequence of a `SELECT` and the rules for names in `GROUP BY` and `ORDER BY`
- [PostgreSQL Documentation: Sorting Rows](https://www.postgresql.org/docs/current/queries-order.html): output column names in `ORDER BY`, default NULL placement, `NULLS FIRST` / `NULLS LAST`
- [PostgreSQL Tutorial: Window Functions](https://www.postgresql.org/docs/current/tutorial-window.html): states that window functions are evaluated after grouping and `HAVING`, which is why `WHERE` cannot reference them
- [PostgreSQL Documentation: Comparison Functions And Operators](https://www.postgresql.org/docs/current/functions-comparison.html): `IS NULL`, `IS DISTINCT FROM`, and why ordinary comparisons with NULL yield NULL
- [PostgreSQL Documentation: Conditional Expressions](https://www.postgresql.org/docs/current/functions-conditional.html): searched and simple `CASE`, and the NULL result when no branch matches
- [MySQL 8.0 Reference: MySQL Handling Of GROUP BY](https://dev.mysql.com/doc/refman/8.0/en/group-by-handling.html): the extension that allows `SELECT` aliases in `HAVING`
- [MySQL 8.0 Reference: Working With NULL Values](https://dev.mysql.com/doc/refman/8.0/en/working-with-null.html): NULL comparison behaviour and NULL placement in `ORDER BY`