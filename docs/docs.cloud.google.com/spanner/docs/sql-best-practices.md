---
name: documents/docs.cloud.google.com/spanner/docs/sql-best-practices
uri: https://docs.cloud.google.com/spanner/docs/sql-best-practices
title: SQL best practices
description: Follow SQL best practices for Spanner to write efficient and performant queries, including tips on joins, indexes, and query structure.
data_source: docs.cloud.google.com
---

As described in [Query execution plans](https://docs.cloud.google.com/spanner/docs/query-execution-plans) , SQL compiler transforms a SQL statement into a query execution plan, which is used to obtain the results of the query. This page describes best practices for constructing SQL statements to help Spanner find efficient execution plans. Refer to the [Query Tuning](https://docs.cloud.google.com/spanner/docs/query-tuning) Guide for assistance in improving query performance.

The example SQL statements shown in this page use the following sample schema:

### GoogleSQL

```googlesql
CREATE TABLE Singers (
 SingerId   INT64 NOT NULL,
 FirstName  STRING(1024),
 LastName   STRING(1024),
 SingerInfo BYTES(MAX),
 BirthDate  DATE
) PRIMARY KEY (SingerId);

CREATE TABLE Albums (
 SingerId     INT64 NOT NULL,
 AlbumId      INT64 NOT NULL,
 AlbumTitle   STRING(MAX),
 ReleaseDate  DATE
) PRIMARY KEY (SingerId, AlbumId),
INTERLEAVE IN PARENT Singers ON DELETE CASCADE;
```

For the complete SQL reference, refer to [Statement syntax](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax) , [Functions and operators](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/functions-and-operators) , and [Lexical structure and syntax](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/lexical) .

### PostgreSQL

```
CREATE TABLE Singers (
 SingerId   BIGINT PRIMARY KEY,
 FirstName  VARCHAR(1024),
 LastName   VARCHAR(1024),
 SingerInfo BYTEA,
 BirthDate  DATE
);

CREATE TABLE Albums (
 SingerId        BIGINT NOT NULL,
 AlbumId         BIGINT NOT NULL,
 AlbumTitle      VARCHAR,
 ReleaseDate     DATE,
 PRIMARY KEY(SingerId, AlbumId)
) INTERLEAVE IN PARENT Singers ON DELETE CASCADE;
```

For more information, refer to [The PostgreSQL language in Spanner](https://docs.cloud.google.com/spanner/docs/reference/postgresql/overview) .

## Use query parameters

Spanner supports query parameters to increase performance and help prevent SQL injection when queries are constructed using user input. You can use query parameters as substitutes for arbitrary expressions but not as substitutes for identifiers, column names, table names, or other parts of the query.

Parameters can appear anywhere that a literal value is expected. The same parameter name can be used more than once in a single SQL statement.

In summary, query parameters support query execution in the following ways:

- Pre-optimized plans: Queries that use parameters can be executed faster on each invocation because the parameterization makes it easier for Spanner to cache the execution plan.
- Simplified query composition: You don't need to escape string values when providing them in query parameters. Query parameters also reduce the risk of syntax errors.
- Security: Query parameters make your queries more secure by protecting you from various SQL injection attacks. This protection is especially important for queries that you construct from user input.

To improve performance, Spanner converts literal values hardcoded in SQL into parameters if the optimal query execution plan doesn't depend on the specific literal values. This lets Spanner reduce latency and CPU costs by caching and reusing the query plan. However, this doesn't offer the same SQL injection protections and simpler query composition benefits. Using query parameters in the application code is the best practice.

> **Note:** Queries where the optimal query plan might depend on the values of literals are not automatically converted to parameterized SQL. To force the conversion of literals into parameters, set the `AUTO_PARAMETER` statement hint to the string `'ON'` . For more information, see [GoogleSQL statement hints](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#statement_hints) and [PostgreSQL statement hints](https://docs.cloud.google.com/spanner/docs/reference/postgresql/query-syntax#statement-hints) .

## Understand how Spanner executes queries

> **Note:** Spanner Studio (formerly labeled **Query** in the Google Cloud console) supports SQL, DML, and DDL operations in a single editor. For more information, see [Manage your data using the Google Cloud console](https://docs.cloud.google.com/spanner/docs/manage-data-using-console) .

Spanner lets you query databases using declarative SQL statements that specify what data you want to retrieve. If you want to understand how Spanner obtains the results, examine the execution plan for the query. A query execution plan displays the computational cost associated with each step of the query. Using those costs, you can debug query performance issues and optimize your query. To learn more, see [Query execution plans](https://docs.cloud.google.com/spanner/docs/query-execution-plans) .

You can retrieve query execution plans through the Google Cloud console or the [client libraries](https://docs.cloud.google.com/spanner/docs/reference/libraries) .

To get a query execution plan for a specific query using the Google Cloud console, follow these steps:

1.  Open the Spanner instances page.

2.  Select the names of the Spanner instance and the database that you want to query.

3.  Click **Spanner Studio** in the left navigation panel.

4.  Type the query in the text field, and then click **Run** .

5.  Click **Explanation** . The Google Cloud console displays a visual execution plan for your query.

    ![Visual query execution plan in Spanner Studio showing color-coded machine groups, Query summary, Prominent operators, and Query execution timeline](https://docs.cloud.google.com/static/spanner/docs/images/query-plan-visualizer-color.png)

For more information on how to understand visual plans and use them to debug your queries, see [Tune a query using the query plan visualizer](https://docs.cloud.google.com/spanner/docs/tune-query-with-visualizer) .

You can also view samples of historic query plans and compare the performance of a query over time for certain queries. To learn more, see [Sampled query plans](https://docs.cloud.google.com/spanner/docs/query-execution-plans#sampled-plans) .

## Use secondary indexes

Like other relational databases, Spanner offers secondary indexes, which you can use to retrieve data using either a SQL statement or Spanner's read interface. Using a secondary index in a SQL query lets you specify *how* you want Spanner to obtain the results. Specifying a secondary index can speed up query execution.

For example, suppose you wanted to fetch the IDs of all the singers with a specific last name. One way to write such a SQL query is:

```sql
SELECT s.SingerId
FROM Singers AS s
WHERE s.LastName = 'Smith';
```

This query would return the results that you expect, but it might take a long time to return the results. The timing would depend on the number of rows in the `Singers` table and how many satisfy the predicate `WHERE s.LastName = 'Smith'` . If there is no secondary index that contains the `LastName` column to read from, the query plan would read the entire `Singers` table to find rows that match the predicate. Reading the entire table is called a *full table scan* . A full table scan is an expensive way to obtain the results when the table contains only a small percentage of `Singers` with that last name.

You can improve the performance of this query by defining a secondary index on the last name column:

```sql
CREATE INDEX SingersByLastName ON Singers (LastName);
```

Because the secondary index `SingersByLastName` contains the indexed table column `LastName` and the primary key column `SingerId` , Spanner can fetch all the data from the much smaller index table instead of scanning the full `Singers` table.

In this scenario, Spanner automatically uses the secondary index `SingersByLastName` when executing the query. On a newly created database, the query optimizer might not select the index until it has collected statistics, which can take up to three days unless you construct a statistics package manually. For more information, see [Optimizer statistics for newly created databases](https://docs.cloud.google.com/spanner/docs/troubleshooting-query-performance-regressions#new-database-statistics) .

For queries that are critical for your workload, you can explicitly tell Spanner to use the index for more consistent performance. To do so, specify an [index directive](https://docs.cloud.google.com/spanner/docs/secondary-indexes#index_directive) in the `FROM` clause:

### GoogleSQL

```googlesql
SELECT s.SingerId
FROM Singers@{FORCE_INDEX=SingersByLastName} AS s
WHERE s.LastName = 'Smith';
```

### PostgreSQL

```
SELECT s.SingerId
FROM Singers /*@ FORCE_INDEX=SingersByLastName */ AS s
WHERE s.LastName = 'Smith';
```

If you're using [named schemas](https://docs.cloud.google.com/spanner/docs/schema-and-data-model#named-schemas) , use the following syntax for the `FROM` clause:

### GoogleSQL

```googlesql
FROM NAMED_SCHEMA_NAME.TABLE_NAME@{FORCE_INDEX="NAMED_SCHEMA_NAME.TABLE_INDEX_NAME"}
```

### PostgreSQL

```
FROM NAMED_SCHEMA_NAME.TABLE_NAME /*@ FORCE_INDEX = TABLE_INDEX_NAME */
```

Now suppose you also wanted to fetch the singer's first name in addition to the ID. Even though the `FirstName` column is not contained in the index, you can still specify the index directive as before:

### GoogleSQL

```googlesql
SELECT s.SingerId, s.FirstName
FROM Singers@{FORCE_INDEX=SingersByLastName} AS s
WHERE s.LastName = 'Smith';
```

### PostgreSQL

```
SELECT s.SingerId, s.FirstName
FROM Singers /*@ FORCE_INDEX=SingersByLastName */ AS s
WHERE s.LastName = 'Smith';
```

You still get a performance benefit from using the index because Spanner doesn't need to do a full table scan when executing the query plan. Instead, it selects the subset of rows that satisfy the predicate from the `SingersByLastName` index, and then does a lookup from the base table `Singers` to fetch the first name for only that subset of rows.

If you want Spanner to not have to fetch any rows from the base table at all, you can store a copy of the `FirstName` column in the index itself:

### GoogleSQL

```googlesql
CREATE INDEX SingersByLastName ON Singers (LastName) STORING (FirstName);
```

### PostgreSQL

```
CREATE INDEX SingersByLastName ON Singers (LastName) INCLUDE (FirstName);
```

Using a `STORING` clause (for the GoogleSQL dialect) or an `INCLUDE` clause (for the PostgreSQL dialect) like this costs extra storage but it provides the following advantages:

- SQL queries that use the index and select columns stored in the `STORING` or `INCLUDE` clause don't require an extra join to the base table.
- Read calls that use the index can read columns stored in the `STORING` or `INCLUDE` clause.

The preceding examples illustrate how secondary indexes can speed up queries when the rows chosen by the `WHERE` clause of a query can be quickly identified using the secondary index.

Another scenario in which secondary indexes can offer performance benefits is for certain queries that return ordered results. For example, suppose you want to fetch all album titles and their release dates in ascending order of release date and descending order of album title. You could write a SQL query as follows:

```sql
SELECT a.AlbumTitle, a.ReleaseDate
FROM Albums AS a
ORDER BY a.ReleaseDate, a.AlbumTitle DESC;
```

Without a secondary index, this query requires a potentially expensive sorting step in the execution plan. You could speed up query execution by defining this secondary index:

```sql
CREATE INDEX AlbumsByReleaseDateTitleDesc on Albums (ReleaseDate, AlbumTitle DESC);
```

Then, rewrite the query to use the secondary index:

### GoogleSQL

```googlesql
SELECT a.AlbumTitle, a.ReleaseDate
FROM Albums@{FORCE_INDEX=AlbumsByReleaseDateTitleDesc} AS a
ORDER BY a.ReleaseDate, a.AlbumTitle DESC;
```

### PostgreSQL

```
SELECT a.AlbumTitle, a.ReleaseDate
FROM Albums /*@ FORCE_INDEX=AlbumsByReleaseDateTitleDesc */ AS a
ORDER BY a.ReleaseDate, a.AlbumTitle DESC;
```

This query and index definition meet both of the following criteria:

- To remove the sorting step, ensure that the column list in the `ORDER BY` clause is a prefix of the index key list, and that each column has the same sort direction ( `ASC` or `DESC` ) as the corresponding index key column.
- To avoid joining back from the base table to fetch any missing columns, ensure that the index covers all columns in the table that the query uses.

Although secondary indexes can speed up common queries, adding secondary indexes can add latency to your commit operations, because each secondary index typically requires involving an extra node in each commit. For most workloads, having a few secondary indexes is fine. However, you should consider whether you care more about read or write latency, and consider which operations are most critical for your workload. Benchmark your workload to ensure that it's performing as you expect.

For the complete reference on secondary indexes, refer to [Secondary indexes](https://docs.cloud.google.com/spanner/docs/secondary-indexes) .

## Optimize range key lookups

A common use of a SQL query is to read multiple rows from Spanner based on a list of known keys.

The following best practices help you write efficient queries when fetching data by a range of keys:

- If the list of keys is sparse and not adjacent, then pass the keys in a single array query parameter. Use the `IN UNNEST` operator in GoogleSQL or the `= ANY` operator in PostgreSQL.

  For example, if your key list is `{1, 5, 1000}` , write the query like this:

  ### GoogleSQL

  ```googlesql
  SELECT *
  FROM Singers AS s
  WHERE s.SingerId IN UNNEST(@KeyList)
  ```

  ### PostgreSQL

  ```
  SELECT *
  FROM Singers AS s
  WHERE s.SingerId = ANY($1)
  ```

  Notes:

  - To match a value against the elements of an array, use the [`IN` operator](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/operators#in_operators) with the [`UNNEST` operator](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#unnest_operator) in GoogleSQL, or the [`= ANY` construct](https://docs.cloud.google.com/spanner/docs/reference/postgresql/arrays#scanning_for_specific_values) in PostgreSQL. PostgreSQL-dialect databases don't support the `IN UNNEST` syntax.

  - The query parameter, which is `@KeyList` for GoogleSQL and `$1` for PostgreSQL, can speed up your query as discussed in the [preceding best practice](https://docs.cloud.google.com/spanner/docs/sql-best-practices#use_query_parameters_to_speed_up_frequently_executed_queries) .

  - Use a single array parameter with the `IN UNNEST` or `= ANY` operator rather than multiple scalar parameters joined with the `OR` operator.

  - If the filtered column is nullable and is indexed by a null-filtered index, then also add an `IS NOT NULL` condition on that column and on every other nullable column that the index filters. Otherwise, Spanner can't use the null-filtered index and might scan the entire table instead. Foreign key [backing indexes](https://docs.cloud.google.com/spanner/docs/foreign-keys/overview#backing-indexes) are null-filtered when any of the foreign key columns is nullable.

    For example, if `Key` is nullable, use one of the following conditions:

    - GoogleSQL: `WHERE t.Key IN UNNEST(@KeyList) AND t.Key IS NOT NULL`
    - PostgreSQL: `WHERE t.Key = ANY($1) AND t.Key IS NOT NULL`

    The `IS NOT NULL` condition is required because the query optimizer doesn't treat an `IN UNNEST` or `= ANY` condition on an array parameter as excluding `NULL` values. For more information, see [Disable indexing of `NULL` values](https://docs.cloud.google.com/spanner/docs/secondary-indexes#null-indexing-disable) .

- If the list of keys is adjacent and within a range, specify the lower and higher limits of the key range in the `WHERE` clause.

  For example, if your key list is `{1,2,3,4,5}` , construct the query as follows:

  ### GoogleSQL

  ```googlesql
  SELECT *
  FROM Singers AS s
  WHERE s.SingerId BETWEEN @min AND @max
  ```

  > **Note:** Here, `@min` and `@max` are query parameters that are bound to the values 1 and 5, respectively.

  ### PostgreSQL

  ```
  SELECT *
  FROM Singers AS s
  WHERE s.SingerId BETWEEN $1 AND $2
  ```

  > **Note:** Here, `$1` and `$2` are query parameters that are bound to the values 1 and 5, respectively.

  This query is only more efficient if the keys in the key range are adjacent. In other words, if your key list is `{1, 5, 1000}` , don't specify the lower and higher limits like in the preceding query because the resulting query would scan through every value between 1 and 1000.

## Optimize joins

Join operations can be expensive because they can significantly increase the number of rows that your query needs to scan, which results in slower queries. In addition to the techniques that you're accustomed to using in other relational databases to optimize join queries, here are some best practices for a more efficient JOIN when using Spanner SQL:

- If possible, join data in interleaved tables by primary key. For example:

```sql
SELECT s.FirstName, a.ReleaseDate
FROM Singers AS s JOIN Albums AS a ON s.SingerId = a.SingerId;
```

```sql
The rows in the interleaved table `Albums` are physically
stored in the same splits as the parent row in `Singers`, as discussed in
[Schema and Data Model](/spanner/docs/schema-and-data-model). Therefore, joins can be
completed locally without sending lots of data across the network.
```

- Use the join directive if you want to force the order of the join. For example:

  ### GoogleSQL

  ```googlesql
  SELECT *
  FROM Singers AS s JOIN@{FORCE_JOIN_ORDER=TRUE} Albums AS a
  ON s.SingerId = a.Singerid
  WHERE s.LastName LIKE '%x%' AND a.AlbumTitle LIKE '%love%';
  ```

  ### PostgreSQL

  ```
  SELECT *
  FROM Singers AS s JOIN/*@ FORCE_JOIN_ORDER=TRUE */ Albums AS a
  ON s.SingerId = a.Singerid
  WHERE s.LastName LIKE '%x%' AND a.AlbumTitle LIKE '%love%';
  ```

  The join directive `FORCE_JOIN_ORDER` tells Spanner to use the join order specified in the query (that is, `Singers JOIN Albums` , not `Albums JOIN Singers` ). The returned results are the same, regardless of the order that Spanner chooses. However, you might want to use this join directive if you notice in the query plan that Spanner has changed the join order and caused undesirable consequences, such as larger intermediate results, or has missed opportunities for seeking rows.

- Use a join directive to choose a join implementation. When you use SQL to query multiple tables, Spanner automatically uses a join method that is likely to make the query more efficient. However, Google advises you to test with different join algorithms. Choosing the right join algorithm can improve latency, memory consumption, or both. This query demonstrates the syntax for using a JOIN directive with the `JOIN_METHOD` hint to choose a `HASH JOIN` :

  ### GoogleSQL

  ```googlesql
  SELECT *
  FROM Singers AS s JOIN@{JOIN_METHOD=HASH_JOIN} Albums AS a
  ON s.SingerId = a.SingerId
  ```

  ### PostgreSQL

  ```
  SELECT *
  FROM Singers AS s JOIN/*@ JOIN_METHOD=HASH_JOIN */ Albums AS a
  ON s.SingerId = a.SingerId
  ```

- If you set the `FORCE_JOIN_ORDER` join hint to `TRUE` for a hash join or an apply join, and you have a `WHERE` clause that is highly selective on one side of the join, put the table that produces the smallest number of rows as the first table in the `FROM` clause of the join. With a forced join order, Spanner uses the left-hand side table as the build side and the right-hand side table as the probe side of a hash join. Similarly, for an apply join, Spanner uses the left-hand side table as the outer side and the right-hand side table as the inner side. Without a forced join order, the query optimizer can swap the join inputs based on cost. To choose the build side of a hash join directly, use the `HASH_JOIN_BUILD_SIDE` join hint together with the `JOIN_METHOD` join hint set to `HASH_JOIN` . For more information, see [GoogleSQL join hints](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#join_hints) , [PostgreSQL join hints](https://docs.cloud.google.com/spanner/docs/reference/postgresql/query-syntax#join-hints) , [Hash join](https://docs.cloud.google.com/spanner/docs/query-operators-binary#hash-join) , and [Apply join](https://docs.cloud.google.com/spanner/docs/query-operators-binary#apply-join) .

- For queries that are critical for your workload, specify the most performant join method and join order in your SQL statements for more consistent performance.

## Minimize cross-split traffic by filtering early

Spanner stores data in [splits](https://docs.cloud.google.com/spanner/docs/schema-and-data-model#database-splits) that different servers can serve. When a query reads from many splits, [distributed operators](https://docs.cloud.google.com/spanner/docs/query-operators-distributed) , such as distributed union and distributed apply, send subqueries to remote servers and combine the results.

The query optimizer pushes filters below distributed operators when it can. If your application logic lets you add a filter or aggregation that the optimizer can't infer, include it in the query so that Spanner evaluates it on the remote servers before the results are combined. The fewer rows that the remote subqueries return, the less data Spanner transfers between servers, which can reduce query latency and CPU usage.

To check where filters and aggregations are applied, examine the distributed operators in the [query execution plan](https://docs.cloud.google.com/spanner/docs/query-execution-plans) . Check whether filters or aggregations run below the distributed operators rather than only above them, and check the **Remote calls** statistic on distributed union and distributed apply operators. A high number of remote calls can indicate that the query makes a remote call for each row, which adds network latency. On a distributed apply operator, compare remote calls to the number of input rows. On a distributed union operator, compare remote calls to the number of rows returned.

## Optimize queries with timestamp predicate pushdown

Timestamp predicate pushdown is a query optimization technique used in Spanner to improve the efficiency of queries that use timestamps and data with an [age-based tiered storage policy](https://docs.cloud.google.com/spanner/docs/create-manage-locality-groups#create-age-based-policy) . With this optimization, the filtering operations on timestamp columns are performed as early as possible in the query execution plan. This can significantly reduce the amount of data that is processed and improves overall query performance.

With timestamp predicate pushdown, the database engine analyzes the query and identifies the timestamp filter. It then "pushes down" this filter to the storage layer, so that only the relevant data based on the timestamp criteria is read from SSD. This minimizes the amount of data that is processed and transferred, resulting in faster query execution.

To optimize queries to only access data stored on SSD, the following must apply:

- The query must allow timestamp predicate pushdown. Spanner applies this optimization by default, unless you set the `ALLOW_TIMESTAMP_PREDICATE_PUSHDOWN` statement hint to `FALSE` . For more information, see [GoogleSQL statement hints](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#statement_hints) and [PostgreSQL statement hints](https://docs.cloud.google.com/spanner/docs/reference/postgresql/query-syntax#statement-hints) .

- The query must use an age-based restriction equal to or less than the age specified in the data's spill policy (set with the `ssd_to_hdd_spill_timespan` setting in the `CREATE LOCALITY GROUP` or `ALTER LOCALITY GROUP` DDL statement). For more information, see [GoogleSQL `LOCALITY GROUP` statements](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-definition-language#locality-group-statements) and [PostgreSQL `LOCALITY GROUP` statements](https://docs.cloud.google.com/spanner/docs/reference/postgresql/data-definition-language#locality-group-statements) .

- The column being filtered in the query must be a timestamp column that contains the commit timestamp. For details on how to create a commit timestamp column, see [Commit timestamps in GoogleSQL](https://docs.cloud.google.com/spanner/docs/commit-timestamp) and [Commit timestamps in PostgreSQL](https://docs.cloud.google.com/spanner/docs/commit-timestamp-postgresql) . The columns that the query reads must be updated together with the commit timestamp column, and reside within the same locality group, which has an age-based tiered storage policy.

  If some of the columns that the query reads for a row reside on SSD and others reside on HDD, then the performance of the query might be worse with this optimization. Age-based tiered storage moves each cell to HDD based on that cell's commit timestamp, so columns that are updated at different times can age to HDD at different times. In this case, the query has to fill in the older column values from HDD for each matching row, which slows down the query. To prevent this issue, routinely update all the columns that the query reads in the same transaction, so that all columns share the same commit timestamp and benefit from the optimization.

The following example queries read singer information that was updated in the last 12 hours. The examples assume that the `Singers` table has a commit timestamp column named `ModificationTime` and uses a locality group with an age-based tiered storage policy. The statement hint makes the optimization explicit for the query:

### GoogleSQL

```googlesql
@{allow_timestamp_predicate_pushdown=TRUE}
SELECT s.SingerInfo
FROM Singers AS s
WHERE s.ModificationTime > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 12 HOUR);
```

### PostgreSQL

```
/*@allow_timestamp_predicate_pushdown=TRUE*/
SELECT s.SingerInfo
FROM Singers AS s
WHERE s.ModificationTime > CURRENT_TIMESTAMP - INTERVAL '12 hours';
```

If this optimization slows down a query because the query has to fill in data from HDD, set the hint to `FALSE` for that query.

## Avoid large reads inside read-write transactions

[Read-write transactions](https://docs.cloud.google.com/spanner/docs/transactions#read-write_transactions) allow a sequence of zero or more reads or SQL queries, and can include a set of mutations, before a call to commit. To maintain the consistency of your data, Spanner acquires locks when reading and writing rows in your tables and indexes. For more information about locking, see [Life of Reads and Writes](https://docs.cloud.google.com/spanner/docs/whitepapers/life-of-reads-and-writes) .

With the default serializable isolation level and pessimistic concurrency control, reads in a read-write transaction acquire locks. In this mode, performing a read or SQL query that reads a large number of rows (for example `SELECT * FROM Singers` ) means that no other transactions can write to the rows that you've read until your transaction is either committed or aborted. Reads don't acquire locks when you use [optimistic concurrency control](https://docs.cloud.google.com/spanner/docs/concurrency-control#optimistic_concurrency_control) . By default, reads also don't acquire locks when you use [repeatable read isolation](https://docs.cloud.google.com/spanner/docs/isolation-levels#repeatable-read) . However, if you use repeatable read isolation with pessimistic concurrency control, reads with the `FOR UPDATE` clause or the `LOCK_SCANNED_RANGES` hint set to `exclusive` acquire exclusive locks. For more information, see [Read-write transactions](https://docs.cloud.google.com/spanner/docs/transactions#read-write_transactions) .

Furthermore, because your transaction is processing a large number of rows, it's likely to take longer than a transaction that reads a much smaller range of rows (for example `SELECT LastName FROM Singers WHERE SingerId = 7` ), which further exacerbates the problem and reduces system throughput.

So, try to avoid large reads (for example, full table scans or massive join operations) in your transactions, unless you're willing to accept lower write throughput.

In some cases, the following pattern can yield better results:

1.  Do your large reads inside a [read-only transaction](https://docs.cloud.google.com/spanner/docs/transactions#read-only_transactions) . Read-only transactions allow for higher aggregate throughput because they don't use locks.
2.  Optional: Do any processing required on the data you just read.
3.  Start a read-write transaction.
4.  Verify that the critical rows have not changed values since you performed the read-only transaction in step 1.
    - If the rows have changed, roll back your transaction and start again at step 1.
    - If everything looks okay, commit your mutations.

One way to ensure that you're avoiding large reads in read-write transactions is to look at the execution plans that your queries generate.

## Use ORDER BY to ensure the ordering of your SQL results

If you're expecting a certain ordering for the results of a `SELECT` query, explicitly include the `ORDER BY` clause. For example, if you want to list all singers in primary key order, use this query:

```sql
SELECT * FROM Singers
ORDER BY SingerId;
```

Spanner guarantees result ordering only if the `ORDER BY` clause is present in the query. In other words, consider this query without the `ORDER BY` :

```sql
SELECT * FROM Singers;
```

Spanner does not guarantee that the results of this query will be in primary key order. Furthermore, the ordering of results can change at any time and is not guaranteed to be consistent from invocation to invocation. If a query has an `ORDER BY` clause, and Spanner uses an index that provides the required order, then Spanner doesn't explicitly sort the data. Therefore, don't worry about the performance impact of including this clause. You can check whether an explicit sort operation is included in the execution by looking at the query plan.

## Use STARTS_WITH instead of LIKE

Because Spanner does not evaluate parameterized `LIKE` patterns until execution time, Spanner must read all rows and evaluate them against the `LIKE` expression to filter out rows that don't match.

When a parameterized `LIKE` pattern has the form `foo%` (that is, it starts with a fixed string and ends with a single wildcard percent) and the column is indexed, use the `STARTS_WITH` function with a prefix parameter instead of the `LIKE` operator. This option lets Spanner more effectively optimize the query execution plan. Spanner optimizes `LIKE` patterns of this form when you write them as constant literals.

The `STARTS_WITH` function matches every character in the prefix literally. Unlike the `LIKE` operator, it doesn't treat the percent sign ( `%` ) or the underscore ( `_` ) as a wildcard, or the backslash (\`\`) as an escape character.

👎 Not recommended:

### GoogleSQL

```googlesql
SELECT a.AlbumTitle FROM Albums a
WHERE a.AlbumTitle LIKE @like_clause;
```

> **Note:** This example assumes `@like_clause` is bound to `'Love%'` .

### PostgreSQL

```
SELECT a.AlbumTitle FROM Albums a
WHERE a.AlbumTitle LIKE $1;
```

> **Note:** This example assumes `$1` is bound to `'Love%'` .

👍 Recommended:

### GoogleSQL

```googlesql
SELECT a.AlbumTitle FROM Albums a
WHERE STARTS_WITH(a.AlbumTitle, @prefix);
```

> **Note:** This example assumes `@prefix` is bound to `'Love'` . This query is more efficient than the previous query. It runs faster if an index is defined on `Albums.AlbumTitle` .

### PostgreSQL

```
SELECT a.AlbumTitle FROM Albums a
WHERE STARTS_WITH(a.AlbumTitle, $1);
```

> **Note:** This example assumes `$1` is bound to `'Love'` . This query is more efficient than the previous query. It runs faster if an index is defined on `Albums.AlbumTitle` .

## Use commit timestamps

If your application needs to query data written after a particular time, add commit timestamp columns to the relevant tables. Commit timestamps enable a Spanner optimization that can reduce the I/O of queries whose `WHERE` clauses restrict results to rows written more recently than a specific time.

Learn more about this optimization [with GoogleSQL-dialect databases](https://docs.cloud.google.com/spanner/docs/commit-timestamp#optimize) or [with PostgreSQL-dialect databases](https://docs.cloud.google.com/spanner/docs/commit-timestamp-postgresql#optimize) .
