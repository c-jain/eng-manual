---
Status: 🌳 Evergreen
Created: 2026-12-10
Last Updated: 2026-12-10
---

# SQL Interview Preparation Roadmap

## Overview

A long-term reference for writing SQL in face-to-face interviews: a dedicated SQL round, and the quick query an interviewer asks near the end of a concurrency, DSA, or system design round. The second case is the one that catches people out. There is no editor, no autocomplete, and no warm-up, and the question is usually simple (a subquery with `IN`, a join with a `GROUP BY`). The goal is to make those basics automatic, not just to recognise them.

The schedule is about 5 hours a week for roughly 6 weeks, running alongside the DSA track.

## What This Covers

The material is split into three layers.

| Layer | Question It Answers | Example |
|---|---|---|
| Fundamentals | In what order does the database actually evaluate my query? | Logical processing order, NULL logic |
| Querying | Which clause or function expresses this requirement? | Joins, GROUP BY, CTEs, window functions |
| Patterns | Which known solution shape is this question? | Top-N per group, gaps and islands, retention |

Mixing the layers is the common mistake: memorising `DENSE_RANK()` without knowing why it cannot go in `WHERE`, or knowing every window function but not recognising "group consecutive days into one project" as a gaps and islands question.

## Directory Structure

```
sql/
├── ROADMAP.md
├── fundamentals/
│   └── query-execution-order.md
├── querying/
│   ├── joins.md
│   ├── aggregation.md
│   ├── subqueries-and-ctes.md
│   ├── window-functions.md
│   └── string-and-date-functions.md
└── patterns/
    ├── top-n-per-group.md
    ├── gaps-and-islands.md
    ├── pivoting.md
    └── product-analytics.md
```

## Dialect

PostgreSQL is the primary dialect. It is close to the SQL standard, and every platform listed under Problem Sources accepts it. MySQL 8 is noted only where the two differ in a way that changes the answer.

| Topic | PostgreSQL | MySQL 8 |
|---|---|---|
| Integer division | `5 / 2` is `2` (cast one side to get `2.5`) | `5 / 2` is `2.5000` |
| Full outer join | `FULL OUTER JOIN` | Not supported; emulate with `LEFT JOIN` `UNION` `RIGHT JOIN` |
| Concatenate a group | `STRING_AGG(col, ',' ORDER BY col)` | `GROUP_CONCAT(col ORDER BY col SEPARATOR ',')` |
| Regex match | `col ~ 'pattern'` | `col REGEXP 'pattern'` |
| Date difference in days | `date1 - date2` | `DATEDIFF(date1, date2)` |
| Truncate to month | `DATE_TRUNC('month', ts)` | `DATE_FORMAT(ts, '%Y-%m-01')` |

## Session Format

Each topic follows three steps:

1. Show an annotated query template for the core technique, with a small input table and its output so the clause behaviour is visible row by row.
2. Work through 4 to 8 curated problems.
3. Save the material as a markdown file in this folder.

Every solution must be accepted by the platform's judge in PostgreSQL before it goes into a file.

Write every attempt in a plain text editor or on paper first, then paste it into the judge. Face-to-face rounds give you no autocomplete and no error messages, so a query that needed three runs to pass has not been learned yet.

## Hint Discipline

1. Attempt the problem for at least 10 minutes.
2. Read Hint 1. Retry for at least 5 minutes.
3. Read Hint 2. Retry.
4. Only then open the solution.

An attempt means writing the output columns first, then naming which tables feed them and at what grain (one row per user, per user per day, per order), even if the approach turns out wrong.

## Problem Format

````markdown
**183. Customers Who Never Order** · [LeetCode](https://leetcode.com/problems/customers-who-never-order/) · Easy

**Brute Force:** For each customer, run a correlated subquery that counts their orders and keep
rows where the count is 0. Correct, but without an index on the order's customer column the
inner scan can run once per customer: O(C × O).

<details>
<summary>Hint 1</summary>
Which join keeps every customer, even one with no matching order?
</details>

<details>
<summary>Hint 2</summary>
After that join, what do the order columns contain for a customer who never ordered?
</details>

<details>
<summary>Solution</summary>

```sql
SELECT c.name AS "Customers"
FROM Customers c
LEFT JOIN Orders o ON o.customerId = c.id
WHERE o.id IS NULL;
```

**Why this works:** ...
</details>
````

Brute Force for SQL problems means the naive query (a correlated subquery per row, a self-join that compares every pair, or a query per group stitched together) and exactly why it is slow or wrong: quadratic work, wrong answer on ties, or wrong answer when NULLs appear.

The repo-wide problem rules apply here too: cover an official LeetCode Follow-Up when one exists, never invent one, and do not repeat a problem across files unless the second file teaches it through a genuinely different technique.

## Problem Sources

Problems are picked per topic file at session time, in this order of preference:

1. **LeetCode**, free problems only, starting with the Top SQL 50 study plan.
2. **HackerRank**, **DataLemur**, **PostgreSQL Exercises**, **SQLZoo**, or **StrataScratch**, only when LeetCode's version of a problem is premium or missing.

Confirm a problem is free before it goes into a file. The links are under References.

## Classical Problems

Classical problems live inside the file that teaches their core technique, not in separate files:

- Customers Who Never Order, Employees Earning More Than Their Managers → `querying/joins.md`
- Duplicate Emails, Customers Who Bought All Products → `querying/aggregation.md`
- Second Highest Salary, employee hierarchy with a recursive CTE → `querying/subqueries-and-ctes.md`
- Nth Highest Salary, Rank Scores, median → `querying/window-functions.md`
- Department Top Three Salaries → `patterns/top-n-per-group.md`
- Consecutive Numbers → `patterns/gaps-and-islands.md`
- Day-1 retention → `patterns/product-analytics.md`

**Excluded:** write queries (`INSERT`, `UPDATE`, `DELETE`), query tuning and `EXPLAIN`, schema design and normalisation, transactions and locking, SQL from application code, stored procedures, triggers, and procedural extensions (PL/pgSQL, T-SQL), and the Pandas versions of LeetCode database problems.

## Phase 1: Foundations (Week 1, ~5h)

*Predict what any `SELECT` returns, including when NULLs are present, before running it.*

| File | Topic |
|---|---|
| `fundamentals/query-execution-order.md` | Logical order (`FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `DISTINCT` → `ORDER BY` → `LIMIT`), why a `SELECT` alias fails in `WHERE`, three-valued logic and NULL comparisons, `CASE` expressions |
| `querying/joins.md` | Inner, left, right, full outer, cross, self join; anti-join three ways (`LEFT JOIN ... IS NULL`, `NOT EXISTS`, `NOT IN` and its NULL trap); semi-join; `UNION` vs `UNION ALL`; how join row counts multiply |

## Phase 2: Aggregation And Nesting (Week 2, ~5h)

*Choose between a join, a subquery, and a CTE with a reason, and know the grain of every intermediate result.*

| File | Topic |
|---|---|
| `querying/aggregation.md` | `GROUP BY` and `HAVING`, `COUNT(*)` vs `COUNT(col)` vs `COUNT(DISTINCT col)`, conditional aggregation (`SUM(CASE ...)`, `AVG` of a boolean), relational division with `HAVING COUNT(DISTINCT ...)`, rounding and casting ratios |
| `querying/subqueries-and-ctes.md` | Scalar, `IN`, `EXISTS`, and correlated subqueries; derived tables; CTEs; recursive CTEs for hierarchies and series generation |

## Phase 3: Window Functions (Week 3, ~5h)

*Know when a window function replaces a self-join or a correlated subquery, and write the frame clause from memory.*

| File | Topic |
|---|---|
| `querying/window-functions.md` | `OVER`, `PARTITION BY`, `ORDER BY` inside the window; `ROW_NUMBER` vs `RANK` vs `DENSE_RANK`; `LAG` and `LEAD`; running and moving aggregates; `ROWS` vs `RANGE` frames; median with `PERCENTILE_CONT`; why window results cannot be filtered in `WHERE` |
| `querying/string-and-date-functions.md` | String case, substring, `LIKE` vs regex, `STRING_AGG`; date truncation, extraction, interval arithmetic, date ranges with inclusive and exclusive bounds |

## Phase 4: Patterns (Weeks 4–5, ~10h)

*Name the pattern within the first two minutes of reading a question.*

| File | Topic |
|---|---|
| `patterns/top-n-per-group.md` | Top-N per group with `ROW_NUMBER` vs `DENSE_RANK` (tie handling decides), correlated subquery alternative, deduplication as top-1 per key |
| `patterns/gaps-and-islands.md` | Row number difference trick, `LAG` based island start flags, consecutive values, grouping consecutive dates into ranges |
| `patterns/pivoting.md` | Pivot with conditional aggregation, unpivot with `UNION ALL`, producing rows for categories that have zero matches |
| `patterns/product-analytics.md` | Ratios and rates, day-1 and month-over-month retention, funnel steps, year-over-year growth, cohort grain |

## Phase 5: Mixed Practice And Mocks (Week 6, ~5h)

*Solve under a timer while explaining the grain and the pattern out loud.*

- Re-solve one problem from each file without notes.
- Three 45-minute mocks: one product analytics question set (three to four linked queries on the same tables), one window function heavy set, one mixed set of unseen Medium and Hard problems.
- Personal timing targets: Easy in 5 minutes, Medium in 12, Hard in 25.
- One spot-the-bug round: five unseen queries with a NULL, tie, grain, or integer division bug, two minutes each.
- Cold-start drill: at the end of a DSA, concurrency, or system design practice session, write one unseen Easy or Medium query in 5 minutes. For system design practice, write it against the schema you just designed.

After the roadmap, keep the habit alive with two random problems a week from the topic files.

## Priority If Time Is Short

Complete phases in order and stop when time runs out.

| Phases Completed | What You Can Handle |
|---|---|
| 1–2 | Easy questions and most quick questions at the end of other rounds: joins, grouping, subqueries |
| 1–3 | Most Medium questions, including ranking and running totals |
| 1–4 | Hard questions and analytics focused SQL rounds |
| 1–5 | Timed performance under interview conditions |

## References

- [LeetCode Top SQL 50](https://leetcode.com/studyplan/top-sql-50/): free study plan covering selects, joins, aggregation, subqueries, string functions, and window functions
- [LeetCode Database Problems](https://leetcode.com/problemset/database/): the full database problem set, for problems beyond the study plan
- [HackerRank SQL](https://www.hackerrank.com/domains/sql): free challenges filterable by difficulty and by basic, intermediate, and advanced topics
- [DataLemur SQL Interview Questions](https://datalemur.com/sql-interview-questions): questions tagged by the company that asked them, with a free subset; strongest on window functions and analytics
- [StrataScratch](https://www.stratascratch.com/): company-tagged questions from real interviews, plus a free SQL learning path with practice questions
- [PostgreSQL Exercises](https://pgexercises.com/): free exercises on one small dataset, including joins and subqueries, aggregates, dates, strings, and recursive queries
- [SQLZoo](https://sqlzoo.net/): free tutorials and graded assessments covering joins, nested selects, NULLs, window functions, and self joins
- [PostgreSQL Documentation: SELECT](https://www.postgresql.org/docs/current/sql-select.html): the clause-by-clause reference
- [PostgreSQL Tutorial: Window Functions](https://www.postgresql.org/docs/current/tutorial-window.html): official introduction to `OVER` and frames
- [PostgreSQL Documentation: WITH Queries](https://www.postgresql.org/docs/current/queries-with.html): CTEs and recursive CTEs
- [MySQL 8.0 Reference: Window Functions](https://dev.mysql.com/doc/refman/8.0/en/window-functions.html): the MySQL side of the Dialect table