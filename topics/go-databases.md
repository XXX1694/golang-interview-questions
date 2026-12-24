# Databases & SQL in Go interview questions

database/sql pooling, transactions, NULLs, pgx, migrations. Middle · 25 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/go-databases/)** · [All Go topics](../README.md#all-topics)

### 1. What is the difference between `WHERE` and `HAVING`, and between `INNER JOIN` and `LEFT JOIN`?

`WHERE` filters rows before grouping; `HAVING` filters groups after the aggregates are computed. `INNER JOIN` keeps only rows that match on both sides, while `LEFT JOIN` keeps every row of the left table and fills the right side with NULLs.

[Full answer →](https://irbisa.com/topic/go-databases/what-is-the-difference-between-where-and-having-and-between-inner-join-and-left/)

### 2. What do the first three normal forms require, and when would you denormalize a Postgres schema on purpose?

Normalization stores each fact once: 1NF wants one value per cell and no repeating groups, 2NF wants every non-key column to depend on the whole key, 3NF wants no non-key column to depend on another one. Denormalize only for a measured hot read, and keep one copy authoritative.

[Full answer →](https://irbisa.com/topic/go-databases/#q-70926)

### 3. What does `sql.Open` actually do, and why does it return no error when the database is unreachable?

**`sql.Open` never touches the network.** It builds a `*sql.DB` (a pool that starts with zero connections), and the first connection is opened by your first query or `Ping`.

[Full answer →](https://irbisa.com/topic/go-databases/#q-71101)

### 4. When do you use `Exec`, `Query` and `QueryRow`, and what breaks if you run a `DELETE` through `Query`?

`Exec` is for statements that return no rows, `Query` for a result set and `QueryRow` for at most one row. A `DELETE` sent through `Query` keeps its pool connection until the `*sql.Rows` is closed (which nobody does), so every call leaks a connection until the pool is empty.

[Full answer →](https://irbisa.com/topic/go-databases/#q-71102)

### 5. Why does a missing row arrive as `sql.ErrNoRows` from `Scan` rather than from `QueryRow` itself, and where should that error be handled?

**`QueryRow` returns no error itself, so it parks one and `Scan` returns the sentinel `sql.ErrNoRows`.** Translate it once, at the repository boundary, into your own `ErrUserNotFound` with `errors.Is`.

[Full answer →](https://irbisa.com/topic/go-databases/#q-71103)

### 6. A column can be NULL. What can you scan it into, how do you write NULL back, and what does `COALESCE` change?

**A Go `string` has no room for NULL**, so `Scan` fails with `converting NULL to string is unsupported`. Scan into a pointer or a `sql.Null[T]`, or remove the NULL in SQL with `COALESCE`.

[Full answer →](https://irbisa.com/topic/go-databases/#q-71104)

### 7. This export sometimes writes fewer rows than the table holds, and no error is ever logged. What is missing?

```go
func exportUsers(ctx context.Context, db *sql.DB, w io.Writer) error {
	rows, err := db.QueryContext(ctx, "SELECT id, email FROM users ORDER BY id")
	if err != nil {
		return err
	}
	defer rows.Close()
	for rows.Next() {
		var id int64
		var email string
		if err := rows.Scan(&id, &email); err != nil {
			return err
		}
		fmt.Fprintf(w, "%d,%s\n", id, email)
	}
	return nil
}
```

**`rows.Err()` after the loop is missing.** `Next` returns false both when the rows run out and when the iteration breaks, so a connection dropped at row 4,000 looks exactly like a clean finish.

[Full answer →](https://irbisa.com/topic/go-databases/#q-71105)

### 8. What does ACID mean, and which anomalies do Read Committed, Repeatable Read and Serializable each allow?

ACID: a transaction is all or nothing, keeps constraints true, is isolated from concurrent ones and survives a crash once committed. Isolation levels trade anomalies for aborts: Read Committed allows the most, Serializable none.

[Full answer →](https://irbisa.com/topic/go-databases/what-does-acid-mean/)

### 9. What index types does PostgreSQL offer, when does a composite index help a query, and how do you read `EXPLAIN ANALYZE`?

An index lets the database find rows without reading the whole table; B-tree is the default for equality, ranges and `ORDER BY`. A composite `(a, b)` index serves queries that filter on `a` first, and `EXPLAIN ANALYZE` shows whether it was used and where the time went.

[Full answer →](https://irbisa.com/topic/go-databases/what-index-types-does-postgresql-offer-when-does-a-composite-index-help-a-query/)

### 10. This function places an order inside a transaction and passes its tests. Which two bugs will show up in production?

```go
func (s *Store) PlaceOrder(ctx context.Context, o Order) error {
	tx, err := s.db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	if _, err := tx.ExecContext(ctx, insertOrderSQL, o.ID, o.UserID); err != nil {
		return err
	}
	if _, err := tx.ExecContext(ctx, reserveStockSQL, o.SKU, o.Qty); err != nil {
		tx.Rollback()
		return err
	}
	tx.Commit()
	return nil
}
```

The early `return` after the first `ExecContext` never rolls back, so the transaction keeps its pool connection and its row locks; and the error from `tx.Commit()` is dropped, so a failed commit is reported as a placed order.

[Full answer →](https://irbisa.com/topic/go-databases/#q-70920)

### 11. This search function is open to SQL injection. A placeholder fixes one of the two interpolations. What do you do with the other?

```go
func (r *Repo) Search(ctx context.Context, q, sortBy string) (*sql.Rows, error) {
	query := fmt.Sprintf(
		"SELECT id, name FROM docs WHERE name ILIKE '%%%s%%' ORDER BY %s LIMIT 50",
		q, sortBy)
	return r.db.QueryContext(ctx, query)
}
```

**Values go in placeholders; identifiers cannot.** `$1` makes the search text safe, but a column name in `ORDER BY` is safe only if you pick it from a whitelist you wrote yourself.

[Full answer →](https://irbisa.com/topic/go-databases/#q-71107)

### 12. How do `SetMaxOpenConns`, `SetMaxIdleConns` and `SetConnMaxLifetime` work, and how do you size the pool for a busy service?

`SetMaxOpenConns` caps the connections (unlimited by default), `SetMaxIdleConns` keeps some open between bursts (default 2), and `SetConnMaxLifetime` recycles them. Size the cap from the database's connection budget shared by every pod, then confirm it with `db.Stats()`.

[Full answer →](https://irbisa.com/topic/go-databases/how-do-setmaxopenconns-setmaxidleconns-and-setconnmaxlifetime-work/)

### 13. What happens to a running query when the request's context is cancelled, and why do you still need `statement_timeout`?

With `QueryContext`, cancellation makes `database/sql` stop waiting and the driver ask Postgres to cancel the query; with plain `Query` nothing is wired up and the query runs on. Cancellation is best-effort, so `statement_timeout` is the server-side ceiling that cannot get lost.

[Full answer →](https://irbisa.com/topic/go-databases/#q-71108)

### 14. How do you run one transaction across several repository methods without leaking `*sql.Tx` into the service layer?

Make repository functions accept a small interface that both `*sql.DB` and `*sql.Tx` satisfy, and give the service one `InTx(ctx, func(q DBTX) error)` that begins, commits and rolls back. The service decides the boundary and never touches `*sql.Tx` itself.

[Full answer →](https://irbisa.com/topic/go-databases/#q-71110)

### 15. What is the difference between `database/sql`, `pgx`, `sqlx`, `sqlc` and GORM, and how do you choose one for a new service?

`database/sql` is the standard pool-and-scan API; `pgx` is the Postgres driver with a richer native API; `sqlx` trims `Scan` boilerplate; `sqlc` generates typed Go from SQL you write; GORM writes the SQL for you. For Postgres, `pgx` with `sqlc` is the common default.

[Full answer →](https://irbisa.com/topic/go-databases/#q-71113)

### 16. What is the N+1 query problem, and how do you fix it in Go without an ORM?

N+1 is one query for a list, then one more query per item inside a loop. Each query is fast; the cost is the round trips: 100 orders mean 101 sequential trips, and at 2 ms each that is 200 ms.

[Full answer →](https://irbisa.com/topic/go-databases/#q-71112)

### 17. How do you bulk-insert 200,000 rows from Go efficiently, and what limits a multi-row `INSERT`?

One `INSERT` per row spends its time on 200,000 round trips, not on database work. Use `COPY` (`pgx`'s `CopyFrom`) for bulk loads, or chunked multi-row `INSERT`s, which are capped at 65,535 bind parameters per statement.

[Full answer →](https://irbisa.com/topic/go-databases/#q-71111)

### 18. What is the difference between optimistic and pessimistic locking, and how do you build a job queue on Postgres with `SKIP LOCKED`?

Pessimistic locking takes the lock up front with `SELECT ... FOR UPDATE`, so others wait; optimistic locking takes none and detects a concurrent change at write time with a `version` column. `FOR UPDATE SKIP LOCKED` turns a table into a job queue: each worker claims rows nobody else holds.

[Full answer →](https://irbisa.com/topic/go-databases/#q-70921)

### 19. Two transfers between the same accounts fail with `40P01 deadlock detected`. Why does it happen, and how do you prevent it instead of just retrying?

Each transaction locks the rows in transfer order, so A→B and B→A each hold one lock and wait for the other; Postgres finds the cycle after `deadlock_timeout` (1 s) and aborts one. Take locks in one fixed order (sort the ids) and the cycle cannot form.

[Full answer →](https://irbisa.com/topic/go-databases/#q-71114)

### 20. Find the bug: under load `CreateOrder` stalls until the request times out, while the database itself is nearly idle.

```go
func (s *Store) CreateOrder(ctx context.Context, o Order) error {
	tx, err := s.db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()
	if _, err := tx.ExecContext(ctx, insertOrderSQL, o.ID, o.UserID, o.Total); err != nil {
		return err
	}
	if _, err := s.db.ExecContext(ctx, insertAuditSQL, o.ID, "order_created"); err != nil {
		return err
	}
	return tx.Commit()
}
```

The audit insert goes through `s.db`, not `tx`, so it takes a second connection from the pool and commits on its own. Under load every call holds its transaction's connection while waiting for another, the pool starves, and the audit row survives a rollback.

[Full answer →](https://irbisa.com/topic/go-databases/#q-70925)

### 21. What does `db.Prepare` mean when a connection pool sits underneath, and why can a shared `*sql.Stmt` break behind PgBouncer?

A prepared statement lives on one server connection. A `*sql.Stmt` made from `*sql.DB` re-prepares itself on each pool connection it lands on, and behind a transaction-mode pooler the connection it prepared on is not the one it executes on.

[Full answer →](https://irbisa.com/topic/go-databases/#q-71109)

### 22. How does MVCC work in PostgreSQL, and why can one long-running transaction bloat tables for everyone?

Postgres never updates a row in place: `UPDATE` writes a new row version and marks the old one dead, and each transaction sees the versions its snapshot allows. Vacuum removes a dead version only when no open transaction could still see it, so one old transaction stalls cleanup database-wide.

[Full answer →](https://irbisa.com/topic/go-databases/#q-70923)

### 23. How do you retry a transaction that fails with SQLSTATE `40001` under `Serializable`, and what must never be inside the retry loop?

Retry the whole transaction, not the failed statement: a serialization failure rolls everything back, so you re-run the function from `BeginTx` and re-read every value. Anything with an outside effect (an email, an HTTP call, a card charge) must stay out of the loop.

[Full answer →](https://irbisa.com/topic/go-databases/#q-71115)

### 24. How do you change a production schema with no downtime (say, renaming a column), and where do goose or golang-migrate fit in?

Expand, migrate, contract: during a rolling deploy old and new code share one database, so every schema step must work with both. A rename becomes add column, dual-write, backfill, switch reads and drop over several releases, each applied by the migration tool before its rollout.

[Full answer →](https://irbisa.com/topic/go-databases/#q-71116)

### 25. What is the difference between replication and sharding, and when do you choose synchronous over asynchronous replication?

Replication keeps full copies of the same data on several servers, for failover and read scaling; sharding splits the data by a key so each server holds a part, which scales writes. Synchronous replication makes `COMMIT` wait for a replica: no lost writes on failover, at the cost of latency.

[Full answer →](https://irbisa.com/topic/go-databases/#q-70924)
