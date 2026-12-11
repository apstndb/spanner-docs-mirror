---
name: documents/docs.cloud.google.com/spanner/docs/true-time-external-consistency
uri: https://docs.cloud.google.com/spanner/docs/true-time-external-consistency
title: TrueTime and external consistency
description: Learn how Spanner uses TrueTime to provide external consistency for reads and writes across a globally distributed database.
data_source: docs.cloud.google.com
---

Spanner uses TrueTime to provide external consistency for transactions across a globally distributed database. TrueTime is a highly available, distributed clock that Google provides to applications in its data centers [<sup>1</sup>](https://docs.cloud.google.com/spanner/docs/true-time-external-consistency#fn-1) . TrueTime lets applications generate monotonically increasing timestamps. If one timestamp is fully generated before generation of a second one begins, the second timestamp is always greater than the first. This property holds across all servers and all timestamps.

Spanner uses this TrueTime property to assign timestamps to transactions. Each transaction receives a timestamp that reflects the instant at which Spanner considers it to have occurred. Because Spanner uses multi-version concurrency control (MVCC), the ordering property of timestamps lets clients perform consistent reads across an entire database, even across multiple [Google Cloud regions](https://cloud.google.com/about/locations) , without blocking writes.

This document also compares external consistency to other consistency models. To choose an isolation level for a transaction, see [Isolation levels overview](https://docs.cloud.google.com/spanner/docs/isolation-levels) .

## How Spanner uses TrueTime

To read without blocking writes, Spanner and many other database systems keep multiple immutable versions of data, a technique called *multi-version concurrency control* . A write creates a new immutable version whose timestamp is that of the write's transaction. A *snapshot read* at a timestamp returns the value of the most recent version at or before that timestamp, and it doesn't need to block writes. In the Spanner API, a snapshot read is a read-only transaction or a read that uses a [timestamp bound](https://docs.cloud.google.com/spanner/docs/timestamp-bounds) . The timestamps assigned to versions must therefore be consistent with the order in which transactions can be observed to commit. This property is called *proper timestamping* , and it's equivalent to [external consistency](https://docs.cloud.google.com/spanner/docs/true-time-external-consistency#external_consistency) , in which the serial order of transactions matches the order in which they commit, as described in the next section.

Proper timestamping is straightforward for a single-machine database, which can assign timestamps from a global, monotonically increasing counter. Achieving it efficiently in a widely distributed system such as Spanner, in which servers all over the world assign timestamps, is much more difficult.

Spanner depends on TrueTime to generate monotonically increasing timestamps. TrueTime reports the current time with a small, bounded uncertainty. Before a transaction's commit becomes visible, Spanner waits until that uncertainty has passed, so that the transaction's timestamp is in the past on every server. This *commit wait* typically takes a few milliseconds. Commit wait usually overlaps with the communication between replicas, so its latency cost is minimal. For more information, see [Life of Spanner reads and writes](https://docs.cloud.google.com/spanner/docs/whitepapers/life-of-reads-and-writes) .

Spanner uses TrueTime timestamps in two ways:

- As proper timestamps for write transactions, without the need for global communication.
- As timestamps for [strong reads](https://docs.cloud.google.com/spanner/docs/reads#read_types) (reads of the most current data), which lets strong reads run in one round of communication, even strong reads that span multiple servers.

## External consistency

When the isolation level is unspecified, or when you set the isolation level to serializable, Spanner provides clients with the strictest concurrency-control property for transactions, which is called *external consistency* [<sup>2</sup>](https://docs.cloud.google.com/spanner/docs/true-time-external-consistency#fn-2) . Under external consistency, the system behaves as if all transactions run sequentially, even though Spanner actually runs them across multiple servers (and possibly in multiple data centers) for higher performance and availability. In addition, if one transaction completes before another transaction starts to commit, the system ensures that clients can never see a state that includes the effect of the second transaction but not the first. Intuitively, Spanner is semantically indistinguishable from a single-machine database.

Even with these properties, Spanner performance is comparable to that of databases that accept weaker consistency in exchange for higher performance. By default, Spanner lets writes proceed without being blocked by read-only transactions, but without the write-skew anomalies that repeatable read isolation allows. Repeatable read isolation permits write skew in exchange for fewer aborted transactions. For more information, see [Repeatable read isolation](https://docs.cloud.google.com/spanner/docs/isolation-levels#repeatable-read) and [Read-write conflicts and correctness](https://docs.cloud.google.com/spanner/docs/isolation-levels#read-write-conflicts-correctness) .

External consistency simplifies application development. For example, suppose that you have created a banking application on Spanner and one of your customers starts with \$50 in their checking account and \$50 in their savings account. Your application then begins a workflow in which it first commits a transaction T <sub>1</sub> to deposit \$200 into the savings account, and then issues a second transaction T <sub>2</sub> to debit \$150 from the checking account. Further, assume that at the end of the day, other accounts automatically cover a negative balance in one account, and a customer incurs a penalty if the total balance across all their accounts is negative at any time during that day.

External consistency ensures that because T <sub>2</sub> starts to commit after T <sub>1</sub> finishes, all readers of the database observe that the deposit T <sub>1</sub> occurred before the debit T <sub>2</sub> . Put another way, external consistency ensures that no reader ever sees a state where T <sub>2</sub> occurs before T <sub>1</sub> , so the debit never incurs a penalty due to insufficient funds.

To see why proper timestamping matters, consider the same example. Without proper timestamping, a system might assign T <sub>2</sub> an earlier timestamp than T <sub>1</sub> . This misordering can happen, for example, in a hypothetical system that uses local clocks instead of TrueTime, if the clock of the server that processes T <sub>2</sub> lags slightly. A snapshot read might then reflect the debit from T <sub>2</sub> but not the deposit T <sub>1</sub> , even though the customer saw the deposit finish before starting the debit.

A traditional database that uses single-version storage and strict two-phase locking also provides external consistency. In such a system, every time your application performs a strong read, the system acquires a read lock on the data, which blocks writes to the data being read. Spanner avoids this blocking by using MVCC and TrueTime timestamps, as described in the previous section.

## How external consistency compares to other models

By default, Spanner provides external consistency, which is stronger than each of the consistency models in the following table.

| Model                | What it provides                                                                                                                                                                                                                                                             | How it relates to external consistency                                                                                                                                                                                                               |
|----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Serializability      | Transactions run in a manner that is indistinguishable from some serial order.                                                                                                                                                                                               | Weaker. The serial order doesn't have to match the order in which transactions can be observed to commit.                                                                                                                                            |
| Linearizability      | Atomic read and write operations on a single object (such as a row or cell) appear to take effect instantaneously, in real-time order.                                                                                                                                       | Weaker. Linearizability is a special case of external consistency in which each transaction contains a single operation on a single object, so linearizability says nothing about transactions that contain multiple operations on multiple objects. |
| Strong consistency   | Replicated objects are linearizable. A strong read, the default [read type](https://docs.cloud.google.com/spanner/docs/reads#read_types) in Spanner, observes the effects of all transactions that committed before the read started, regardless of which replica serves it. | Weaker. Like linearizability, strong consistency doesn't enforce anything about the behavior of transactions.                                                                                                                                        |
| Eventual consistency | Replicas converge on the same state eventually. Readers can observe a state that never existed.                                                                                                                                                                              | Much weaker. Spanner stale reads offer similar performance benefits with much stronger consistency.                                                                                                                                                  |

### Serializability

To see the difference between serializability and external consistency, consider again the banking example. In a system that provides serializability but not external consistency, even though the customer ran T <sub>1</sub> and then T <sub>2</sub> sequentially, the system can reorder them, which can cause the debit to incur a penalty due to insufficient funds. External consistency rules out this reordering, because the serial order must match the order in which the transactions can be observed to commit.

### Eventual consistency

Under eventual consistency, a read can observe a state where transaction B is committed but transaction A isn't, even though A happened before B. Instead of eventual consistency, Spanner provides [stale reads](https://docs.cloud.google.com/spanner/docs/timestamp-bounds) , which offer performance benefits similar to those of eventual consistency but with much stronger consistency. A stale read returns data from an earlier timestamp, which can't block writes because previous versions of data are immutable.

## What's next

- Learn about [Spanner transaction semantics](https://docs.cloud.google.com/spanner/docs/transactions#rw_transaction_semantics) .
- Compare isolation levels in the [Isolation levels overview](https://docs.cloud.google.com/spanner/docs/isolation-levels) .
- Choose between strong and stale reads by using [timestamp bounds](https://docs.cloud.google.com/spanner/docs/timestamp-bounds) .
- Read [Spanner, TrueTime and the CAP Theorem](https://research.google/pubs/spanner-truetime-and-the-cap-theorem/) .

## References

1.  <span id="fn-1">J. C. Corbett, J. Dean, M. Epstein, A. Fikes, C. Frost, J. Furman, S. Ghemawat, A. Gubarev, C. Heiser, P. Hochschild, W. Hsieh, S. Kanthak, E. Kogan, H. Li, A. Lloyd, S. Melnik, D. Mwaura, D. Nagle, S. Quinlan, R. Rao, L. Rolig, Y. Saito, M. Szymaniak, C. Taylor, R. Wang, and D. Woodford. [Spanner: Google's Globally-Distributed Database](https://research.google/pubs/spanner-googles-globally-distributed-database/) . In Tenth USENIX Symposium on Operating Systems Design and Implementation (OSDI 12), pp. 251-264, Hollywood, CA, Oct. 2012.</span>
2.  <span id="fn-2">D. K. Gifford. Information Storage in a Decentralized Computer System . PhD thesis, Stanford University, 1981.</span>
