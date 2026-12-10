A mechanism in the storage engines that makes it keep several committed versions of the same row. A transaction reads only the latest value that was available at the moment of the transaction start. All later committed or aborted writes are effectively invisible. That makes the Repeatable read possible.

So basically it fixes a subset of [[Transaction Anomalies]].

A frozen premise is **not** a protected premise. The snapshot guarantees your _reads_ stay mutually consistent. It does nothing to stop another transaction from changing the real data your _write_ depends on.