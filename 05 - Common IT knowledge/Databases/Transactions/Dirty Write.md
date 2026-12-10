It happens when database allows one transaction to write to the same row along with another transaction. That makes a transaction finish with partially/fully overwritten result. 

Databases usually solve this by row-level locks.


Dirty write could lead to a serious problems when a multi-object invariants are in place - a partially correct transaction commit might leave the tables in an inconsistent state (e.g. money transfer).