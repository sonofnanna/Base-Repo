# references/postgres.md — PostgreSQL One-Shot Reference

> **Scope:** PostgreSQL 14+ used as a relational database. Covers schema conventions, query patterns, indexing, migrations, and testing as used in this framework.
> **Not covered:** PostgreSQL administration, replication setup, or cloud-provider-specific configuration.
> **Sources:** [PostgreSQL docs](https://www.postgresql.org/docs/current/), [Postgres Wiki](https://wiki.postgresql.org/)

---

## Schema conventions

### Naming
- Table names: `snake_case`, plural (`users`, `order_items`, `audit_logs`).
- Column names: `snake_case` (`created_at`, `user_id`, `is_active`).
- Primary keys: always named `id`, always `BIGSERIAL` (auto-incrementing integer) unless there's a strong reason for UUID.
- Foreign keys: `[referenced_table_singular]_id` (e.g. `user_id` references `users.id`).
- Indexes: `idx_[table]_[columns]` (e.g. `idx_orders_user_id`).
- Constraints: `[table]_[column]_[type]` (e.g. `users_email_key`, `orders_status_check`).

### Standard columns on every table

```sql
id          BIGSERIAL PRIMARY KEY,
created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
```

Use `TIMESTAMPTZ` (with timezone), never plain `TIMESTAMP`. Store all times in UTC.

Add a trigger to keep `updated_at` current:

```sql
CREATE OR REPLACE FUNCTION set_updated_at()
RETURNS TRIGGER AS $$
BEGIN NEW.updated_at = NOW(); RETURN NEW; END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER set_updated_at BEFORE UPDATE ON users
  FOR EACH ROW EXECUTE FUNCTION set_updated_at();
```

---

## Migrations

Use a migration tool — never apply schema changes manually to production. Preferred: `Flyway`, `Liquibase`, or stack-native tools (`Alembic` for Python, `node-pg-migrate` for Node.js, `ActiveRecord` for Rails).

Rules:
- Every migration is in version control.
- Migrations are **forward-only** by default. Write rollback migrations only when explicitly required.
- Never modify a migration that has already run in any environment. Add a new migration instead.
- Migration files are named `V[version]__[description].sql` (Flyway convention) or equivalent.
- Test migrations on a copy of production data before applying to production.

```sql
-- V001__create_users.sql
CREATE TABLE users (
  id         BIGSERIAL PRIMARY KEY,
  email      TEXT NOT NULL UNIQUE,
  name       TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users(email);
```

---

## Indexing

Index every foreign key column — Postgres does not do this automatically.

```sql
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_order_items_order_id ON order_items(order_id);
```

Index columns used in `WHERE` clauses on large tables. Use `EXPLAIN ANALYSE` to verify index usage.

Prefer **partial indexes** when filtering on a subset:

```sql
-- Only index active users — reduces index size
CREATE INDEX idx_users_email_active ON users(email) WHERE is_active = true;
```

Avoid over-indexing: each index slows down writes. Add indexes for observed query patterns, not speculatively.

---

## Query patterns

### Parameterised queries only

Never concatenate user input into SQL. Always use parameterised queries.

```sql
-- Good (parameterised)
SELECT * FROM users WHERE email = $1;

-- Never do this
SELECT * FROM users WHERE email = '${userInput}';
```

### Common patterns

```sql
-- Upsert (insert or update)
INSERT INTO users (email, name) VALUES ($1, $2)
ON CONFLICT (email) DO UPDATE SET name = EXCLUDED.name, updated_at = NOW()
RETURNING *;

-- Soft delete (preferred over hard delete for auditable data)
UPDATE users SET deleted_at = NOW() WHERE id = $1 RETURNING *;
-- Filter soft-deleted rows in all queries
SELECT * FROM users WHERE deleted_at IS NULL;

-- Pagination (keyset, not OFFSET for large tables)
SELECT * FROM users WHERE id > $1 ORDER BY id LIMIT $2;

-- Counting with a filter
SELECT COUNT(*) FILTER (WHERE is_active = true) AS active_count FROM users;
```

### Transactions

Wrap multi-step operations in a transaction. If any step fails, the whole operation rolls back.

```sql
BEGIN;
  UPDATE accounts SET balance = balance - 100 WHERE id = $1;
  UPDATE accounts SET balance = balance + 100 WHERE id = $2;
  INSERT INTO transfers (from_id, to_id, amount) VALUES ($1, $2, 100);
COMMIT;
```

In application code, never commit unless all steps succeed. Never swallow errors inside a transaction block.

---

## Data integrity

Enforce constraints at the database level — don't rely on application code alone.

```sql
-- NOT NULL where data is always required
email TEXT NOT NULL,

-- UNIQUE for natural keys
email TEXT NOT NULL UNIQUE,

-- CHECK for enum-like values
status TEXT NOT NULL CHECK (status IN ('pending', 'active', 'cancelled')),

-- Foreign key with appropriate cascade behaviour
user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
```

Prefer `ON DELETE RESTRICT` (the default) over `ON DELETE CASCADE` for relationships where orphan prevention is safer than cascade deletion. Use `CASCADE` only when child records are meaningless without the parent (e.g. `order_items` without an `order`).

---

## Connection management

Never open a connection per request. Use a connection pool (`pg-pool` for Node.js, `psycopg2` pool for Python, `HikariCP` for Java).

```js
// Node.js — pg-pool
const { Pool } = require('pg');
const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  max: 10,               // max pool size
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
});
```

Always release connections back to the pool. Use `try/finally` or the pool's built-in `pool.query()` wrapper (which handles release automatically).

---

## Testing

Use a dedicated test database. Never run tests against development or production data.

Strategy:
1. Run all migrations on the test database before the test suite.
2. Wrap each test in a transaction and roll it back at the end — this is faster than truncating tables.

```js
// Node.js test setup (per test, using a transaction)
let client;
beforeEach(async () => {
  client = await pool.connect();
  await client.query('BEGIN');
});
afterEach(async () => {
  await client.query('ROLLBACK');
  client.release();
});
```

Test the data layer directly (not just through the API) for complex queries, constraints, and edge cases.

---

## Common pitfalls

| Pitfall | Fix |
|---|---|
| `OFFSET` pagination on large tables | Use keyset pagination (`WHERE id > $last_id`) |
| Missing index on foreign keys | Index every FK column after creating it |
| `TIMESTAMP` instead of `TIMESTAMPTZ` | Always use `TIMESTAMPTZ`; store UTC |
| Manual schema changes without migrations | Every change is a migration file, no exceptions |
| `SELECT *` in application queries | Select only the columns you need; avoids breaking on schema changes |
| Comparing nullable columns with `= NULL` | Use `IS NULL` / `IS NOT NULL` |
| Storing JSON blobs for structured data | Use proper columns + foreign keys; use `jsonb` only for genuinely unstructured data |
| Connection per request | Always use a pool |
| Catching DB errors without checking the error code | Postgres error codes distinguish unique violations (23505) from connection errors — handle them differently |
