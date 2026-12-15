# SQL

Tools and idioms only. General rules live in `SKILL.md`. Load this file with the language reference whenever the task touches SQL, a schema or a migration.

Dialect: PostgreSQL. If the repo uses another database, follow it and apply only the parts that fit.

## Hard stops
This file tells you how to write SQL. It does not allow you to run it against a real system.
- Write migrations and queries as files. Run them only against a disposable database that you created for the task, such as a local container.
- Never run DDL, a backfill, `DROP`, `TRUNCATE`, `REFRESH MATERIALIZED VIEW` or any other write on a shared, staging or production database. Give the user the SQL and the reason, and let the user run it. A write needs the user's approval for that statement, in the current session.
- `EXPLAIN ANALYZE` runs the statement. Use it only on a disposable database. On a shared database use plain `EXPLAIN`, and only on a connection the user gave you.
- Do not look for connection strings in `.env` files or the environment. Use only a connection the user gives you for the task.

## Schema
- Primary keys: `uuid` with UUID v7, because it is unique and sorts by creation time, so B-tree inserts stay at the end of the index. Never use UUID v4 as a primary key. Postgres 18 has `uuidv7()`. On older versions, generate the key in the application.
- UUID v7 contains a timestamp. If creation time must stay private, add a separate opaque public id.
- Sequential ids are acceptable only when law or accounting requires gapless numbers. Use a per-tenant counter and accept the lock cost.
- `timestamptz`, never `timestamp`. `text`, not `varchar(n)`. `numeric` for money, never `float`.
- Put rules in the database: `NOT NULL`, `CHECK`, `UNIQUE`, and foreign keys. Index every foreign key column. Name constraints and indexes explicitly. Use `snake_case`.
- Model the access patterns first. Denormalize only for a measured need.

## Migrations
- Use the repo's migration tool. Without one, use numbered plain `.sql` files. One change per migration. Never edit a migration that has run.
- Set `lock_timeout` so a migration fails fast and does not queue behind a long query.
- `CREATE INDEX CONCURRENTLY`, outside a transaction.
- New constraint on a big table: `ADD CONSTRAINT ... NOT VALID`, then `VALIDATE CONSTRAINT`.
- New column on a live table: add it nullable (a constant default is also safe on Postgres 11 and later). Deploy code that writes it. Backfill old rows in batches of about 5,000, pause between batches, and watch database load. Then add `NOT NULL`. Never update a huge table in one transaction.
- Make changes in steps that old and new code can both run (expand, then contract).

## Queries
- Name the columns. No `SELECT *`.
- Do not wrap an indexed column in a function in `WHERE`. Use a range (`>= '2026-01-01' AND < '2027-01-01'`), or create an expression index.
- Use `NOT EXISTS`, never `NOT IN` with a subquery. A single `NULL` makes `NOT IN` return no rows.
- `UNION ALL` unless you need to remove duplicates.
- Page with keyset pagination: `WHERE id > $1 ORDER BY id LIMIT $2`. Return an opaque cursor. Use `OFFSET` only for small, fixed lists.
- Fetch related rows with a join or `= ANY($1)`, not one query per row.

## Concurrency and idempotency
- Default isolation is read committed. Name the level you rely on.
- Guard a counter in one statement: `UPDATE stock SET qty = qty - $1 WHERE id = $2 AND qty >= $1`. Never read, then write.
- Take row locks with `SELECT ... FOR UPDATE` in a consistent order. Use `FOR UPDATE SKIP LOCKED` for queue tables.
- Optimistic option: a `version` column, `UPDATE ... WHERE id = $1 AND version = $2`, and retry on zero rows.
- Retry serializable failures (error `40001`) with backoff and a small attempt cap.
- Keep transactions short.
- Idempotency table: key as primary key, request hash, stored response, `created_at`. Claim the key with `INSERT ... ON CONFLICT DO NOTHING` so the check and the write are one atomic step. Delete keys after about 24 hours.
- Events: write them to an outbox table in the same transaction as the state change. A relay publishes them. Consumers de-duplicate.

## Performance
- `EXPLAIN (ANALYZE, BUFFERS)` before and after a change to a hot query. It runs the statement, so on the disposable database wrap writes in a transaction and roll back. Report the plan and timing change.
- A sequential scan on a large table is the signal to check for a missing index. On a small table it is fine.
- Partial and composite indexes: put equality columns first. Drop indexes nothing uses.
- Expensive read, tolerable staleness: a materialized view. Refresh with `REFRESH MATERIALIZED VIEW CONCURRENTLY`, which needs a unique index and does not block readers.

## Security
- The application connects with a least-privilege role. Never the owner or a superuser. Migrations run under a separate role.

## Tests
- Test against real Postgres in a container, not SQLite. Roll back each test's transaction.
- Test constraints directly: the insert that must fail, the duplicate key, the missing foreign key.

## Lint and format commands
1. `sqlfluff fix --dialect postgres`
2. `sqlfluff lint --dialect postgres`

Use the repo's `.sqlfluff` config if it has one. If `sqlfluff` is missing, do not skip the step and do not install it yourself. Tell the user.
