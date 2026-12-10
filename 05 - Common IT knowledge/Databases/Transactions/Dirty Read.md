Dirty read happens when two transactions are running concurrently and database allows one transaction to see the uncommitted value written by another transaction. It is dangerous - second transaction might abort, but the first transaction already holds a stale value.

This is usually solved by snapshot isolation: [[MVCC]]. This is solved at