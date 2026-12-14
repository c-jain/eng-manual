---
Status: 🌳 Evergreen
Created: 2026-12-13
Last Updated: 2026-12-13
---

# Joins

## Table Of Contents

1. [Sample Tables](#sample-tables)
2. [How A Join Is Built](#how-a-join-is-built)
3. [Inner Join](#inner-join)
4. [Outer Joins](#outer-joins)
5. [ON Vs WHERE In An Outer Join](#on-vs-where-in-an-outer-join)
6. [Cross Join](#cross-join)
7. [Self Join](#self-join)
8. [How Row Counts Multiply](#how-row-counts-multiply)
9. [Semi-Join And Anti-Join](#semi-join-and-anti-join)
10. [UNION Vs UNION ALL](#union-vs-union-all)
11. [Problems](#problems)
12. [References](#references)

## Sample Tables

Every example in the concept sections runs on these two tables.

`customers`:

| id | name |
|---|---|
| 1 | Asha |
| 2 | Ben |
| 3 | Chen |
| 4 | Dev |

`orders`:

| id | customer_id | amount |
|---|---|---|
| 101 | 1 | 500 |
| 102 | 1 | 300 |
| 103 | 2 | 200 |
| 104 | 5 | 700 |
| 105 | NULL | 100 |

Three rows are there on purpose:

- Asha has two orders, so joins can produce her more than once.
- Order 104 points at customer 5, who does not exist (an orphan row, possible when there is no foreign key).
- Order 105 is a guest checkout with a NULL `customer_id`.

## How A Join Is Built

Every join type follows the same three logical steps:

```
Step 1: pair every left row with every right row       (L x R pairs)
Step 2: keep the pairs where ON is TRUE                (INNER JOIN stops here)
Step 3: add back the rows that found no partner,
        with NULLs in the other table's columns        (outer joins only)
```

Step 3 is the only difference between join types:

| Join | Rows Added Back In Step 3 |
|---|---|
| `INNER JOIN` | None |
| `LEFT JOIN` | Left rows with no match |
| `RIGHT JOIN` | Right rows with no match |
| `FULL OUTER JOIN` | Both |
| `CROSS JOIN` | No `ON` at all: step 1 is the whole result |

Like `WHERE`, the `ON` condition keeps a pair only when it is TRUE. `NULL = 1` is UNKNOWN, so order 105 (NULL `customer_id`) can never match any customer, and NULL keys never join to each other either.

> [!NOTE]
> Joins are often drawn as Venn diagrams. They help you remember which unmatched rows survive, but they hide the most important fact: a join pairs rows, so one left row can appear many times in the output. Think "pairs, filtered, then padded", not "overlapping circles".

## Inner Join

Keeps only the pairs where `ON` is TRUE.

```sql
SELECT c.name, o.id AS order_id, o.amount
FROM customers c
JOIN orders o ON o.customer_id = c.id;
```

| name | order_id | amount |
|---|---|---|
| Asha | 101 | 500 |
| Asha | 102 | 300 |
| Ben | 103 | 200 |

`JOIN` and `INNER JOIN` are the same thing. Chen and Dev disappear (no orders), and so do orders 104 and 105 (no customer). Asha appears twice because she matches two orders.

`JOIN ... USING (col)` is shorthand for `ON a.col = b.col` when both tables name the column the same, and it outputs the column once. Avoid `NATURAL JOIN`: it joins on every column with a matching name, so adding an unrelated column such as `created_at` to both tables changes the result without any error.

## Outer Joins

**`LEFT JOIN`** keeps every left row. A left row with no match appears once, with NULL in every right column.

```sql
SELECT c.name, o.id AS order_id, o.amount
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id;
```

| name | order_id | amount |
|---|---|---|
| Asha | 101 | 500 |
| Asha | 102 | 300 |
| Ben | 103 | 200 |
| Chen | NULL | NULL |
| Dev | NULL | NULL |

**`RIGHT JOIN`** is the mirror image: it keeps every right row. `customers c RIGHT JOIN orders o` returns the 3 matched rows plus orders 104 and 105 with a NULL `name`. Any right join can be rewritten as a left join by swapping the tables, and most people do that, because "keep everything from the table I wrote first" is easier to read.

**`FULL OUTER JOIN`** keeps unmatched rows from both sides: the 3 matched rows, Chen and Dev with NULL order columns, and orders 104 and 105 with a NULL `name`. 7 rows in total.

A NULL in an outer join's output has two possible meanings: the row was padded because nothing matched, or the matched row really stores NULL in that column. To test "did this row find a match", check a column that can never be NULL in a real match: the right table's primary key or its join column.

## ON Vs WHERE In An Outer Join

For an inner join, a condition in `ON` and the same condition in `WHERE` give the same result. For an outer join they do not, because they run at different moments:

- `ON` decides which pairs count as a match (step 2). Rows that fail it are still added back in step 3.
- `WHERE` runs after the join is complete, including the padded rows.

Task: every customer, with their orders over 250.

```sql
-- Condition in ON: filters which orders match; every customer is kept
SELECT c.name, o.id AS order_id, o.amount
FROM customers c
LEFT JOIN orders o
       ON o.customer_id = c.id
      AND o.amount > 250;
```

| name | order_id | amount |
|---|---|---|
| Asha | 101 | 500 |
| Asha | 102 | 300 |
| Ben | NULL | NULL |
| Chen | NULL | NULL |
| Dev | NULL | NULL |

```sql
-- Condition in WHERE: filters the finished result
SELECT c.name, o.id AS order_id, o.amount
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.amount > 250;
```

| name | order_id | amount |
|---|---|---|
| Asha | 101 | 500 |
| Asha | 102 | 300 |

In the second query, Ben, Chen, and Dev reach `WHERE` with a NULL `amount`. `NULL > 250` is UNKNOWN, so `WHERE` drops them, and the left join has silently become an inner join.

> [!WARNING]
> A `WHERE` condition on the right table of a `LEFT JOIN` turns it into an inner join, unless the condition is TRUE for NULL (such as `o.id IS NULL`). Rule of thumb: a filter on the optional table goes in `ON`; a filter on the preserved table goes in `WHERE`.

## Cross Join

Returns every pair, with no condition: 4 customers × 5 orders = 20 rows. It is rarely what you want on two real tables, but it is the right tool in two cases:

- **Generate every combination**, then fill in data with a left join. "Every student × every subject, with the number of exams taken, including 0" (LC 1280 below).
- **Attach a single-row result to every row**, such as a grand total for computing percentages: `FROM orders CROSS JOIN (SELECT SUM(amount) AS total FROM orders) t`.

`FROM a, b` (a comma) also means cross join, and adding `WHERE a.x = b.x` turns it into an old-style inner join. Prefer explicit `JOIN ... ON`: it keeps the join condition next to the join, instead of leaving it in a `WHERE` far below.

## Self Join

A table joined to itself, with two aliases so each copy can be referred to separately. Use it when one row relates to another row of the same table.

`employees`:

| id | name | manager_id |
|---|---|---|
| 1 | Mira | NULL |
| 2 | Nik | 1 |
| 3 | Om | 1 |
| 4 | Pia | 2 |

```sql
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON m.id = e.manager_id;
```

| employee | manager |
|---|---|
| Mira | NULL |
| Nik | Mira |
| Om | Mira |
| Pia | Nik |

Read `e` as "the employee" and `m` as "their manager". `LEFT JOIN` keeps Mira, who has no manager; an inner join would drop her.

### Listing Pairs Of Rows

Some questions ask for pairs of rows from one table, such as "every pair of customers who could play a match". Before the join condition is applied, a self join has every `a` row with every `b` row: 4 × 4 = 16 combinations, which can be laid out as a grid:

```
            b=1 Asha   b=2 Ben   b=3 Chen   b=4 Dev
a=1 Asha      self      PAIR      PAIR       PAIR
a=2 Ben       mirror    self      PAIR       PAIR
a=3 Chen      mirror    mirror    self       PAIR
a=4 Dev       mirror    mirror    mirror     self
```

- **self** (the diagonal): a row paired with itself, such as (Asha, Asha).
- **PAIR** (above the diagonal): each pair of different rows, once.
- **mirror** (below the diagonal): the same pairs with the two sides swapped. (Ben, Asha) is the mirror of (Asha, Ben).

| Join Condition | Cells Kept | Rows | (Asha, Asha) | (Asha, Ben) | (Ben, Asha) |
|---|---|---|---|---|---|
| None | All | 16 | Yes | Yes | Yes |
| `a.id <> b.id` | PAIR and mirror | 12 | No | Yes | Yes |
| `a.id < b.id` | PAIR only | 6 | No | Yes | No |

`a.id < b.id` works for two reasons. An id is never less than itself, so the diagonal goes. Of two different ids exactly one is smaller, so only one ordering of each pair survives.

```sql
SELECT a.name, b.name
FROM customers a
JOIN customers b ON a.id < b.id;   -- 6 pairs: 4 × 3 / 2
```

Use `<` when (Asha, Ben) and (Ben, Asha) mean the same thing (match pairs, customers in the same city). Use `<>` when order matters, such as who can message whom, where Asha → Ben is not the same as Ben → Asha.

## How Row Counts Multiply

### The Rule

A join does not attach one value to each left row. For each left row, it writes one output row per matching right row. If a row has no match, an inner join writes nothing for it, and an outer join writes one row padded with NULLs.

Counting `customers LEFT JOIN orders` one customer at a time:

| Customer | Matching Orders | Rows Written |
|---|---|---|
| Asha | 101, 102 | 2 |
| Ben | 103 | 1 |
| Chen | None | 1 (padded) |
| Dev | None | 1 (padded) |
| **Total** | | **5** |

An inner join writes 2 + 1 + 0 + 0 = 3 rows. Every join type follows from this count:

| Join | Output Rows |
|---|---|
| `INNER JOIN` | Add up the number of matches of every left row |
| `LEFT JOIN` | The same, but a left row with 0 matches still counts as 1 |
| `FULL OUTER JOIN` | The `LEFT JOIN` count, plus 1 for each right row with no match |
| `CROSS JOIN` | Every left row matches every right row: L × R |

### Grain: What One Row Stands For

Before the join, one row of `customers` stands for one customer. After joining `orders`, one output row stands for one order, and Asha's name is copied onto both of her order rows.

This change is expected. It only gives a wrong answer when you then add up something that belongs to the customer, because Asha now appears twice.

How a join changes the grain depends on how many matches each row can have:

- **Many-to-one** (`orders` joined to `customers`): many orders can share one customer (Asha has two), but each order finds at most one customer. So each order row produces at most one output row, and the grain stays one row per order.
- **One-to-many** (`customers` joined to `orders`): the same relationship seen from the other side. Each customer finds all of their orders and repeats once per order, so the grain changes from one row per customer to one row per order.

The name counts both sides: "many-to-one" means many rows on the left can point to the same row on the right, and each left row points to at most one. Only the second half decides the row count. That is why one-to-one (each user has exactly one profile) also keeps the grain.

### The Fan-Out Trap

The trap appears when two one-to-many tables are joined to the same row. Add a `tickets` table in which Asha has 3 support tickets (ids 1, 2, 3).

```sql
-- Wrong
SELECT c.name, SUM(o.amount) AS total, COUNT(t.id) AS tickets
FROM customers c
JOIN orders  o ON o.customer_id = c.id
JOIN tickets t ON t.customer_id = c.id
GROUP BY c.name;
```

Follow Asha through the two joins:

1. After `JOIN orders`: 2 rows, one for order 101 and one for order 102.
2. After `JOIN tickets`: each of those 2 rows matches all 3 of Asha's tickets, so 2 × 3 = 6 rows.

| name | order_id | amount | ticket_id |
|---|---|---|---|
| Asha | 101 | 500 | 1 |
| Asha | 101 | 500 | 2 |
| Asha | 101 | 500 | 3 |
| Asha | 102 | 300 | 1 |
| Asha | 102 | 300 | 2 |
| Asha | 102 | 300 | 3 |

Nothing in the query links an order to a ticket. Both link only to Asha, so the database pairs every order with every ticket: in effect, a cross join of Asha's orders with Asha's tickets.

`GROUP BY` then adds up these 6 rows:

| | Query Result | Correct Value | Why |
|---|---|---|---|
| `SUM(o.amount)` | 2400 | 800 | Each order appears 3 times, once per ticket: 500 × 3 + 300 × 3 |
| `COUNT(t.id)` | 6 | 3 | Each ticket appears 2 times, once per order |

### Fixing The Fan-Out

Reduce each child table to one row per customer before joining it. Then each join is many-to-one, and Asha's row is joined 1 × 1 × 1 times:

```sql
SELECT c.name, o.total, t.tickets
FROM customers c
JOIN (SELECT customer_id, SUM(amount) AS total
      FROM orders GROUP BY customer_id) o ON o.customer_id = c.id
JOIN (SELECT customer_id, COUNT(*) AS tickets
      FROM tickets GROUP BY customer_id) t ON t.customer_id = c.id;
-- Asha | 800 | 3
```

The first subquery turns Asha's 2 orders into one row (total 800), and the second turns her 3 tickets into one row (3 tickets), so there is nothing left to multiply. Only Asha appears because she is the only customer with tickets. Subqueries in `FROM` are covered in `sql/querying/subqueries-and-ctes.md`.

`DISTINCT` inside the aggregate is not a general fix. `COUNT(DISTINCT t.id)` does repair the ticket count, because ticket ids are unique. `SUM(DISTINCT o.amount)` removes repeated values, not repeated orders: if Asha's two orders were both 300, it would add 300 only once.

> [!TIP]
> Before writing a join, say the grain out loud: "one row per customer" or "one row per order". After each join, ask whether the grain changed. If it did and you then `SUM` or `COUNT`, check for double counting.

## Semi-Join And Anti-Join

Some questions ask a yes/no question about each row of one table, answered by looking in another table:

- **Semi-join:** "Does this customer have at least one order?" Keep the customer, once, if yes.
- **Anti-join:** "Does this customer have no orders?" Keep the customer if yes.

These are names for the question, not SQL keywords. The answer has only `customers` columns, and each customer appears at most once.

### Why A Plain Join Gives The Wrong Shape

`customers JOIN orders` writes one row per matching order (the rule in the previous section), so "customers who placed an order" comes out as Asha, Asha, Ben. Adding `DISTINCT` hides the duplicate, but it builds the duplicates first and then removes them, and it would also merge two different customers who happen to share a name.

### Semi-Join With EXISTS

`EXISTS` runs the subquery for each customer and asks one question: did it return at least one row?

```sql
SELECT c.name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
);
-- Asha, Ben
```

| Customer | Subquery Returns | `EXISTS` | Kept? |
|---|---|---|---|
| Asha | Orders 101, 102 | TRUE | Yes, once |
| Ben | Order 103 | TRUE | Yes |
| Chen | No rows | FALSE | No |
| Dev | No rows | FALSE | No |

Asha has two orders but appears once, because `EXISTS` only answers yes or no. `SELECT 1` is a convention: `EXISTS` never looks at the selected value, only at whether a row came back. `WHERE c.id IN (SELECT customer_id FROM orders)` gives the same answer.

### Anti-Join With NOT EXISTS

The same check, keeping the rows where the answer is FALSE:

```sql
SELECT c.name
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
);
-- Chen, Dev
```

Guest order 105 (NULL `customer_id`) causes no trouble. For Chen, the subquery tests order 105 with `NULL = 3`, which is UNKNOWN, so order 105 is not returned. The subquery returns no rows, and `NOT EXISTS` is TRUE. A NULL row simply fails to match.

### Anti-Join With LEFT JOIN And IS NULL

This reuses the `LEFT JOIN` output from Outer Joins, where Chen and Dev were the only rows with padded order columns:

```sql
SELECT c.name
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.id IS NULL;
-- Chen, Dev
```

Test a column that can never be NULL in a real match, such as the order's primary key `o.id`: if it is NULL, the row must be padding. Testing `o.amount IS NULL` would also keep a customer whose real order happens to store a NULL amount.

### Anti-Join With NOT IN, And Its NULL Trap

```sql
SELECT c.name
FROM customers c
WHERE c.id NOT IN (SELECT customer_id FROM orders);
-- 0 rows
```

The subquery returns the list (1, 1, 2, 5, NULL), and `NOT IN` asks: is this customer's id different from every value in the list?

| Customer | Comparisons | Result | Kept? |
|---|---|---|---|
| Asha (1) | `1 <> 1` is FALSE | FALSE | No (correct) |
| Chen (3) | `3 <> 1`, `3 <> 2`, `3 <> 5` are TRUE; `3 <> NULL` is UNKNOWN | UNKNOWN | No (wrong) |
| Dev (4) | `4 <> 1`, `4 <> 2`, `4 <> 5` are TRUE; `4 <> NULL` is UNKNOWN | UNKNOWN | No (wrong) |

`3 <> NULL` is UNKNOWN because NULL means "unknown value", and that value might be 3. So SQL cannot promise that Chen's id is different from every value in the list, and `WHERE` drops the row. The same happens to every customer without an order, so the result is empty.

Compare this with `NOT EXISTS`: there, the NULL row just fails to match and is ignored. In `NOT IN`, it makes the whole answer UNKNOWN. `IN` does not have this problem: `1 IN (1, NULL)` is TRUE, because one TRUE comparison is enough.

> [!WARNING]
> One NULL in a `NOT IN` subquery empties the result. Use `NOT IN` only on a column that cannot be NULL, or add `WHERE customer_id IS NOT NULL` inside the subquery. In an interview, default to `NOT EXISTS`.

### Choosing An Anti-Join

| Form | NULL In The Subquery | Notes |
|---|---|---|
| `NOT EXISTS` | Correct | Default choice. Reads as the question itself |
| `LEFT JOIN ... IS NULL` | Correct | Test the right table's primary key or join column |
| `NOT IN` | Returns no rows | Safe only on a column that cannot be NULL |

A fourth option, `EXCEPT`, is covered in the next section.

## UNION Vs UNION ALL

Joins combine tables side by side (more columns). Set operations stack query results on top of each other (more rows).

```sql
SELECT id FROM customers          -- 1, 2, 3, 4
UNION ALL
SELECT customer_id FROM orders;   -- 1, 1, 2, 5, NULL
-- 9 rows: everything, duplicates kept

SELECT id FROM customers
UNION
SELECT customer_id FROM orders
ORDER BY id;
-- 1, 2, 3, 4, 5, NULL: duplicates removed
```

- `UNION` removes duplicate rows from the combined result, which costs a sort or hash. `UNION ALL` just appends. Use `UNION ALL` unless you need deduplication, and decide on purpose: counting with `UNION` by mistake silently collapses rows (LC 602 below).
- Like `DISTINCT`, set operations treat NULLs as equal, so there is one NULL in the `UNION` output.
- Both queries need the same number of columns, with compatible types, matched by position, not by name. Output column names come from the first query.
- A trailing `ORDER BY` or `LIMIT` applies to the combined result. To sort or limit one branch, wrap that branch in parentheses.

The other two set operations follow the same rules:

| Operation | Returns |
|---|---|
| `INTERSECT` | Rows present in both results |
| `EXCEPT` | Rows in the first result that are not in the second |

`SELECT id FROM customers EXCEPT SELECT customer_id FROM orders` returns 3 and 4. `EXCEPT` compares whole rows and treats NULLs as equal, so it does not fall into the `NOT IN` trap. The catch is that it can only return the columns it compares: here it gives ids, and you need another join to get the names.

## Problems

**Problem 1: 577. Employee Bonus** · [LeetCode](https://leetcode.com/problems/employee-bonus/) · Easy

**Brute Force:** `JOIN Bonus ... WHERE b.bonus < 1000`. Wrong: an inner join drops employees with no bonus row, but the problem wants them reported with a NULL bonus. The opposite mistake, a left join with `b.bonus < 1000` in `ON`, keeps everyone, including Thomas, whose bonus is 2000, shown with NULL.

<details>
<summary>Hint 1</summary>
Some employees have no bonus row at all. Which join keeps them?
</details>

<details>
<summary>Hint 2</summary>
After that join, what value does the bonus column hold for those employees, and how does `< 1000` treat it?
</details>

<details>
<summary>Solution</summary>

```sql
SELECT e.name, b.bonus
FROM Employee e
LEFT JOIN Bonus b ON b.empId = e.empId
WHERE b.bonus < 1000
   OR b.bonus IS NULL;
```

**Why this works:** The left join keeps every employee, padding the bonus with NULL when there is no bonus row. The filter belongs in `WHERE` here, because the goal is to remove whole employees (those with a bonus of 1000 or more), not just to stop their bonus from matching. `NULL < 1000` is UNKNOWN, so the `IS NULL` branch keeps the employees without a bonus.
</details>

**Problem 2: 181. Employees Earning More Than Their Managers** · [LeetCode](https://leetcode.com/problems/employees-earning-more-than-their-managers/) · Easy

**Brute Force:** For each employee, a correlated subquery looks up the manager's salary: `WHERE salary > (SELECT salary FROM Employee m WHERE m.id = e.managerId)`. Correct, but without an index on `id` the inner lookup scans the table once per employee: O(n²).

<details>
<summary>Hint 1</summary>
Each row needs to be compared with another row of the same table. How can one query see both rows side by side?
</details>

<details>
<summary>Hint 2</summary>
Give the table two aliases, one for the employee and one for the manager. Which column links them?
</details>

<details>
<summary>Solution</summary>

```sql
SELECT e.name AS "Employee"
FROM Employee e
JOIN Employee m ON m.id = e.managerId
WHERE e.salary > m.salary;
```

**Why this works:** The self join puts each employee next to their manager in one row, so the salary comparison becomes an ordinary `WHERE`. An inner join is right here: employees without a manager (`managerId` NULL) cannot earn more than a manager, so dropping them is correct. The quoted alias keeps the capital E that the expected output column uses.
</details>

**Problem 3: 197. Rising Temperature** · [LeetCode](https://leetcode.com/problems/rising-temperature/) · Easy

**Brute Force:** Sort by date and compare each row with the row before it (for example with `LAG`). Wrong when dates have gaps: if January 5 is missing, January 6 gets compared with January 4, but the problem asks about the previous calendar day. A correlated subquery per row that looks up yesterday's temperature is correct but O(n²) without an index.

<details>
<summary>Hint 1</summary>
Each row must be compared with the row whose date is exactly one day earlier, which may not exist.
</details>

<details>
<summary>Hint 2</summary>
Join the table to itself. The join condition does not have to be a plain column equality: it can be an expression on the dates.
</details>

<details>
<summary>Solution</summary>

```sql
SELECT w.id
FROM Weather w
JOIN Weather y ON y.recordDate = w.recordDate - 1
WHERE w.temperature > y.temperature;
```

**Why this works:** `y` is "yesterday" for each row `w`. The join matches on calendar dates, not on position, so a day whose previous date is missing finds no partner and is correctly dropped by the inner join. In PostgreSQL, date minus integer is a date, so `w.recordDate - 1` is the previous calendar day.
</details>

**Problem 4: 183. Customers Who Never Order** · [LeetCode](https://leetcode.com/problems/customers-who-never-order/) · Easy

**Brute Force:** For each customer, a correlated subquery counts their orders, and the query keeps customers where the count is 0. Correct, but it counts every order when it only needs to know whether one exists, and without an index on `customerId` it scans `Orders` once per customer: O(C × O).

<details>
<summary>Hint 1</summary>
The question is about the absence of a matching row, not about how many there are.
</details>

<details>
<summary>Hint 2</summary>
Which predicate is TRUE exactly when a subquery returns no rows?
</details>

<details>
<summary>Solution</summary>

```sql
SELECT c.name AS "Customers"
FROM Customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM Orders o
    WHERE o.customerId = c.id
);
```

**Why this works:** `NOT EXISTS` is TRUE when no order references the customer, and it can stop at the first match it finds. `LEFT JOIN Orders o ON o.customerId = c.id WHERE o.id IS NULL` is equally correct. `WHERE c.id NOT IN (SELECT customerId FROM Orders)` passes on LeetCode's data, but it returns no rows if any order has a NULL `customerId`, so `NOT EXISTS` is the safer answer to give in an interview.
</details>

**Problem 5: 1280. Students and Examinations** · [LeetCode](https://leetcode.com/problems/students-and-examinations/) · Easy

**Brute Force:** `Students JOIN Examinations` grouped by student and subject. Wrong: it only produces pairs that have at least one exam, so Bob's Physics row and all of Alex's rows (count 0) are missing. A correlated subquery that counts exams for each student and subject pair gives the right answer, but it scans `Examinations` once per pair: O(S × Sub × E).

<details>
<summary>Hint 1</summary>
The output has one row for every student and every subject, whether or not any exam happened. Where do rows for pairs with no exams come from?
</details>

<details>
<summary>Hint 2</summary>
Build all the pairs first, then attach the exams with a join that keeps pairs without matches. Which `COUNT` gives 0 for a padded row?
</details>

<details>
<summary>Solution</summary>

```sql
SELECT s.student_id, s.student_name, sub.subject_name,
       COUNT(e.student_id) AS attended_exams
FROM Students s
CROSS JOIN Subjects sub
LEFT JOIN Examinations e
       ON e.student_id   = s.student_id
      AND e.subject_name = sub.subject_name
GROUP BY s.student_id, s.student_name, sub.subject_name
ORDER BY s.student_id, sub.subject_name;
```

**Why this works:** The cross join creates every student and subject pair (4 × 3 = 12 rows), which sets the output grain. The left join then attaches matching exam rows. Both conditions go in `ON`, because both identify the match, and putting them in `WHERE` would drop the pairs without exams. `COUNT(e.student_id)` skips NULLs, so a padded row counts as 0. `COUNT(*)` counts rows, so it would report 1 for every pair without an exam. Duplicate exam rows each count, which is what "attended exams" means here.
</details>

**Problem 6: 1965. Employees With Missing Information** · [LeetCode](https://leetcode.com/problems/employees-with-missing-information/) · Easy

**Brute Force:** `Employees LEFT JOIN Salaries ... WHERE s.employee_id IS NULL`. Wrong: it finds employees with no salary (2) but misses salaries with no employee row (1), because a left join never shows unmatched right rows.

<details>
<summary>Hint 1</summary>
An id can be missing from either table. Which join keeps unmatched rows from both sides?
</details>

<details>
<summary>Hint 2</summary>
In a row padded on one side, the id lives in only one of the two id columns. Which function picks the non-NULL one?
</details>

<details>
<summary>Solution</summary>

```sql
SELECT COALESCE(e.employee_id, s.employee_id) AS employee_id
FROM Employees e
FULL OUTER JOIN Salaries s ON s.employee_id = e.employee_id
WHERE e.employee_id IS NULL
   OR s.employee_id IS NULL
ORDER BY employee_id;
```

**Why this works:** The full outer join keeps both kinds of unmatched rows, and the `WHERE` keeps only those (a row where either side is padded). `COALESCE` returns its first non-NULL argument, so it picks the id from whichever side exists. `ORDER BY employee_id` refers to the output alias, because PostgreSQL matches a bare `ORDER BY` name against output columns first.
</details>

**Problem 7: 602. Friend Requests II: Who Has the Most Friends** · [LeetCode](https://leetcode.com/problems/friend-requests-ii-who-has-the-most-friends/) · Medium

**Brute Force:** For each person, count rows where they are the requester plus rows where they are the accepter, with two correlated subqueries, then take the maximum. Correct, but it needs a separate list of all people to start from, and it scans the table twice per person: O(n²).

<details>
<summary>Hint 1</summary>
A person's friends are spread across two columns. Can you turn the table into one column of ids where each friendship appears once for each side?
</details>

<details>
<summary>Hint 2</summary>
When stacking the two columns, think about whether repeated ids should survive.
</details>

<details>
<summary>Solution</summary>

```sql
SELECT id, COUNT(*) AS num
FROM (
    SELECT requester_id AS id FROM RequestAccepted
    UNION ALL
    SELECT accepter_id FROM RequestAccepted
) ids
GROUP BY id
ORDER BY num DESC
LIMIT 1;
```

**Why this works:** Every accepted request is one friendship for each of its two people, so stacking both columns gives one row per (person, friendship), and counting rows per id gives the friend count. `UNION ALL` is required: `UNION` would collapse each person's repeated id into one row, and every count would be 1. The column name `id` comes from the first branch. `LIMIT 1` is safe only because the problem guarantees a single winner.
</details>

### Follow-Up: Several People Tie For The Most Friends

`LIMIT 1` returns one of the tied people and drops the rest. Instead, compute the counts once and keep every id whose count equals the maximum. This uses a CTE (covered in `sql/querying/subqueries-and-ctes.md`); `RANK()` from `sql/querying/window-functions.md` is the other standard answer.

```sql
WITH friends AS (
    SELECT id, COUNT(*) AS num
    FROM (
        SELECT requester_id AS id FROM RequestAccepted
        UNION ALL
        SELECT accepter_id FROM RequestAccepted
    ) ids
    GROUP BY id
)
SELECT id, num
FROM friends
WHERE num = (SELECT MAX(num) FROM friends);
```

With an extra accepted request (1, 4) added to the sample, persons 1 and 3 both have 3 friends, and both are returned.

## References

- [PostgreSQL Documentation: Table Expressions](https://www.postgresql.org/docs/current/queries-table-expressions.html): joined tables, the difference between `ON` and `WHERE` in outer joins, `USING`, and `NATURAL`
- [PostgreSQL Documentation: Combining Queries](https://www.postgresql.org/docs/current/queries-union.html): `UNION`, `INTERSECT`, `EXCEPT`, and the `ALL` variants
- [PostgreSQL Documentation: Subquery Expressions](https://www.postgresql.org/docs/current/functions-subquery.html): `EXISTS`, `IN`, and why `NOT IN` returns NULL when the subquery contains a NULL and no equal value