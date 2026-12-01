# SQL Interview Prep — Practical Node.js Backend

Practical SQL for backend interviews. Prioritize joins, indexes, transactions, concurrency, and query debugging. Answers are short and use PostgreSQL-style examples unless noted.

## Q1. Primary key vs foreign key? `[Critical]`

**Answer:** A primary key uniquely identifies each row and cannot be NULL. A foreign key references a key in another table and prevents references to rows that do not exist.

```sql
CREATE TABLE users (id BIGINT PRIMARY KEY);
CREATE TABLE orders (
  id BIGINT PRIMARY KEY,
  user_id BIGINT REFERENCES users(id)
);
```

## Q2. What is the difference between PRIMARY KEY and UNIQUE?

**Answer:** Both enforce uniqueness. A table has one primary-key constraint (which may contain multiple columns); it cannot contain NULL. A table can have multiple UNIQUE constraints. NULL handling in unique constraints varies by database.

## Q3. What is an index? Why not index every column? `[Critical]`

**Answer:** An index helps the database find or sort rows without scanning the whole table. It improves some reads, but consumes storage and makes inserts, updates, and deletes more expensive. Add indexes based on actual query patterns.

```sql
CREATE INDEX idx_orders_user_id ON orders(user_id);
```

## Q4. What is a composite index? Does column order matter? `[High]`

**Answer:** A composite index contains multiple columns. Column order matters: an index on `(user_id, created_at)` is useful for filtering by `user_id`, or by `user_id` and a date range. It is generally not the right index for filtering only by `created_at`.

```sql
CREATE INDEX idx_orders_user_date ON orders(user_id, created_at);
```

## Q5. How do you decide which columns to index?

**Answer:** Look at frequent and slow queries. Consider columns used in `WHERE`, `JOIN`, and `ORDER BY`, their selectivity, and the write cost. Confirm the improvement with `EXPLAIN`; don't add indexes blindly.

## Q6. Explain INNER JOIN vs LEFT JOIN. `[Critical]`

**Answer:** INNER JOIN returns only rows that match on both sides. LEFT JOIN returns every row from the left table and matching rows from the right; if there is no match, right-side columns are NULL.

```sql
-- All users, including users with no orders
SELECT u.id, o.id AS order_id
FROM users u
LEFT JOIN orders o ON o.user_id = u.id;
```

## Q7. What is the difference between WHERE and HAVING? `[Critical]`

**Answer:** WHERE filters individual rows before grouping. HAVING filters groups after `GROUP BY`, usually using aggregate values.

```sql
SELECT user_id, COUNT(*) AS order_count
FROM orders
WHERE status = 'PAID'
GROUP BY user_id
HAVING COUNT(*) > 5;
```

## Q8. What is the difference between COUNT(*) and COUNT(column)?

**Answer:** `COUNT(*)` counts rows. `COUNT(column)` counts only rows where that column is not NULL.

## Q9. How do you find duplicate records? `[High]`

**Answer:** Group by the field and use HAVING to keep groups with more than one row.

```sql
SELECT email, COUNT(*)
FROM users
GROUP BY email
HAVING COUNT(*) > 1;
```

## Q10. UNION vs UNION ALL?

**Answer:** UNION combines results and removes duplicates. UNION ALL keeps duplicates and is usually faster. Use UNION ALL unless duplicates must be removed.

## Q11. What is a subquery? What is EXISTS?

**Answer:** A subquery is a query inside another query. EXISTS checks whether the subquery returns at least one row. It is useful when checking whether a related record exists.

```sql
SELECT u.*
FROM users u
WHERE EXISTS (
  SELECT 1 FROM orders o WHERE o.user_id = u.id
);
```

## Q12. How do you find users who have no orders?

**Answer:** Use NOT EXISTS or a LEFT JOIN and check for a NULL on the right side. NOT EXISTS is a clear, NULL-safe option.

```sql
SELECT u.*
FROM users u
WHERE NOT EXISTS (
  SELECT 1 FROM orders o WHERE o.user_id = u.id
);
```

## Q13. What is normalization? Why do we need it? `[High]`

**Answer:** Normalization splits related data into sensible tables and connects them with keys. It reduces duplicate data and prevents insert, update, and delete anomalies. Denormalize only when there is a measured read-performance reason and a consistency plan.

## Q14. What is a transaction? `[Critical]`

**Answer:** A transaction groups multiple database operations into one unit. Either all operations commit, or none of them do. Use it when related writes must succeed together, such as debiting one account and crediting another.

```sql
BEGIN;
UPDATE accounts SET balance = balance - 500 WHERE id = 1;
UPDATE accounts SET balance = balance + 500 WHERE id = 2;
INSERT INTO transfers(from_id, to_id, amount) VALUES (1, 2, 500);
COMMIT;
-- If an operation fails: ROLLBACK;
```

## Q15. Explain ACID. `[Critical]`

**Answer:**
- **Atomicity:** all operations commit, or none do.
- **Consistency:** committed data obeys database constraints and business rules.
- **Isolation:** concurrent transactions are controlled so they don't interfere in unsafe ways.
- **Durability:** committed data survives a crash.

## Q16. What are isolation levels? `[Critical]`

**Answer:** Isolation levels control what one transaction can see while other transactions are running. Common levels are Read Uncommitted, Read Committed, Repeatable Read, and Serializable. Stronger isolation prevents more anomalies but can reduce throughput or cause retries. Defaults differ by database.

## Q17. What is the difference between locking and isolation?

**Answer:** Isolation is the overall rule for what concurrent transactions can observe. Locks are one mechanism databases use to enforce those rules and coordinate writes. For example, `SELECT ... FOR UPDATE` locks selected rows so competing transactions must wait before changing them.

## Q18. What are dirty reads, non-repeatable reads, and phantom reads? `[High]`

**Answer:**
- **Dirty read:** reading another transaction's uncommitted change.
- **Non-repeatable read:** reading the same row twice and seeing a different committed value.
- **Phantom read:** repeating a range query and seeing extra or missing rows due to another transaction's insert/delete.

## Q19. Optimistic vs pessimistic locking? `[Critical]`

**Answer:** Pessimistic locking locks the row while the transaction works, commonly with `FOR UPDATE`; other writers wait. Optimistic locking checks a version number during update; if the version changed, the update affects zero rows and the application handles the conflict.

```sql
-- Pessimistic
BEGIN;
SELECT balance FROM accounts WHERE id = 10 FOR UPDATE;
UPDATE accounts SET balance = balance - 100 WHERE id = 10;
COMMIT;

-- Optimistic
UPDATE accounts
SET balance = balance - 100, version = version + 1
WHERE id = 10 AND version = 4;
-- Check affected rows: 0 means a conflict.
```

## Q20. How do you prevent a balance from becoming negative under concurrent requests? `[Critical]`

**Answer:** Do not read the balance in one query and later update it without protection. Use a transaction with a row lock, or one atomic conditional update, then check the affected-row count.

```sql
UPDATE accounts
SET balance = balance - 100
WHERE id = 10 AND balance >= 100;
```

If zero rows were updated, the account was missing or the balance was insufficient. In real code, distinguish those cases if the API needs different errors.

## Q21. What is a deadlock? How do you reduce it?

**Answer:** A deadlock occurs when transactions wait on each other's locks in a cycle. The database aborts one transaction. Reduce deadlocks by locking rows in a consistent order and keeping transactions short. Retry an aborted operation only when it is safe and idempotent.

## Q22. How do you debug a slow SQL query? `[Critical]`

**Answer:** Start with the actual slow query and its parameters. Use `EXPLAIN` (and `EXPLAIN ANALYZE` carefully) to inspect scans, joins, row estimates, and execution time. Check indexes, returned row count, N+1 queries, and whether the query fetches unnecessary columns.

```sql
EXPLAIN ANALYZE
SELECT id, created_at
FROM orders
WHERE user_id = 10
ORDER BY created_at DESC
LIMIT 20;
```

## Q23. What is the difference between a sequential scan and an index scan?

**Answer:** A sequential scan reads the table rows; an index scan uses an index to locate matching rows. A sequential scan is not always bad: for a small table or a query returning many rows, it may be cheaper.

## Q24. OFFSET vs keyset pagination? `[High]`

**Answer:** OFFSET asks the database to skip earlier rows, so deep pages can become slow. Keyset pagination uses the last-seen sort key to fetch the next page. Use a stable order with a unique tie-breaker.

```sql
SELECT id, created_at
FROM orders
WHERE (created_at, id) < ('2026-01-01', 500)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

## Q25. DELETE vs TRUNCATE vs DROP? `[High]`

**Answer:** DELETE removes selected rows (or all rows if no WHERE). TRUNCATE quickly empties a table. DROP removes the table itself. Their locking, logging, trigger, identity, and transaction behavior varies by database; treat TRUNCATE and DROP as destructive operations.

## Q26. How does NULL behave in SQL?

**Answer:** NULL means missing or unknown, not zero or an empty string. Use `IS NULL` or `IS NOT NULL`, not `= NULL`. `COUNT(column)` ignores NULL values; `COUNT(*)` counts rows.

## Q27. Practical query: get the second-highest distinct salary. `[High]`

**Answer:** Use DENSE_RANK so tied salaries share the same rank.

```sql
SELECT salary
FROM (
  SELECT salary,
         DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
  FROM employees
) ranked
WHERE rnk = 2;
```

## Q28. Practical query: latest order for each user. `[High]`

**Answer:** Use ROW_NUMBER partitioned by user and order newest first.

```sql
SELECT id, user_id, created_at
FROM (
  SELECT o.*,
         ROW_NUMBER() OVER (
           PARTITION BY user_id ORDER BY created_at DESC, id DESC
         ) AS rn
  FROM orders o
) ranked
WHERE rn = 1;
```

## Quick recall

- PK uniquely identifies; FK protects relationships.
- Index speeds reads but adds write/storage cost.
- INNER = matching rows; LEFT = all left rows plus matches.
- WHERE filters rows; HAVING filters groups.
- Transaction = all commit or all roll back.
- ACID = Atomicity, Consistency, Isolation, Durability.
- Isolation is the rule; locks are one mechanism.
- FOR UPDATE = pessimistic row lock.
- Version check = optimistic locking.
- EXPLAIN = inspect the query plan.
- Keyset pagination avoids expensive deep OFFSET.
