# SQL Query Patterns & Edge Cases

Production-style SQL patterns covering analytical querying, ETL logic, and the edge cases that commonly break queries in real datasets (`NULL` propagation, duplicate-key multiplication, tie-breaking, and divide-by-zero traps).

## What This Covers
- **Joins & Edge Cases:** Row-count multiplication, `NULL` join behavior, self-joins, anti-joins (`LEFT JOIN ... IS NULL` vs. `NOT EXISTS`), `ON` vs. `WHERE` filtering
- **Aggregations & Conditional Logic:** `GROUP BY` / `HAVING`, `CASE WHEN` bucketing, safe ratios (`NULLIF`, float casting)
- **Window Functions:** `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, Top-N per group, deduplication, `LAG()` / `LEAD()`, rolling windows
- **Business Metrics:** MoM/YoY growth, conversion funnels, retention cohorts, median without built-ins
- **Data Engineering Patterns:** Gaps & islands, clickstream sessionization, SCD Type 2 merge logic, incremental loads, indexing & query optimization

## Structure
Every `.sql` file includes a short header noting the **problem**, **edge cases checked**, and **approach**.

```text
sql-query-patterns-and-edge-cases/
├── joins-and-edge-cases/
├── aggregations-and-case/
├── subqueries-and-ctes/
├── window-ranking/
├── window-offsets/
├── rolling-windows/
├── business-metrics/
├── gaps-islands-sessions/
├── scd2-and-etl-patterns/
└── query-optimization/
```

## Dialect
Tested primarily in **PostgreSQL / MySQL** (dialect-specific notes are called out inline where syntax differs).
