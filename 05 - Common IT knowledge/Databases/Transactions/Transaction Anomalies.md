Anomaly means an outcome of execution transactions that matches no [[Transaction#Serial Execution]] order.

**Every anomaly is a write whose premise went stale before commit.** The anomalies differ only in _what the premise was about_:
- [[Dirty Read]]
- [[Dirty Write]]
- [[Read Skew|Non-Repeatable Read]]
- [[Lost Update]]
- [[Read Skew]]
- [[Write Skew]]
- [[Phantoms]]

| Order on one row | Situation                         | Anomaly             | Premise that breaks                                                                                                           |
| ---------------- | --------------------------------- | ------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| W1​→R2​          | T1​'s write is uncommitted        | Dirty read          | T2​ builds on data that may be rolled back                                                                                    |
| W1​→W2​          | T1​'s write is uncommitted        | Dirty write         | T2​ overwrites a half-finished change; related rows end up from different transactions (listing says Bob, invoice says Alice) |
| R1​→W2​          | T2​ commits, then T1​ reads again | Non-repeatable read | what T1​ saw a moment ago is gone                                                                                             |
| R1​→W2​→W1​      | T1​ writes from its stale read    | Lost update         | T1​'s premise about the same row it writes                                                                                    |
A non-repeatable read across **two different rows** is called **read skew**. You read Alice's account A (500), someone transfers $100 from A to B, then you read B (600). The total is 1100 and no serial order produces that.