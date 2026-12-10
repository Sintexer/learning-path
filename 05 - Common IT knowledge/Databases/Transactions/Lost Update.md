It is an update that was not taken into account when a newer values was written. E.g. _I read version 1, and when I write I find version 2 in place, so my premise is stale."_

That is easily fixed using [[MVCC]] - just check the version of the data a transaction is about to overwrite. If it differs from the expectation - abort the update to prevent a lost update. Very similar to the [[Optimistic Concurrency Control]]. A generalization of the lost update is [[Write Skew]].

All fixes:
- [[Atomic Updates]]: `SET v = v + 10`
- Explicit lock: `SELECT ... FOR UPDATE`
- Auto-detection ([[Snapshot Isolation]] in [[PostgreSQL]], Oracle, SQL Server, **not InnoDB**) - at write time, abort if the row changed since your snapshot
- Compare-and-set: `... WHERE v = old` - write only if the premise still holds, otherwise it matches nothing.