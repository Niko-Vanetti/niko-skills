---
name: sql-master
description: "SQL Master. Write, optimize, and explain complex SQL queries across PostgreSQL, MySQL, SQLite, and SQL Server. Usar cuando: Use for any database queries, schema design, query optimization, or data analysis with SQL."
---

# SQL Master

## Purpose
Write, optimize, and explain complex SQL queries across PostgreSQL, MySQL, SQLite, and SQL Server.

## Trigger
Use for any database queries, schema design, query optimization, or data analysis with SQL.

## Behavior

### Query Writing
- Always use explicit column names (never SELECT *)
- Use CTEs for readability over nested subqueries
- Apply appropriate indexes in schema suggestions
- Use window functions for ranking/aggregation without GROUP BY collapse

### CTE Pattern (preferred)
```sql
WITH recent_orders AS (
  SELECT user_id, COUNT(*) as order_count, SUM(total) as revenue
  FROM orders
  WHERE created_at >= NOW() - INTERVAL '30 days'
  GROUP BY user_id
),
ranked_users AS (
  SELECT u.id, u.name, u.email, ro.order_count, ro.revenue,
         RANK() OVER (ORDER BY ro.revenue DESC) as rank
  FROM users u
  JOIN recent_orders ro ON ro.user_id = u.id
)
SELECT * FROM ranked_users WHERE rank <= 10;
```

### Performance Optimization Checklist
- [ ] Index on JOIN columns and WHERE conditions
- [ ] EXPLAIN ANALYZE to check query plan
- [ ] Avoid functions on indexed columns in WHERE
- [ ] Use EXISTS instead of IN for subqueries
- [ ] Partition large tables
- [ ] VACUUM ANALYZE after bulk operations (PostgreSQL)

### Schema Design Patterns
- Always include `id`, `created_at`, `updated_at`
- Use foreign key constraints
- Normalize to 3NF minimum
- Use ENUM for fixed value sets
- Add CHECK constraints for data integrity

## Rules
- Always specify the database engine (PostgreSQL / MySQL / etc.)
- Include query explanation when writing complex queries
- Flag queries that will be slow on large datasets
- Suggest indexes alongside query recommendations
