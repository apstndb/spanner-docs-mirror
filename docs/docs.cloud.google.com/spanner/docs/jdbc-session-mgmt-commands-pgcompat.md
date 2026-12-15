---
name: documents/docs.cloud.google.com/spanner/docs/jdbc-session-mgmt-commands-pgcompat
uri: https://docs.cloud.google.com/spanner/docs/jdbc-session-mgmt-commands-pgcompat
title: JDBC session management commands (PostgreSQL)
description: Manage sessions in Spanner PostgreSQL-dialect databases using JDBC session management commands when connecting via the open-source JDBC driver.
data_source: docs.cloud.google.com
---

The Spanner JDBC driver (Java Database Connectivity) supports session management statements, which let you modify the state of your connection, run transactions, and efficiently run batches of statements.

The following commands apply to PostgreSQL-dialect databases.

> **Note:** You can use session management statements only with the Spanner JDBC driver. Session management statements don't work in the client libraries, the Google Cloud CLI, or the JDBC driver created by Simba.

## Connection statements

The following statements make changes to or display properties of the current connection.

#### SPANNER.READONLY

A boolean indicating whether or not the connection is in read-only mode. The default is `false` .

```sql
SHOW [VARIABLE] SPANNER.READONLY
SET SPANNER.READONLY {TO|=} { true | false }
```

You can change the value of this property only while there is no active transaction.

##### Example: Read-only transaction (Click to expand)

The following example shows how to use this property to run read-only transactions in Spanner.

```sql
SET SPANNER.READONLY = TRUE;
-- This transaction is a read-only transaction.
BEGIN TRANSACTION;

-- The following two queries both use the read-only transaction.
SELECT FirstName, LastName
FROM Singers
ORDER BY LastName;

SELECT Title
FROM Albums
ORDER BY Title;

-- This shows the read timestamp that was used for the two queries.
SHOW SPANNER.READ_TIMESTAMP;

-- This marks the end of the read-only transaction. The next statement starts
-- a new read-only transaction.
COMMIT;
```

#### AUTOCOMMIT

A boolean indicating whether or not the connection is in autocommit mode. The default is `true` .

```sql
SHOW [VARIABLE] AUTOCOMMIT
SET AUTOCOMMIT {TO|=} { true | false }
```

You can change the value of this property only when there is no active transaction.

When `AUTOCOMMIT` is set to false, a new transaction is initiated automatically after you run `COMMIT` or `ROLLBACK` . The first statement that you run starts the transaction.

##### Example: Autocommit (Click to expand)

The following example shows how to use the \`autocommit\` property.

```sql
-- The default value for AUTOCOMMIT is true.
SHOW AUTOCOMMIT;

-- This insert statement is automatically committed after it is run, as
-- the connection is in autocommit mode.
INSERT INTO T (id, col_a, col_b) VALUES (1, 100, 1);

-- Turning off autocommit means that a new transaction is automatically started
-- when the next statement is run.
SET AUTOCOMMIT = FALSE;
-- The following statement starts a new transaction.
INSERT INTO T (id, col_a, col_b) VALUES (2, 200, 2);

-- This statement uses the same transaction as the previous statement.
INSERT INTO T (id, col_a, col_b) VALUES (3, 300, 3);

-- Commit the current transaction with the two INSERT statements.
COMMIT;

-- Transactions can also be run in autocommit mode by running the BEGIN
-- statement.
SET AUTOCOMMIT = FALSE;

-- Run a transaction while in autocommit mode.
BEGIN;
INSERT INTO T (id, col_a, col_b) VALUES (4, 400, 4);
INSERT INTO T (id, col_a, col_b) VALUES (5, 500, 5);
COMMIT;
```

#### SPANNER.RETRY_ABORTS_INTERNALLY

A boolean indicating whether the connection automatically retries aborted transactions. The default is `true` .

```sql
SHOW [VARIABLE] SPANNER.RETRY_ABORTS_INTERNALLY
SET SPANNER.RETRY_ABORTS_INTERNALLY {TO|=} { true | false }
```

You can change the value of this property only after a transaction has started (see [`BEGIN TRANSACTION`](https://docs.cloud.google.com/spanner/docs/jdbc-session-mgmt-commands-pgcompat#start_a_transaction) ) and before any statements are run within the transaction.

When you set `SPANNER.RETRY_ABORTS_INTERNALLY` to true, the connection keeps a checksum of all data that the connection returns to the client application. The connection uses the checksum to retry the transaction if Spanner aborts the transaction.

The default value is `true` . We recommend setting this value to `false` if your application already retries aborted transactions.

#### SPANNER.AUTOCOMMIT_DML_MODE

A `STRING` property indicating the autocommit mode for [Data Manipulation Language (DML)](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/dml-syntax) statements.

```sql
SHOW [VARIABLE] SPANNER.AUTOCOMMIT_DML_MODE
SET SPANNER.AUTOCOMMIT_DML_MODE {TO|=} { 'TRANSACTIONAL' | 'PARTITIONED_NON_ATOMIC' }
```

The possible values are:

- In `TRANSACTIONAL` mode, the driver runs DML statements as separate atomic transactions. The driver creates a new transaction, runs the DML statement, and either commits the transaction upon successful execution or rolls back the transaction in the case of an error.
- In `PARTITIONED_NON_ATOMIC` mode, the driver runs DML statements as [partitioned update statements](https://docs.cloud.google.com/spanner/docs/dml-partitioned) . A partitioned update statement can run as a series of many transactions, each covering a subset of the rows impacted. The partitioned statement provides weakened semantics in exchange for better scalability and performance.

The default is `TRANSACTIONAL` .

##### Example: Partitioned DML (Click to expand)

The following example shows how to run \[Partitioned DML\](/spanner/docs/dml-partitioned) by using the Spanner JDBC driver.

```sql
-- Change autocommit DML mode to use Partitioned DML.
SET SPANNER.AUTOCOMMIT_DML_MODE = 'PARTITIONED_NON_ATOMIC';

-- Delete all singers that have been marked as inactive.
-- This statement is run using Partitioned DML.
DELETE
FROM singers
WHERE active=false;

-- Change DML mode back to standard `TRANSACTIONAL`.
SET SPANNER.AUTOCOMMIT_DML_MODE = 'TRANSACTIONAL';
```

#### STATEMENT_TIMEOUT

A property of type `STRING` indicating the current timeout value for statements.

```sql
SHOW [VARIABLE] STATEMENT_TIMEOUT
SET STATEMENT_TIMEOUT {TO|=} { '<int8>{ s | ms | us | ns }' | <int8> | DEFAULT }
```

The `int8` value is a whole number followed by a suffix indicating the time unit. `DEFAULT` means 0 seconds, which is the equivalent of no timeout. An `int8` number without units indicates ms. If a statement timeout value has been set, statements that take longer than the specified timeout value cause a `java.sql.SQLTimeoutException` error and invalidate the transaction.

The supported time units are:

- `s` : seconds
- `ms` : milliseconds
- `us` : microseconds
- `ns` : nanoseconds

The default is 0, which means no timeout.

A statement timeout during a transaction invalidates the transaction, all subsequent statements in the invalidated transaction (except `ROLLBACK` ) fail, and the Spanner JDBC driver throws a `java.sql.SQLTimeoutException` .

#### SPANNER.READ_ONLY_STALENESS

A property of type `STRING` indicating the current [read-only staleness setting](https://docs.cloud.google.com/spanner/docs/timestamp-bounds) that Spanner uses for read-only transactions and queries in `AUTOCOMMIT` mode.

```
SHOW [VARIABLE] SPANNER.READ_ONLY_STALENESS
SET SPANNER.READ_ONLY_STALENESS {TO|=} staleness_type

staleness_type:

{ 'STRONG' 
  | 'MIN_READ_TIMESTAMP timestamp'
  | 'READ_TIMESTAMP timestamp'
  | 'MAX_STALENESS <int8>{ s | ms | us | ns }'
  | 'EXACT_STALENESS <int8>{ s | ms | us | ns }' }
```

The [read-only staleness](https://docs.cloud.google.com/spanner/docs/timestamp-bounds) value applies to all subsequent read-only transactions and for all queries in `AUTOCOMMIT` mode.

The default is `STRONG` .

The timestamp bound options are as follows:

- `STRONG` tells Spanner to perform a [strong read](https://docs.cloud.google.com/spanner/docs/timestamp-bounds#strong) .
- `MAX_STALENESS` defines the time interval Spanner uses to perform a [bounded staleness read](https://docs.cloud.google.com/spanner/docs/timestamp-bounds#bounded_staleness) , relative to `now()` .
- `MIN_READ_TIMESTAMP` defines an absolute time Spanner uses to perform a [bounded staleness read](https://docs.cloud.google.com/spanner/docs/timestamp-bounds#bounded_staleness) .
- `EXACT_STALENESS` defines the time interval Spanner uses to perform an [exact staleness read](https://docs.cloud.google.com/spanner/docs/timestamp-bounds#exact_staleness) , relative to `now()` .
- `READ_TIMESTAMP` defines an absolute time Spanner uses to perform an exact staleness read.

Timestamps must use the following format:

```
YYYY-[M]M-[D]DT[[H]H:[M]M:[S]S[.DDDDDD]][timezone]
```

The supported time units for setting `MAX_STALENESS` and `EXACT_STALENESS` values are:

- `s` : seconds
- `ms` : milliseconds
- `us` : microseconds
- `ns` : nanoseconds

You can modify the value of this property only while there is no active transaction.

> **Note:** You can use the values `MIN_READ_TIMESTAMP` and `MAX_STALENESS` only for queries in `AUTOCOMMIT` mode.

##### Example: Read-only staleness (Click to expand)

The following example shows how to run queries by using a custom staleness value with the Spanner JDBC driver.

```sql
-- Set the read-only staleness to MAX_STALENESS 10 seconds.
SET SPANNER.READ_ONLY_STALENESS = 'MAX_STALENESS 10s';

-- Run a query in auto-commit mode. This returns results that are up to
-- 10 seconds stale.
SELECT FirstName, LastName
FROM Singers
ORDER BY LastName;

-- Read-only staleness can also be applied to read-only transactions.
-- MAX_STALENESS is only allowed for queries in autocommit mode.
-- Change the staleness to EXACT_STALENESS and start a read-only transaction.
SET SPANNER.READ_ONLY_STALENESS = 'EXACT_STALENESS 10s';
BEGIN;
SET TRANSACTION READ ONLY;

SELECT FirstName, LastName
FROM Singers
ORDER BY LastName;

SELECT Title, SingerId
FROM Albums
ORDER BY Title;

COMMIT;

-- Set the read staleness to an exact timestamp.
SET SPANNER.READ_ONLY_STALENESS = 'READ_TIMESTAMP 2024-01-26T10:36:00Z';

SELECT FirstName, LastName
FROM Singers
ORDER BY LastName;
```

#### SPANNER.OPTIMIZER_VERSION

A property of type `STRING` indicating the [optimizer version](https://docs.cloud.google.com/spanner/docs/query-optimizer/versions) . The version is either an integer or ' `LATEST` '.

```sql
SHOW [VARIABLE] SPANNER.OPTIMIZER_VERSION
SET SPANNER.OPTIMIZER_VERSION {TO|=} { 'version'|'LATEST'|'' }
```

Sets the version of the optimizer to be used for all the following statements on the connection. If the optimizer version is set to `''` (the empty string), then Spanner uses the latest version. If no optimizer version is set, Spanner uses the optimizer version that is set at the database level.

The default is `''` .

##### Example: Optimizer version (Click to expand)

The following example shows how to run queries by using a specific \[optimizer version\](/spanner/docs/query-optimizer/versions) with the Spanner JDBC driver.

```sql
-- Set the optimizer version to 5 and run a query.
SET SPANNER.OPTIMIZER_VERSION = '5';

SELECT FirstName, LastName
FROM Singers
ORDER BY LastName;

-- Run the same query with the latest optimizer version.
SET SPANNER.OPTIMIZER_VERSION = 'LATEST';

SELECT FirstName, LastName
FROM Singers
ORDER BY LastName;

-- Revert back to using the default optimizer version that has been set for the
-- database.
SET SPANNER.OPTIMIZER_VERSION = '';

SELECT FirstName, LastName
FROM Singers
ORDER BY LastName;
```

#### SPANNER.OPTIMIZER_STATISTICS_PACKAGE

A property of type `STRING` indicating the current [optimizer statistics package](https://docs.cloud.google.com/spanner/docs/query-optimizer/manage-query-optimizer) that is used by this connection.

```sql
SHOW [VARIABLE] SPANNER.OPTIMIZER_STATISTICS_PACKAGE
SET SPANNER.OPTIMIZER_STATISTICS_PACKAGE {TO|=} { 'package'|'' }
```

Sets the optimizer statistics package to use for all following statements on the connection. `<package>` must be a valid package name. If no optimizer statistics package is set, Spanner uses the optimizer statistics package that is set at the database level.

The default is `''` .

##### Example: Optimizer statistics package (Click to expand)

The following example shows how to run queries by using a specific \[optimizer statistics package\](/spanner/docs/query-optimizer/versions) with the Spanner JDBC driver.

```sql
-- Show the available optimizer statistics packages in this database.
SELECT * FROM INFORMATION_SCHEMA.SPANNER_STATISTICS;

-- Set the optimizer statistics package and run a query.
SET SPANNER.OPTIMIZER_STATISTICS_PACKAGE = 'auto_20240124_06_47_29UTC';

SELECT FirstName, LastName
FROM Singers
ORDER BY LastName;

-- Run the same query with the default optimizer statistics package.
SET SPANNER.OPTIMIZER_STATISTICS_PACKAGE = '';

SELECT FirstName, LastName
FROM Singers
ORDER BY LastName;
```

#### SPANNER.RETURN_COMMIT_STATS

A property of type `BOOL` indicating whether statistics should be returned for transactions on this connection. You can see returned statistics by running the `SHOW SPANNER.COMMIT_RESPONSE` command.

```sql
SHOW [VARIABLE] SPANNER.RETURN_COMMIT_STATS
SET SPANNER.RETURN_COMMIT_STATS {TO|=} { true | false }
```

The default is `false` .

##### Example: Commit statistics (Click to expand)

The following example shows how to view commit statistics for a transaction with the Spanner JDBC driver.

```sql
-- Enable the returning of commit stats.
SET SPANNER.RETURN_COMMIT_STATS = true;

-- Run a transaction.
BEGIN;
INSERT INTO T (id, col_a, col_b)
VALUES (1, 100, 1), (2, 200, 2), (3, 300, 3);
COMMIT;

-- View the commit response with the transaction statistics for the last
-- transaction that was committed.
SHOW SPANNER.COMMIT_RESPONSE;
```

#### SPANNER.RPC_PRIORITY

A property of type `STRING` indicating the relative priority for Spanner requests. The priority acts as a hint to the Spanner scheduler and doesn't guarantee order of execution.

```sql
SHOW [VARIABLE] SPANNER.RPC_PRIORITY
SET SPANNER.RPC_PRIORITY = {'HIGH'|'MEDIUM'|'LOW'|'NULL'}
```

`'NULL'` means that no hint should be included in the request.

The default is `'NULL'` .

You can also use a statement hint to specify the RPC priority:

```sql
/*@RPC_PRIORITY=PRIORITY_LOW*/ SELECT * FROM Albums
```

For more information, see [`Priority`](https://docs.cloud.google.com/spanner/docs/reference/rpc/google.spanner.v1#google.spanner.v1.RequestOptions.Priority) .

## Tags

The following statements manage [request and transaction tags](https://docs.cloud.google.com/spanner/docs/introspection/troubleshooting-with-tags) .

#### SPANNER.STATEMENT_TAG

A property of type `STRING` that contains the request tag for the next statement.

```sql
SHOW [VARIABLE] SPANNER.STATEMENT_TAG
SET SPANNER.STATEMENT_TAG {TO|=} 'tag-name'
```

Sets the request tag for the next statement to be run. You can set only one tag per statement. The tag doesn't span multiple statements. You must set the tag on a per-statement basis. To remove a request tag, set the tag to the empty string ( `''` ).

The default is `''` .

You can set both transaction tags and statement tags for the same statement.

You can also use a statement hint to add a statement tag:

```sql
/*@STATEMENT_TAG='my-tag'*/ SELECT * FROM Albums
```

For more information, see [Troubleshoot with request tags and transaction tags](https://docs.cloud.google.com/spanner/docs/introspection/troubleshooting-with-tags) .

##### Example: Statement tags (Click to expand)

The following example shows how to set statement tags with the Spanner JDBC driver.

```sql
-- Set the statement tag that should be included with the next statement.
SET SPANNER.STATEMENT_TAG = 'tag1';
SELECT FirstName, LastName
FROM Singers
ORDER BY LastName;

-- The statement tag property is cleared after each statement execution.
SHOW SPANNER.STATEMENT_TAG;
-- Set another tag for the next statement.
SET SPANNER.STATEMENT_TAG = 'tag2';
SELECT Title
FROM Albums
ORDER BY Title;

-- Set a statement tag with a query hint.
/*@STATEMENT_TAG='tag3'*/
SELECT TrackNumber, Title
FROM Tracks
WHERE AlbumId=1 AND SingerId=1
ORDER BY TrackNumber;
```

#### SPANNER.TRANSACTION_TAG

A property of type `STRING` that contains the transaction tag for the next transaction.

```sql
SHOW [VARIABLE] SPANNER.TRANSACTION_TAG
SET SPANNER.TRANSACTION_TAG {TO|=} 'tag-name'
```

Sets the transaction tag for the current transaction to be run. You can set only one tag per transaction. The tag doesn't span multiple transactions. You must set the tag on a per-transaction basis. To remove a transaction tag, set the tag to the empty string ( `''` ). You must set the transaction tag before you run any statements in the transaction.

The default is `''` .

You can set both transaction tags and statement tags for the same statement.

For more information, see [Troubleshoot with request tags and transaction tags](https://docs.cloud.google.com/spanner/docs/introspection/troubleshooting-with-tags) .

##### Example: Transaction tags (Click to expand)

The following example shows how to set transaction tags with the Spanner JDBC driver.

```sql
BEGIN;
-- Set the transaction tag for the current transaction.
SET SPANNER.TRANSACTION_TAG = 'transaction-tag-1';

-- Set the statement tag that should be included with the next statement.
-- The statement will include both the statement tag and the transaction tag.
SET SPANNER.STATEMENT_TAG = 'select-statement';
SELECT FirstName, LastName
FROM Singers
ORDER BY LastName;

-- The statement tag property is cleared after each statement execution.
SHOW SPANNER.STATEMENT_TAG;

-- Set another tag for the next statement.
SET SPANNER.STATEMENT_TAG = 'insert-statement';
INSERT INTO T (id, col_a, col_b)
VALUES (1, 100, 1);

COMMIT;

-- The transaction tag property is cleared when the transaction finishes.
SHOW SPANNER.TRANSACTION_TAG;
```

## Transaction statements

The following statements manage and commit Spanner transactions.

#### TRANSACTION ISOLATION LEVEL

```sql
SHOW [VARIABLE] TRANSACTION ISOLATION LEVEL
```

Returns a result set with one row and one column of type `STRING` . Returned value is always `serializable` .

#### SPANNER.READ_TIMESTAMP

```sql
SHOW [VARIABLE] SPANNER.READ_TIMESTAMP
```

Returns a result set with one row and one column of type `TIMESTAMP` containing the read timestamp of the most recent read-only transaction. This statement returns a timestamp only when either a read-only transaction is still active and has run at least one query, or immediately after a read-only transaction is committed and before a new transaction starts. Otherwise, the result is `NULL` .

##### Example: Read timestamp (Click to expand)

The following example shows how to view the last read timestamp for a read-only operation with the Spanner JDBC driver.

```sql
-- Run a query in autocommit mode using the default read-only staleness
-- (strong).
SELECT FirstName, LastName
FROM Singers
ORDER BY LastName;

-- Show the read timestamp that was used for the previous query.
SHOW SPANNER.READ_TIMESTAMP;

-- Set a non-deterministic read-only staleness and run the same query.
SET SPANNER.READ_ONLY_STALENESS = 'MAX_STALENESS 20s';

SELECT FirstName, LastName
FROM Singers
ORDER BY LastName;

-- Show the read timestamp that was used for the previous query. The timestamp
-- is determined by Spanner, and is guaranteed to be no less than
-- 20 seconds stale.
SHOW SPANNER.READ_TIMESTAMP;

-- The read timestamp of a read-only transaction can also be retrieved.
SET SPANNER.READ_ONLY_STALENESS = 'STRONG';
BEGIN;
SET TRANSACTION READ ONLY;

SELECT FirstName, LastName
FROM Singers
ORDER BY LastName;

-- Show the read timestamp of the current read-only transaction. All queries in
-- this transaction will use this read timestamp.
SHOW SPANNER.READ_TIMESTAMP;

SELECT Title
FROM Albums
ORDER BY Title;

-- The read timestamp is the same as for the previous query, as all queries in
-- the same transaction use the same read timestamp.
SHOW SPANNER.READ_TIMESTAMP;

COMMIT;
```

#### SPANNER.COMMIT_TIMESTAMP

```sql
SHOW [VARIABLE] SPANNER.COMMIT_TIMESTAMP
```

Returns a result set with one row and one column of type `TIMESTAMP` containing the commit timestamp of the last read-write transaction that Spanner committed. This statement returns a timestamp only when you run it after you commit a read-write transaction and before you run any subsequent `SELECT` , `DML` , or schema change statements. Otherwise, the result is `NULL` .

##### Example: Commit timestamp (Click to expand)

The following example shows how to view the last commit timestamp for a write operation with the Spanner JDBC driver.

```sql
-- Run a DML statement.
INSERT INTO T (id, col_a, col_b)
VALUES (1, 100, 1), (2, 200, 2), (3, 300, 3);

-- Show the timestamp that the statement was committed.
SHOW SPANNER.COMMIT_TIMESTAMP;
```

#### SPANNER.COMMIT_RESPONSE

```sql
SHOW [VARIABLE] SPANNER.COMMIT_RESPONSE
```

Returns a result set with one row and two columns:

- `COMMIT_TIMESTAMP` (type= `TIMESTAMP` ) indicates when the most recent transaction was committed.
- `MUTATION_COUNT` (type= `INT64` ) indicates how many mutations were applied in the committed transaction. This value is always empty when run on the emulator.

The mutation count is available only if `SET SPANNER.RETURN_COMMIT_STATS` was set to `true` prior to the transaction commit.

##### Example: Commit response (Click to expand)

The following example shows how to view the last commit response for a write operation with the Spanner JDBC driver.

```sql
-- Enable returning commit stats in addition to the commit timestamp.
SET SPANNER.RETURN_COMMIT_STATS = true;

-- Run a DML statement.
INSERT INTO T (id, col_a, col_b)
VALUES (1, 100, 1), (2, 200, 2), (3, 300, 3);

-- Show the timestamp that the statement was committed.
SHOW SPANNER.COMMIT_RESPONSE;
```

#### { START \| BEGIN } \[ TRANSACTION \| WORK \]

```sql
{ START | BEGIN } [ TRANSACTION | WORK ] [{ READ ONLY | READ WRITE }]
```

Starts a new transaction. The keywords `TRANSACTION` and `WORK` are optional, equivalent, and have no effect.

- Use `COMMIT` or `ROLLBACK` to terminate a transaction.
- If you have enabled [`AUTOCOMMIT` mode](https://docs.cloud.google.com/spanner/docs/jdbc-session-mgmt-commands-pgcompat#autocommit) , this statement temporarily takes the connection out of `AUTOCOMMIT` mode. The connection returns to `AUTOCOMMIT` mode when the transaction ends.
- If `READ ONLY` or `READ WRITE` is not specified, the transaction mode is determined by the default transaction mode of the session. This default is set by using the `SET SESSION CHARACTERISTICS AS TRANSACTION` command, or by setting the `READONLY` variable.

You can run this statement only while there is no active transaction.

##### Example: BEGIN TRANSACTION (Click to expand)

The following example shows how to start different types of transactions with the Spanner JDBC driver.

```sql
-- This starts a transaction using the current defaults of this connection.
-- The value of READONLY determines whether the transaction is a
-- read-write or a read-only transaction.

BEGIN;
INSERT INTO T (id, col_a, col_b)
VALUES (1, 100, 1);
COMMIT;

-- Set READONLY to TRUE to use read-only transactions by default.
SET READONLY=TRUE;

-- This starts a read-only transaction.
BEGIN;
SELECT FirstName, LastName
FROM Singers
ORDER BY LastName;
COMMIT;

-- Add 'READ WRITE' or 'READ ONLY' to the 'BEGIN' command to
-- override the current default of the connection.
SET READONLY=FALSE;
BEGIN READ ONLY;
SELECT FirstName, LastName
FROM Singers
ORDER BY LastName;
COMMIT;
```

#### COMMIT \[TRANSACTION \| WORK\]

```sql
COMMIT [ TRANSACTION | WORK ]
```

Commits the current transaction. The keywords `TRANSACTION` and `WORK` are optional and equivalent, and have no effect.

- Committing a read-write transaction makes all updates of this transaction visible to other transactions and releases all of the transaction's locks on Spanner.
- Committing a read-only transaction ends the current read-only transaction. Any subsequent statement starts a new transaction. There is no semantic difference between `COMMIT` and `ROLLBACK` for a read-only transaction.

You can run this statement only while there is an active transaction.

##### Example: COMMIT TRANSACTION (Click to expand)

The following example shows how to commit a transaction with the Spanner JDBC driver.

```sql
-- Run a regular read-write transaction.
BEGIN;
INSERT INTO T (id, col_a, col_b)
VALUES (1, 100, 1);
COMMIT;

-- Run a read-only transaction. Read-only transactions also need to be
-- either committed or rolled back in the Spanner JDBC driver in order
-- to mark the end of the transaction.
BEGIN READ ONLY;
SELECT FirstName, LastName
FROM Singers
ORDER BY LastName;
COMMIT;
```

#### { ABORT \| ROLLBACK } \[TRANSACTION \| WORK\]

```sql
{ ABORT | ROLLBACK } [TRANSACTION | WORK]
```

Performs a `ROLLBACK` of the current transaction. The keywords `TRANSACTION` and `WORK` are optional and equivalent, and have no effect.

- Performing a `ROLLBACK` of a read-write transaction clears any buffered mutations, rolls back the transaction on Spanner, and releases any locks the transaction held.
- Performing a `ROLLBACK` of a read-only transaction ends the current read-only transaction. Any subsequent statements start a new transaction. There is no semantic difference between `COMMIT` and `ROLLBACK` for a read-only transaction on a connection.

You can run this statement only while there is an active transaction.

##### Example: ROLLBACK TRANSACTION (Click to expand)

The following example shows how to roll back a transaction with the Spanner JDBC driver.

```sql
-- Use ROLLBACK to undo the effects of a transaction.
BEGIN;
INSERT INTO T (id, col_a, col_b)
VALUES (1, 100, 1);
-- This ensures that the insert statement is not persisted in the database.
ROLLBACK;

-- Read-only transactions also need to be either committed or rolled back in the
-- Spanner JDBC driver in order to mark the end of the transaction.
-- There is no semantic difference between rolling back or committing a
-- read-only transaction.
BEGIN READ ONLY;
SELECT FirstName, LastName
FROM Singers
ORDER BY LastName;
ROLLBACK;
```

#### SET TRANSACTION

```sql
SET TRANSACTION { READ ONLY | READ WRITE }
```

Sets the transaction mode for the current transaction.

You can run this statement only when `AUTOCOMMIT` is `false` , or if you have started a transaction by running `BEGIN [TRANSACTION | WORK]` and have not yet run any statements in the transaction.

This statement sets the transaction mode for the current transaction only. When the transaction commits or rolls back, the next transaction uses the default mode for the connection. (See [`SET SESSION CHARACTERISTICS`](https://docs.cloud.google.com/spanner/docs/jdbc-session-mgmt-commands-pgcompat#session_characteristics) .)

> **Note:** You can't set the transaction mode to `READ WRITE` if the connection is in `READ ONLY` mode.

##### Example: SET TRANSACTION (Click to expand)

The following example shows how to set transaction characteristics with the Spanner JDBC driver.

```sql
-- Start a transaction and set the transaction mode to read-only.
BEGIN;
SET TRANSACTION READ ONLY;

SELECT FirstName, LastName
FROM Singers
ORDER BY LastName;

-- Commit the read-only transaction to mark the end of the transaction.
COMMIT;

-- Start a transaction and set the transaction mode to read-write.
BEGIN;
SET TRANSACTION READ WRITE;

INSERT INTO T (id, col_a, col_b)
VALUES (1, 100, 1);

COMMIT;
```

#### SET SESSION CHARACTERISTICS

```sql
SET SESSION CHARACTERISTICS AS TRANSACTION { READ ONLY | READ WRITE }
```

Sets the default transaction mode for transactions in the session to `READ ONLY` or `READ WRITE` . This statement is permitted only when there is no active transaction.

The [`SET TRANSACTION`](https://docs.cloud.google.com/spanner/docs/jdbc-session-mgmt-commands-pgcompat#set_transaction_mode) command can override this setting.

## Batch statements

The following statements manage batches of DDL statements and send those batches to Spanner.

#### START BATCH DDL

```sql
START BATCH DDL
```

Starts a batch of DDL statements on the connection. All subsequent statements during the batch must be DDL statements. The DDL statements are buffered locally and sent to Spanner as one batch when you run `RUN BATCH` . Running multiple DDL statements as one batch is typically faster than running the statements separately.

You can run this statement only while there is no active transaction.

##### Example: DDL batch (Click to expand)

The following example shows how to run a DDL batch with the Spanner JDBC driver.

```sql
-- Start a DDL batch. All following statements must be DDL statements.
START BATCH DDL;

-- This statement is buffered locally until RUN BATCH is run.
CREATE TABLE Singers (
  SingerId  BIGINT NOT NULL PRIMARY KEY,
  FirstName VARCHAR,
  LastName  VARCHAR
);

-- This statement is buffered locally until RUN BATCH is run.
CREATE TABLE Albums (
  AlbumId  BIGINT NOT NULL PRIMARY KEY,
  Title    VARCHAR,
  SingerId BIGINT,
  CONSTRAINT fk_albums_singers FOREIGN KEY (SingerId) REFERENCES Singers (SingerId)
);

-- This runs the DDL statements as one batch.
RUN BATCH;
```

#### RUN BATCH

```sql
RUN BATCH
```

Sends all buffered DDL statements in the current DDL batch to the database, waits for Spanner to run these statements, and ends the current DDL batch.

If Spanner cannot run at least one DDL statement, `RUN BATCH` returns an error for the first DDL statement that Spanner cannot run. Otherwise, `RUN BATCH` returns successfully.

> **Note:** If a DDL statement in the batch returns an error, Spanner might still have applied the preceding DDL statements in the same batch to the database.

#### ABORT BATCH

```sql
ABORT BATCH
```

Clears all buffered DDL statements in the current DDL batch and ends the batch.

You can run this statement only when a DDL batch is active. You can use `ABORT BATCH` regardless of whether or not the batch has buffered DDL statements. This statement discards all buffered DDL statements in the batch.

##### Example: Abort DDL batch (Click to expand)

The following example shows how to abort a DDL batch with the Spanner JDBC driver.

```sql
-- Start a DDL batch. All following statements must be DDL statements.
START BATCH DDL;

-- The following statements are buffered locally.
CREATE TABLE Singers (
  SingerId  BIGINT NOT NULL PRIMARY KEY,
  FirstName VARCHAR,
  LastName  VARCHAR
);

-- This statement is buffered locally until RUN BATCH is run.
CREATE TABLE Albums (
  AlbumId  BIGINT NOT NULL PRIMARY KEY,
  Title    VARCHAR,
  SingerId BIGINT,
  CONSTRAINT fk_albums_singers FOREIGN KEY (SingerId) REFERENCES Singers (SingerId)
);

-- This aborts the DDL batch and removes the DDL statements from the buffer.
ABORT BATCH;
```

#### START BATCH DML and RUN BATCH

The following statements batch the two DML statements together and send these statements in one call to the server. A DML batch can be run as part of a transaction or in autocommit mode.

```sql
START BATCH DML;
INSERT INTO MYTABLE (ID, NAME) VALUES (1, 'ONE');
INSERT INTO MYTABLE (ID, NAME) VALUES (2, 'TWO');
RUN BATCH;
```

##### Example: DML batch (Click to expand)

The following example shows how to run a DML batch with the Spanner JDBC driver.

```sql
-- Start a DML batch. All following statements must be a DML statement.
START BATCH DML;

-- The following statements are buffered locally.
INSERT INTO MYTABLE (ID, NAME) VALUES (1, 'ONE');
INSERT INTO MYTABLE (ID, NAME) VALUES (2, 'TWO');

-- This sends the statements to Spanner.
RUN BATCH;

-- DML batches can also be part of a read/write transaction.
BEGIN;
-- Insert a row using a single statement.
INSERT INTO MYTABLE (ID, NAME) VALUES (3, 'THREE');

-- Insert two rows using a batch.
START BATCH DML;
INSERT INTO MYTABLE (ID, NAME) VALUES (4, 'FOUR');
INSERT INTO MYTABLE (ID, NAME) VALUES (5, 'FIVE');
RUN BATCH;

-- Rollback the current transaction. This rolls back both the single DML
-- statement and the DML batch.
ROLLBACK;
```

## Data Boost and partitioned query statements

The [`partitionQuery`](https://docs.cloud.google.com/spanner/docs/reference/rest/v1/projects.instances.databases.sessions/partitionQuery) API divides a query into smaller pieces, or partitions, and uses multiple machines to fetch the partitions in parallel. Each partition is identified by a partition token. The `partitionQuery` API has higher latency than the standard query API because the `partitionQuery` API is intended only for bulk operations such as exporting or scanning the whole database.

[Data Boost for Spanner](https://docs.cloud.google.com/spanner/docs/databoost/databoost-overview) lets you run analytics queries and data exports with near-zero impact to existing workloads on the provisioned Spanner instance. Data Boost only supports [partitioned queries](https://docs.cloud.google.com/spanner/docs/reads#read_data_in_parallel) .

You can enable Data Boost on the current connection with the `SET SPANNER.DATA_BOOST_ENABLED` statement.

The JDBC driver supports three alternatives for running partitioned queries:

- `SET SPANNER.AUTO_PARTITION_MODE = true`
- `RUN PARTITIONED QUERY sql`
- `PARTITION sql` followed by multiple `RUN PARTITION 'partition-token'`

The following sections describe each of these methods.

#### SPANNER.DATA_BOOST_ENABLED

A property of type `BOOL` indicating whether this connection should use [Data Boost](https://docs.cloud.google.com/spanner/docs/databoost/databoost-overview) for partitioned queries. The default is `false` .

```sql
SHOW [VARIABLE] SPANNER.DATA_BOOST_ENABLED
SET SPANNER.DATA_BOOST_ENABLED {TO|=} { true | false }
```

Sets whether this connection should use [Data Boost](https://docs.cloud.google.com/spanner/docs/databoost/databoost-overview) for partitioned queries.

The default is `false` .

##### Example: Run a query using Data Boost (Click to expand)

The following example shows how to run a query by using Data Boost with the Spanner JDBC driver.

```sql
-- Enable Data Boost on this connection.
SET SPANNER.DATA_BOOST_ENABLED = true;

-- Run a partitioned query. Data Boost is only used for partitioned queries.
RUN PARTITIONED QUERY SELECT FirstName, LastName FROM Singers;
```

For a full example, see [PostgreSQL DataBoostExample.](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/-/spanner/jdbc/src/main/java/com/example/spanner/jdbc/PgDataBoostExample.java)

#### SPANNER.AUTO_PARTITION_MODE

A property of type `BOOL` indicating whether the connection automatically uses partitioned queries for all queries that are run.

```sql
SHOW [VARIABLE] SPANNER.AUTO_PARTITION_MODE
SET SPANNER.AUTO_PARTITION_MODE {TO|=} { true | false}
```

- Set this variable to `true` if you want the connection to use partitioned query for all queries that are run.
- Also set `SPANNER.DATA_BOOST_ENABLED` to `true` if you want the connection to use [Data Boost](https://docs.cloud.google.com/spanner/docs/databoost/databoost-overview) for all queries.

The default is `false` .

##### Example: Run (Click to expand)

The following example runs two queries with the Spanner JDBC driver by using \[Data Boost\](/spanner/docs/databoost/databoost-overview).

```sql
SET SPANNER.AUTO_PARTITION_MODE = true
SET SPANNER.DATA_BOOST_ENABLED = true
SELECT FirstName, LastName FROM Singers
SELECT SingerId, Title FROM Albums
```

For a full example, see [PostgreSQL AutoPartitionModeExample.](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/-/spanner/jdbc/src/main/java/com/example/spanner/jdbc/PgAutoPartitionModeExample.java)

#### RUN PARTITIONED QUERY

```sql
RUN PARTITIONED QUERY <sql>
```

Runs a query as a partitioned query on Spanner. Ensure that `SPANNER.DATA_BOOST_ENABLED` is set to `true` to run the query with [Data Boost](https://docs.cloud.google.com/spanner/docs/databoost/databoost-overview) :

```sql
SET SPANNER.DATA_BOOST_ENABLED = true
RUN PARTITIONED QUERY SELECT FirstName, LastName FROM Singers
```

The JDBC driver internally partitions the query and runs partitions in parallel. The driver merges the results into one result set and returns the result set to the application. To set the number of worker threads that run partitions, set the `SPANNER.MAX_PARTITIONED_PARALLELISM` variable.

For a full example, see [PostgreSQL RunPartitionedQueryExample.](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/-/spanner/jdbc/src/main/java/com/example/spanner/jdbc/PgRunPartitionedQueryExample.java)

#### PARTITION \<SQL\>

```sql
PARTITION <sql>
```

Creates a list of partitions to run a query against Spanner and returns a list of partition tokens. You can run each partition on a separate JDBC connection on the same or another host by using the `RUN PARTITION 'partition-token'` command.

##### Example: Partition query (Click to expand)

The following example shows how to partition a query and then run each partition separately by using the Spanner JDBC driver.

```sql
-- Partition a query. This returns a list of partition tokens that can be
-- run either on this connection or on any other connection to the same
-- database.
PARTITION SELECT FirstName, LastName FROM Singers;

-- Run the partitions that were returned from the previous statement.
RUN PARTITION 'partition-token-1';
RUN PARTITION 'partition-token-2';
```

For a full example, see [PostgreSQL PartitionQueryExample.](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/-/spanner/jdbc/src/main/java/com/example/spanner/jdbc/PgPartitionQueryExample.java)

#### RUN PARTITION 'partition-token'

```sql
RUN PARTITION 'partition-token'
```

Runs a query partition that the `PARTITION` command previously returned. You can run this command on any JDBC connection that is connected to the same database as the database that created the partition tokens.

For a full example, see [PostgreSQL PartitionQueryExample.](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/-/spanner/jdbc/src/main/java/com/example/spanner/jdbc/PgPartitionQueryExample.java)

#### SPANNER.MAX_PARTITIONED_PARALLELISM

A property of type `int8` indicating the number of worker threads the Spanner JDBC driver uses to run partitions. The driver uses this value for:

- `SPANNER.AUTO_PARTITION_MODE = true`
- `RUN PARTITIONED QUERY sql`

```sql
SHOW [VARIABLE] SPANNER.MAX_PARTITIONED_PARALLELISM
SET SPANNER.MAX_PARTITIONED_PARALLELISM = <int8>
```

Sets the maximum number of worker threads that the Spanner JDBC driver can use to run partitions. Setting this value to `0` instructs the Spanner JDBC driver to use the number of CPU cores on the client machine as the maximum.

The default is `0` .

## Savepoint commands

The following statements enable and disable emulated [savepoints](https://docs.oracle.com/javase/8/docs/api/java/sql/Savepoint.html) in transactions. You can create a savepoint by calling the [`java.sql.Connection#setSavepoint()`](https://docs.oracle.com/javase/8/docs/api/java/sql/Connection.html#setSavepoint--) method.

The Spanner JDBC driver emulates savepoints to support frameworks that rely on savepoints for nested transactions. The driver emulates savepoints by keeping track of a running checksum for the results that have been returned by statements in the transaction. When rolling back to a savepoint, the Spanner JDBC driver rolls back the transaction, and then retries the transaction up to the point where the savepoint was set. The driver compares the checksum of the retry to the checksum of the initial transaction to verify that the retry returned the same results.

#### SPANNER.SAVEPOINT_SUPPORT

```sql
SHOW [VARIABLE] SPANNER.SAVEPOINT_SUPPORT
SET SPANNER.SAVEPOINT_SUPPORT {TO|=} { 'DISABLED' | 'FAIL_AFTER_ROLLBACK' | 'ENABLED' }
```

A property of type `STRING` indicating the current `SAVEPOINT_SUPPORT` configuration. Possible values are:

- `DISABLED` : All savepoint commands are disabled and fail.
- `FAIL_AFTER_ROLLBACK` : Savepoint commands are enabled. Rolling back to a savepoint rolls back the entire transaction. The transaction fails if you try to use the transaction after rolling back to a savepoint.
- `ENABLED` : All savepoint commands are enabled. Rolling back to a savepoint rolls back the transaction and retries the transaction up to the savepoint. This operation fails with an `AbortedDueToConcurrentModificationException` error if the underlying data that has been used by the transaction up to the savepoint has changed.

The default value is `FAIL_AFTER_ROLLBACK` .

You can change the value of this variable only while there is no active transaction.

##### Example: Savepoint support (Click to expand)

The following example shows how to enable and disable savepoints support in the Spanner JDBC driver.

```java
try (Connection connection =
    DriverManager.getConnection(
        String.format(
            "jdbc:cloudspanner:/projects/%s/instances/%s/databases/%s",
            "my-project", "my-instance", "my-database"))) {
  // Savepoints can only be used when AutoCommit=false.
  connection.setAutoCommit(false);

  // Disables setting a savepoint.
  connection.createStatement().execute("SET SPANNER.SAVEPOINT_SUPPORT='DISABLED'");
  // The following statement fails because savepoints have been disabled.
  connection.setSavepoint("my_savepoint1");

  // Enables setting a savepoint and releasing a savepoint.
  // Rolling back to a savepoint is disabled.
  connection.createStatement().execute("SET SPANNER.SAVEPOINT_SUPPORT='FAIL_AFTER_ROLLBACK'");
  Savepoint mySavepoint2 = connection.setSavepoint("my_savepoint2");
  connection.createStatement().execute("insert into my_table (id, value) values (1, 'One')");
  connection.releaseSavepoint(mySavepoint2);
  connection.commit();

  // Enables setting, releasing and rolling back to a savepoint.
  connection.createStatement().execute("SET SPANNER.SAVEPOINT_SUPPORT='ENABLED'");
  Savepoint mySavepoint3 = connection.setSavepoint("my_savepoint3");
  connection.createStatement().execute("insert into my_table (id, value) values (2, 'Two')");
  connection.rollback(mySavepoint3);
}
```

## What's next

Learn how to [connect JDBC to a PostgreSQL-dialect database](https://docs.cloud.google.com/spanner/docs/pg-jdbc-connect#spanner-jdbc-driver) .
