Control how visible in-progress changes from one transactions are to other concurrent transactions.


## Read Uncommitted

No guarantee. Weakest, usually not used. Allows any of the [[Transaction Anomalies]]. Basically if any transaction rolls back, other transaction might read a data that actually never committed.

## Read Committed

Read committed guarantees that every _individual read_ returns committed data - no [[Dirty Read]]. It says nothing about two reads agreeing with each other, so [[Read Skew]] is still possible: each of your reads is a fresh query, and the premise can drift between them.

When writing to the database, you will only overwrite data that has been committed (no [[Dirty Write]]).

Most commonly this isolation level is achieved using row-level locks. However this approach suffers from long-running write transactions, which might block a lot of read transactions for a long time. So usually [[Snapshot Isolation]] is implemented instead

## Repeatable Read

Build on top of read committed, but adds a condition, that a several reads of the same object should see the same state. It is solved using [[Snapshot Isolation]] - [[MVCC]] in [[PostgreSQL]]. However this level of isolation is still vulnerable to [[Lost Update]], [[Write Skew]], [[Phantoms]].

Storage engines that support snapshot isolation typically use MVCC for their read committed isolation level as well. A typical approach is that read committed uses a separate snapshot for
each query, while snapshot isolation uses the same snapshot for an entire transaction.