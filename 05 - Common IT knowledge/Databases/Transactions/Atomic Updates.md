Statements like `UPDATE ... SET v = v + 10 WHERE v < 100` or `SET v = CASE WHEN v < 100 THEN v + 10 ELSE v END`. Executed while the database is holding a write lock on a row. So basically the read and write steps become a single operation, so no concurrency conflict could happen in between

It's guaranteed only for the single-object case, and it breaks in these ways:

- **Logic done in application code.** If you `SELECT`, compute in the app, then `UPDATE`, you've reintroduced the gap.
- **The condition depends on other rows.** `WHERE (SELECT count(*) ...) >= 2` is the write-skew case. The lock covers only the row you write, not the rows the subquery read.
- **Replicated databases.** With multi-leader or leaderless replication, atomic operations on different replicas can still conflict. They only merge safely if the operation is commutative, like increments.
- **The logic can't be expressed as one statement.** Then you need explicit locks or a stricter isolation level.