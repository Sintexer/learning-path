**Phantom:** a write in one transaction changes the result of a _search query_ in another.

Most common example: booking system - check there is no booking and insert a new one. Catch - another user did the same. Nothing to lock on!

This is the [[Write Skew]] pattern in its hardest form: the premise is a **predicate** (a condition over rows), and the offending write _creates_ a row matching it. `FOR UPDATE` locks the rows a query returns. If it returns none, it locks nothing.

## Materializing conflicts

The app-level fix **pre-create a row per slot**, and lock those. The absence now has an object, which is a stand-in for the predicate. It works, but you are encoding concurrency control into your schema, it's easy to forget one code path, and the slot grid must exist ahead of time. It is a last resort.

## What a database would need

The honest fix is a lock on the **predicate itself**: [[Predicate Locks]]. "no one may insert, update or delete any row matching _room = 7 AND start < 13:00 AND end > 12:00_ while I hold this". That covers rows that don't exist yet. That is the idea the serializable implementations build on.