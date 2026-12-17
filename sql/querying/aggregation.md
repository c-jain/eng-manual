---
Status: 🌳 Evergreen
Created: 2026-12-18
Last Updated: 2026-12-18
---

# Aggregation

## Table Of Contents

1. [Sample Table](#sample-table)
2. [How GROUP BY Works](#how-group-by-works)
3. [WHERE Vs HAVING](#where-vs-having)
4. [The COUNT Family](#the-count-family)
5. [Aggregates And NULL](#aggregates-and-null)
6. [Conditional Aggregation](#conditional-aggregation)
7. [Relational Division](#relational-division)
8. [Ratios, Rounding, And Casting](#ratios-rounding-and-casting)
9. [Problems](#problems)
10. [References](#references)

## Sample Table

Every example in the concept sections runs on this table, plus a three-row `products` table (`pen`, `book`, `bag`) used in Relational Division.

`orders`:

| id | customer | product | status | amount |
|---|---|---|---|---|
| 1 | Asha | pen | delivered | 500 |
| 2 | Asha | book | delivered | 300 |
| 3 | Asha | pen | cancelled | 200 |
| 4 | Ben | pen | delivered | 400 |
| 5 | Ben | bag | returned | NULL |
| 6 | Ben | book | delivered | 150 |
| 7 | Chen | book | cancelled | 100 |
| 8 | NULL | bag | delivered | 250 |

Three rows are there on purpose:

- Asha bought `pen` twice, so counting rows and counting products give different answers for her.
- Order 5 has a NULL `amount`, so `COUNT(*)` and `COUNT(amount)` disagree.
- Order 8 is a guest checkout with a NULL `customer`, so NULL shows up as a group key.

## How GROUP BY Works

`GROUP BY` puts rows with the same key into one bucket, then writes exactly one output row per bucket. An aggregate function (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) reads all the rows in a bucket and returns one value.

```
orders (8 rows)                     GROUP BY customer             output (4 rows)

Asha | 500                          Asha: 500, 300, 200      ->   Asha | 3 | 1000
Asha | 300                          Ben:  400, NULL, 150     ->   Ben  | 3 |  550
Asha | 200                          Chen: 100                ->   Chen | 1 |  100
Ben  | 400                          NULL: 250                ->   NULL | 1 |  250
...
```

```sql
SELECT customer, COUNT(*) AS orders, SUM(amount) AS total
FROM orders
GROUP BY customer;
```

The output grain changes from one row per order to one row per customer. Say the new grain out loud before writing the `SELECT` list, because it decides what the list may contain.

### What SELECT May Contain

After grouping, each output row stands for a whole bucket. A column can appear in `SELECT` only if it has a single value per bucket:

| Expression | Allowed? | Why |
|---|---|---|
| `customer` | Yes | It is the group key, so it is the same for every row in the bucket |
| `COUNT(*)`, `SUM(amount)` | Yes | An aggregate turns the bucket into one value |
| `status` | No | Asha's bucket holds `delivered` and `cancelled`; there is no single answer |

```sql
SELECT customer, status FROM orders GROUP BY customer;
-- ERROR: column "orders.status" must appear in the GROUP BY clause
--        or be used in an aggregate function
```

The rule to follow: every column in `SELECT` that is not inside an aggregate must also be in `GROUP BY`.

### Small Rules Worth Knowing

- **NULL keys form one group.** `NULL = NULL` is UNKNOWN in `WHERE`, but `GROUP BY` treats all NULL keys as the same bucket. That is why the guest order appears as one row with a NULL `customer`.
- **Group by an expression by repeating it.** To count orders per `UPPER(product)`, write the same `UPPER(product)` in both `SELECT` and `GROUP BY`.
- **`SELECT DISTINCT customer` is `GROUP BY customer` with no aggregates.** Pick `DISTINCT` when you only want unique values, and `GROUP BY` when you want to compute something per value.
- **Aggregates cannot be nested in one level.** `MAX(COUNT(*))` fails with `aggregate function calls cannot be nested`. Compute the counts first in a subquery, then take the maximum (see `sql/querying/subqueries-and-ctes.md`).

If the input to `GROUP BY` came from a join, check the grain first: a one-to-many join repeats rows, and `SUM` then double counts. The fan-out trap and its fix are in `sql/querying/joins.md`.

## WHERE Vs HAVING

`WHERE` filters rows before grouping. `HAVING` filters groups after aggregation. `sql/fundamentals/query-execution-order.md` covers why `WHERE COUNT(*) > 1` errors; this section covers the less obvious difference: which questions each one can answer.

```sql
SELECT customer, SUM(amount) AS total
FROM orders
WHERE status = 'delivered'      -- 1. drop non-delivered rows
GROUP BY customer               -- 2. group what is left
HAVING SUM(amount) > 300;       -- 3. drop small groups
-- Asha 800, Ben 550
```

Both filters are needed here and they do different jobs. Moving the status filter into `HAVING` is not possible, because after grouping there is no single `status` per customer to compare.

The harder case is a question about every row of a group: "customers with no cancelled order".

```sql
-- Wrong: removes the cancelled rows, then groups whatever is left
SELECT customer
FROM orders
WHERE status <> 'cancelled'
GROUP BY customer;
-- Asha, Ben, NULL

-- Right: keeps the whole group, then counts the cancelled rows in it
SELECT customer
FROM orders
GROUP BY customer
HAVING SUM(CASE WHEN status = 'cancelled' THEN 1 ELSE 0 END) = 0;
-- Ben, NULL
```

The wrong query returns Asha. `WHERE` deleted her cancelled order before grouping, so her remaining two delivered rows look clean. `WHERE` judges one row at a time and can never see the other rows of the group.

> [!IMPORTANT]
> A condition about a single row ("this order is delivered") goes in `WHERE`. A condition about the group as a whole ("no order is cancelled", "at least 2 orders", "all sales in Q1") goes in `HAVING`. If the question says "only", "all", "never", or "every", it is almost always a `HAVING` question.

## The COUNT Family

| Expression | Counts | Whole Table |
|---|---|---|
| `COUNT(*)` | Rows | 8 |
| `COUNT(amount)` | Rows where `amount` is not NULL | 7 |
| `COUNT(DISTINCT customer)` | Different non-NULL values of `customer` | 3 |
| `COUNT(DISTINCT product)` | Different non-NULL values of `product` | 3 |

Per customer, the three counts tell different stories:

| customer | `COUNT(*)` | `COUNT(amount)` | `COUNT(DISTINCT product)` |
|---|---|---|---|
| Asha | 3 | 3 | 2 |
| Ben | 3 | 2 | 3 |
| Chen | 1 | 1 | 1 |
| NULL | 1 | 1 | 1 |

Pick by the question's noun:

- "How many orders" counts rows: `COUNT(*)`.
- "How many orders have an amount" counts non-NULL values: `COUNT(amount)`.
- "How many products did they buy" counts different things: `COUNT(DISTINCT product)`. Asha has 3 orders but only 2 products.

`COUNT(*)` never returns NULL and never skips a row, even a row where every column is NULL. That is why a row padded by an outer join counts as 1 under `COUNT(*)` and 0 under `COUNT(right_table.column)`, as in `sql/querying/joins.md` Problem 5.

> [!TIP]
> Read `COUNT(x)` as "count the rows where `x` is not NULL". Then `COUNT(*)` is the special case where the condition is always true, and `COUNT(DISTINCT x)` adds "and count each value once".

## Aggregates And NULL

Every aggregate except `COUNT(*)` skips NULL inputs. For Ben, whose amounts are 400, NULL, 150:

| Expression | Value | What It Did |
|---|---|---|
| `SUM(amount)` | 550 | Added the two non-NULL values |
| `AVG(amount)` | 275 | 550 / 2, so the NULL is not in the denominator |
| `SUM(amount)::numeric / COUNT(*)` | 183.33 | 550 / 3, treating the NULL as 0 |

Neither average is wrong in general. `AVG` answers "average of the known amounts". If the question treats a missing amount as zero, write `SUM / COUNT(*)` or `AVG(COALESCE(amount, 0))`.

### Empty Input

When no rows reach an aggregate, only `COUNT` returns 0. `SUM`, `AVG`, `MIN`, and `MAX` return NULL:

```sql
SELECT COUNT(*), SUM(amount), AVG(amount), MAX(amount)
FROM orders
WHERE status = 'lost';
-- 0 | NULL | NULL | NULL
```

Wrap the aggregate in `COALESCE` when the expected answer is 0: `COALESCE(SUM(amount), 0)`.

Whether you get a row at all depends on `GROUP BY`:

| Query Shape | Rows Returned When `WHERE` Matches Nothing |
|---|---|
| Aggregate with no `GROUP BY` | Exactly 1 row (the whole table is one group, even when empty) |
| Aggregate with `GROUP BY` | 0 rows (there are no keys, so there are no groups) |

This is why "return 0 for products with no sales" cannot be solved by `COALESCE` alone: with `GROUP BY` the product has no row to put the 0 in. The row has to come from an outer join, and the 0 from `COALESCE` (Problem 6).

## Conditional Aggregation

Conditional aggregation counts or adds only the rows that match a condition, while still grouping all rows. It is how one query produces several filtered numbers side by side:

```sql
SELECT customer,
       COUNT(*)                                                   AS orders,
       SUM(CASE WHEN status = 'delivered' THEN 1 ELSE 0 END)      AS delivered,
       SUM(CASE WHEN status = 'delivered' THEN amount ELSE 0 END) AS delivered_amount
FROM orders
GROUP BY customer;
```

| customer | orders | delivered | delivered_amount |
|---|---|---|---|
| Asha | 3 | 2 | 800 |
| Ben | 3 | 2 | 550 |
| Chen | 1 | 0 | 0 |
| NULL | 1 | 1 | 250 |

A `WHERE status = 'delivered'` would have produced the last column but lost the `orders` column and dropped Chen entirely.

Two ways to count matching rows, both giving the `delivered` column above:

| Form | How It Works |
|---|---|
| `SUM(CASE WHEN cond THEN 1 ELSE 0 END)` | Turns each row into 1 or 0, then adds |
| `COUNT(CASE WHEN cond THEN 1 END)` | No `ELSE`, so non-matching rows become NULL, which `COUNT` skips |

> [!WARNING]
> `COUNT(CASE WHEN cond THEN 1 ELSE 0 END)` counts every row, because 0 is not NULL. With `COUNT` there must be no `ELSE`; with `SUM` the `ELSE 0` is what makes it work. Pick one form and use it everywhere: `SUM(CASE ... ELSE 0 END)` is the one interviewers see most.

### Rates: AVG Of A Condition

The share of rows matching a condition is the average of a 1/0 column:

```sql
SELECT customer,
       AVG(CASE WHEN status = 'delivered' THEN 1 ELSE 0 END) AS delivery_rate
FROM orders
GROUP BY customer;
-- Asha 0.67, Ben 0.67, Chen 0.00, NULL 1.00
```

Here the `ELSE 0` matters. Without it, non-matching rows become NULL, `AVG` skips them, and the rate comes out as 1 for every customer with a delivered order and NULL for the rest. When the condition itself is NULL (for example on a row padded by an outer join), `CASE` also sends it to `ELSE`, so the row counts as 0 (Problem 7).

## Relational Division

Relational division answers "for all" questions: customers who bought every product, students who passed every exam, employees who worked on every project. The name comes from it being the reverse of a cross join: `customers × products` builds all pairs, and division asks which customers appear paired with all products.

The SQL shape is: group by the thing you want, count the different things it is paired with, and compare with the total.

```sql
-- Wrong: counts rows, so a repeated purchase fakes a full set
SELECT customer
FROM orders
GROUP BY customer
HAVING COUNT(*) = (SELECT COUNT(*) FROM products);
-- Asha, Ben

-- Right: counts different products
SELECT customer
FROM orders
GROUP BY customer
HAVING COUNT(DISTINCT product) = (SELECT COUNT(*) FROM products);
-- Ben
```

Asha has 3 rows (`pen`, `book`, `pen`) and there are 3 products, so `COUNT(*)` lets her through with only 2 different products. `(SELECT COUNT(*) FROM products)` is a scalar subquery: it runs once and returns a single number, here 3. Subqueries are covered fully in `sql/querying/subqueries-and-ctes.md`.

Two conditions make the count comparison correct:

- Every product in `orders` must exist in `products`. If an order could reference a product outside the list, count only the listed ones (join to `products` first).
- NULL products must not count. `COUNT(DISTINCT product)` already skips them.

## Ratios, Rounding, And Casting

Most "rate", "percentage", and "average price" questions fail on arithmetic, not on SQL logic.

### Integer Division

In PostgreSQL, dividing two integers truncates toward zero:

| Expression | Result |
|---|---|
| `7 / 2` | `3` |
| `-7 / 2` | `-3` |
| `7.0 / 2` | `3.5000000000000000` |
| `7::numeric / 2` | `3.5000000000000000` |

`COUNT` returns `bigint` and `SUM` of an integer column returns `bigint`, so `SUM(CASE ... THEN 1 ELSE 0 END) / COUNT(*)` is integer division and gives 0 for every rate below 1. Make one side numeric before dividing:

```sql
100.0 * matching / total       -- the 100.0 makes the product numeric first
matching::numeric / total      -- cast the numerator
```

The cast must happen before the division. `(matching / total)::numeric` casts an integer that is already truncated.

`AVG` of an integer column returns `numeric`, so `AVG` does not have this problem, but `AVG(a / b)` with two integer columns still divides each row as integers before averaging (Problem 5).

### ROUND Needs Numeric

`ROUND(value, places)` exists only for `numeric`. On a `double precision` (float) value it errors:

```sql
SELECT ROUND(AVG(amount)::float, 2);
-- ERROR: function round(double precision, integer) does not exist
```

Cast to `numeric` first: `ROUND(x::numeric, 2)`. This comes up with LeetCode columns declared as `float` (Problem 4).

On `numeric`, a value exactly halfway rounds away from zero: `ROUND(0.125, 2)` is `0.13`.

### Division By Zero

Dividing by 0 raises an error in PostgreSQL (`ERROR: division by zero`); it does not return NULL. A denominator built from data, such as `SUM(units)` or a count of matching rows, can be 0. Wrap it in `NULLIF(denominator, 0)`, which returns NULL when the value is 0, so the division gives NULL instead of failing. Add `COALESCE(..., 0)` if the answer for that case should be 0 (Problem 6). `COUNT(*)` per group is never 0, because a group exists only if it has at least one row.

### Order Of Operations

Round once, at the end. Rounding inside the aggregate (`AVG(ROUND(x, 2))`) rounds every row and the errors add up.

```sql
ROUND(100.0 * SUM(CASE WHEN status = 'delivered' THEN 1 ELSE 0 END) / COUNT(*), 2)
--    ^ numeric first       ^ count matching rows                     ^ total  ^ round last
```

## Problems

**Problem 1: 182. Duplicate Emails** · [LeetCode](https://leetcode.com/problems/duplicate-emails/) · Easy

**Brute Force:** Self-join `Person` on equal email and different id, then `SELECT DISTINCT email`. Correct, but every pair of duplicates produces a row: an email that appears k times produces k × (k − 1) rows before `DISTINCT` removes them, so the work is O(n²) in the worst case (every email the same). Forgetting `DISTINCT` returns the email k × (k − 1) times.

<details>
<summary>Hint 1</summary>
Instead of comparing rows with each other, put all rows with the same email together.
</details>

<details>
<summary>Hint 2</summary>
Once the rows are grouped by email, what number tells you an email is repeated, and in which clause can you filter on it?
</details>

<details>
<summary>Solution</summary>

```sql
SELECT email AS "Email"
FROM Person
GROUP BY email
HAVING COUNT(*) > 1;
```

**Why this works:** Grouping by email gives one row per different email, and `COUNT(*)` is how many people share it. The filter is on the group's size, so it belongs in `HAVING`; `WHERE` runs before groups exist. Each duplicate email appears once in the output without needing `DISTINCT`, because `GROUP BY` already makes the key unique. The quoted alias keeps the capital E of the expected column name.
</details>

**Problem 2: 2356. Number of Unique Subjects Taught by Each Teacher** · [LeetCode](https://leetcode.com/problems/number-of-unique-subjects-taught-by-each-teacher/) · Easy

**Brute Force:** `COUNT(*)` per teacher. Wrong: teacher 1 teaches subject 2 in two departments, which is two rows, so the answer is 3 instead of 2.

<details>
<summary>Hint 1</summary>
One subject can appear on several rows for the same teacher. What exactly is being counted: rows, or something else?
</details>

<details>
<summary>Hint 2</summary>
Which form of `COUNT` counts each value only once?
</details>

<details>
<summary>Solution</summary>

```sql
SELECT teacher_id, COUNT(DISTINCT subject_id) AS cnt
FROM Teacher
GROUP BY teacher_id;
```

**Why this works:** The table's grain is one row per (subject, department), but the question's grain is one count of subjects per teacher. `COUNT(DISTINCT subject_id)` collapses the repeated subject before counting. The key `(subject_id, dept_id)` tells you duplicates of `subject_id` are possible, which is the signal to reach for `DISTINCT`.
</details>

**Problem 3: 1084. Sales Analysis III** · [LeetCode](https://leetcode.com/problems/sales-analysis-iii/) · Easy

**Brute Force:** Join `Sales` to `Product`, keep sales `WHERE sale_date BETWEEN '2019-01-01' AND '2019-03-31'`, and return the distinct products. Wrong: G4 sold in February and in June. `WHERE` removes the June sale first, so G4 looks like a Q1-only product. A correct but slow version checks each product with a correlated subquery for any sale outside Q1, scanning `Sales` once per product.

<details>
<summary>Hint 1</summary>
"Only sold in Q1" is a statement about all of a product's sales, not about any one sale. Which clause can look at all the sales of a product together?
</details>

<details>
<summary>Hint 2</summary>
If every sale of a product falls inside a date range, what must be true of the product's earliest and latest sale dates?
</details>

<details>
<summary>Solution</summary>

```sql
SELECT p.product_id, p.product_name
FROM Product p
JOIN Sales s ON s.product_id = p.product_id
GROUP BY p.product_id, p.product_name
HAVING MIN(s.sale_date) >= '2019-01-01'
   AND MAX(s.sale_date) <= '2019-03-31';
```

**Why this works:** All of a product's sales are inside the range exactly when its earliest sale is not before the start and its latest is not after the end, so two aggregates check every row at once. The inner join drops products with no sales at all, which is correct because they were not sold in Q1. `product_name` is in `GROUP BY` because every non-aggregated column in `SELECT` must be.

**Alternative: count the sales outside Q1, then join.**

```sql
SELECT p.product_id, p.product_name
FROM Product p
JOIN (
    SELECT product_id
    FROM Sales
    GROUP BY product_id
    HAVING SUM(CASE WHEN sale_date < '2019-01-01' OR sale_date > '2019-03-31'
                    THEN 1 ELSE 0 END) = 0
) AS t ON t.product_id = p.product_id;
```

This keeps a product when none of its sales falls outside Q1. Counting the rows that break a rule works for any "only" condition, not just date ranges. It also groups `Sales` down to one row per product before joining, so the join cannot repeat rows and `product_name` does not need to be in `GROUP BY`.

The `CASE` condition is `sale_date NOT BETWEEN '2019-01-01' AND '2019-03-31'` written out. `BETWEEN` includes both ends (`>= start AND <= end`), so its opposite uses strict signs joined by `OR`: before the first day, or after the last day. Two slips are easy here. With `<=` and `>=`, sales on 2019-01-01 or 2019-03-31 count as outside Q1. With `AND` instead of `OR`, no date can be both before January and after March, so nothing counts as outside and every product passes.
</details>

**Problem 4: 1661. Average Time of Process per Machine** · [LeetCode](https://leetcode.com/problems/average-time-of-process-per-machine/) · Easy

**Brute Force:** For each `start` row, a correlated subquery looks up the matching `end` timestamp. Correct, but it scans the table once per process: O(n²) without an index. A self-join of start rows to end rows on `(machine_id, process_id)` fixes the cost and is a fine answer.

<details>
<summary>Hint 1</summary>
Each process has two rows. Can you get end minus start without putting the two rows side by side?
</details>

<details>
<summary>Hint 2</summary>
Give the start timestamp a negative sign. What do the two rows of one process add up to? Then divide by the number of processes, not the number of rows.
</details>

<details>
<summary>Solution</summary>

```sql
SELECT machine_id,
       ROUND((SUM(CASE WHEN activity_type = 'end' THEN timestamp ELSE -timestamp END)
              / COUNT(DISTINCT process_id))::numeric, 3) AS processing_time
FROM Activity
GROUP BY machine_id;
```

**Why this works:** For one process, `end + (-start)` is its duration, so the signed sum over a machine is the total time of all its processes in one pass, with no join. The denominator is the number of processes, `COUNT(DISTINCT process_id)`; `AVG` of the signed values would divide by the number of rows (twice as many) and return half the answer. `timestamp` is `float`, so the result is cast to `numeric` before `ROUND`, which has no `double precision, integer` form.

**Alternative: self-join start rows to end rows.**

```sql
SELECT s.machine_id,
       ROUND(AVG(e.timestamp::numeric - s.timestamp::numeric), 3) AS processing_time
FROM Activity s
JOIN Activity e
  ON e.machine_id    = s.machine_id
 AND e.process_id    = s.process_id
 AND s.activity_type = 'start'
 AND e.activity_type = 'end'
GROUP BY s.machine_id;
```

The join puts each process's start and end on one row, so one row is one process and a plain `AVG` of the durations is correct. Each process matches exactly one end row, so the join cannot repeat rows. The conditional aggregation above gets the same answer in one pass over the table without a join, but this version is the more common answer and easier to explain.
</details>

**Problem 5: 1211. Queries Quality and Percentage** · [LeetCode](https://leetcode.com/problems/queries-quality-and-percentage/) · Easy

**Brute Force:** `AVG(rating / position)` and `100 * SUM(CASE ...) / COUNT(*)`. The SQL logic is right, but every value is wrong in PostgreSQL: `rating` and `position` are integers, so `5 / 2` is 2 and `1 / 200` is 0, giving Dog a quality of 2.33 instead of 2.50, and the percentage truncates to 33.00 instead of 33.33.

<details>
<summary>Hint 1</summary>
Both quantities are averages per query name. One averages a per-row ratio; the other is the share of rows matching a condition.
</details>

<details>
<summary>Hint 2</summary>
What does PostgreSQL return for `1 / 200` when both sides are integers, and where must a cast go to prevent it?
</details>

<details>
<summary>Solution</summary>

```sql
SELECT query_name,
       ROUND(AVG(rating::numeric / position), 2) AS quality,
       ROUND(100.0 * SUM(CASE WHEN rating < 3 THEN 1 ELSE 0 END) / COUNT(*), 2) AS poor_query_percentage
FROM Queries
GROUP BY query_name;
```

**Why this works:** Casting `rating` before the division makes each per-row ratio exact, and `AVG` then averages those ratios. The percentage multiplies by `100.0` first, so the whole expression is numeric before dividing by `COUNT(*)`. `ROUND` on `numeric` breaks ties away from zero, which is the rounding the problem asks for.
</details>

**Problem 6: 1251. Average Selling Price** · [LeetCode](https://leetcode.com/problems/average-selling-price/) · Easy

**Brute Force:** `AVG(price)` over the matching price periods. Wrong: it ignores how many units sold at each price, so product 1 gets (5 + 20) / 2 = 12.50 instead of 6.96. Writing the weighted average as `SUM(price * units) / SUM(units)` without a cast is also wrong in PostgreSQL: both sums are integers, so 6.96 truncates to 6.

<details>
<summary>Hint 1</summary>
An average selling price weights each price by the units sold at it. Which two totals does it divide?
</details>

<details>
<summary>Hint 2</summary>
A product with no sales must still appear with 0. Which join keeps it, where must the date condition go so it is not removed again, and what does a sum over nothing return? Also consider a product whose only sales have 0 units.
</details>

<details>
<summary>Solution</summary>

```sql
SELECT p.product_id,
       ROUND(COALESCE(SUM(p.price * u.units)::numeric / NULLIF(SUM(u.units), 0), 0), 2) AS average_price
FROM Prices p
LEFT JOIN UnitsSold u
       ON u.product_id = p.product_id
      AND u.purchase_date BETWEEN p.start_date AND p.end_date
GROUP BY p.product_id;
```

**Why this works:** Each sale joins to the one price period that contains its date (periods do not overlap), so `price * units` is that sale's revenue, and total revenue over total units is the weighted average. The left join keeps products that never sold; the date condition is in `ON` because putting it in `WHERE` would compare NULL dates on those padded rows and drop them. For such a product both sums are NULL, so the division is NULL and `COALESCE` turns it into 0 before rounding. A product whose matching sales all have 0 units has `SUM(u.units)` equal to 0, and dividing by it raises `division by zero`. `NULLIF(SUM(u.units), 0)` turns that 0 into NULL, so the division gives NULL and `COALESCE` reports 0 the same way.
</details>

**Problem 7: 1934. Confirmation Rate** · [LeetCode](https://leetcode.com/problems/confirmation-rate/) · Medium

**Brute Force:** `Signups JOIN Confirmations`, grouped by user, with the rate as the share of confirmed rows. Wrong: the inner join drops user 6, who never requested a confirmation and must appear with 0.00. A correlated subquery per user for the confirmed count and another for the total count is correct but scans `Confirmations` twice per user.

<details>
<summary>Hint 1</summary>
Every signed-up user must appear, including users with no confirmation rows. Which join keeps them?
</details>

<details>
<summary>Hint 2</summary>
The rate is the average of a 1/0 value per confirmation. For a user with no confirmations, the action column is NULL after the join. What must your 1/0 expression return for that row?
</details>

<details>
<summary>Solution</summary>

```sql
SELECT s.user_id,
       ROUND(AVG(CASE WHEN c.action = 'confirmed' THEN 1 ELSE 0 END), 2) AS confirmation_rate
FROM Signups s
LEFT JOIN Confirmations c ON c.user_id = s.user_id
GROUP BY s.user_id;
```

**Why this works:** The left join gives user 6 one padded row with `action` NULL. `NULL = 'confirmed'` is UNKNOWN, and `CASE` sends UNKNOWN to `ELSE`, so that row becomes 0 and the average is 0.00. `AVG` of integers returns `numeric`, so there is no integer division to guard against here.
</details>

**Problem 8: 1045. Customers Who Bought All Products** · [LeetCode](https://leetcode.com/problems/customers-who-bought-all-products/) · Medium

**Brute Force:** For each customer and each product, check that a matching purchase exists, and keep customers with no missing product (a doubly nested `NOT EXISTS`). Correct, and the textbook form of relational division, but hard to write cold and it scans `Customer` for every (customer, product) pair. The tempting shortcut `HAVING COUNT(*) = (SELECT COUNT(*) FROM Product)` is wrong because `Customer` may contain duplicate rows: a customer who bought product 5 twice and product 6 never has 2 rows and passes.

<details>
<summary>Hint 1</summary>
A customer bought every product exactly when the number of different products they bought equals the number of products that exist.
</details>

<details>
<summary>Hint 2</summary>
The table may have duplicate rows. Which count ignores them, and how do you compare a group's count with a single number from another table?
</details>

<details>
<summary>Solution</summary>

```sql
SELECT customer_id
FROM Customer
GROUP BY customer_id
HAVING COUNT(DISTINCT product_key) = (SELECT COUNT(*) FROM Product);
```

**Why this works:** `COUNT(DISTINCT product_key)` counts each product once per customer, so duplicate purchases cannot inflate it. The scalar subquery returns the total number of products once. Comparing the two is valid because `product_key` is a foreign key to `Product`, so a customer cannot have a product outside the list that would make up for a missing one.
</details>

## References

- [PostgreSQL Documentation: Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html): result types of `SUM` and `AVG`, and the note that every aggregate except `COUNT` returns NULL when no rows are selected
- [PostgreSQL Documentation: Aggregate Expressions](https://www.postgresql.org/docs/current/sql-expressions.html#SYNTAX-AGGREGATES): `DISTINCT` inside an aggregate and how NULL inputs are skipped
- [PostgreSQL Documentation: GROUP BY And HAVING](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-GROUP): how rows are grouped and how `HAVING` filters groups
- [PostgreSQL Tutorial: Aggregate Functions](https://www.postgresql.org/docs/current/tutorial-agg.html): why aggregates are not allowed in `WHERE` and how `WHERE` and `HAVING` differ
- [PostgreSQL Documentation: Mathematical Functions And Operators](https://www.postgresql.org/docs/current/functions-math.html): integer division truncating toward zero, and the `round` variants with their tie-breaking rules