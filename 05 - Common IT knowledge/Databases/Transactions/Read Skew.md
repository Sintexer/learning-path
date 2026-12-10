---
aliases:
  - Non-Repeatable Read
---
Also called **Non-Repeatable Read** as opposed to [[Isolation Levels#Repeatable Read]]. It is a situation when a transaction makes a multi-object read and something breaks an invariant in between. For example, a transaction reads a sum of two different balances, and a transfer happens in the middle. In that case a transaction might return a corrupted sum, that is basically greater then the actual sum (it reads a stale balance A and updated balance B).