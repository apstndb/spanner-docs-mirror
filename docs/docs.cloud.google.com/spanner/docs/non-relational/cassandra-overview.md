---
name: documents/docs.cloud.google.com/spanner/docs/non-relational/cassandra-overview
uri: https://docs.cloud.google.com/spanner/docs/non-relational/cassandra-overview
title: Cassandra interface
description: Overview of using the Spanner Cassandra Adapter to interact with Spanner using Cassandra APIs and data models.
data_source: docs.cloud.google.com
---

This page compares [Apache Cassandra](https://cassandra.apache.org/) and Spanner architecture as well as helps you understand the capabilities and limitations of the Spanner Cassandra interface. It assumes you're familiar with Cassandra and want to migrate existing applications or design new applications while using Spanner as your database.

Cassandra and Spanner are both large-scale distributed databases built for applications requiring high scalability and low latency. While both databases can support demanding NoSQL workloads, Spanner provides advanced features for data modeling, querying, and transactional operations. For more information about how Spanner meets NoSQL database criteria, see [Spanner for non-relational workloads](https://docs.cloud.google.com/spanner/docs/non-relational/overview) .

## Core concepts

This section compares key Cassandra and Spanner concepts.

### Terminology

| **Cassandra** | **Spanner**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|---------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Cluster**   | **Instance** A Cassandra cluster is equivalent to a Spanner [instance](https://docs.cloud.google.com/spanner/docs/instances) - a collection of servers and storage resources. Because Spanner is a managed service, you don't have to configure the underlying hardware or software. You only need to specify the amount of nodes you want to reserve for your instance or use [autoscaling](https://docs.cloud.google.com/spanner/docs/autoscaling-overview) to automatically scale the instance. An instance acts like a container for your databases. You also choose the data replication topology ( [regional, dual-region, or multi-region](https://docs.cloud.google.com/spanner/docs/instance-configurations) ) at the instance level. |
| **Keyspace**  | **Database** A Cassandra keyspace is equivalent to a Spanner [database](https://docs.cloud.google.com/spanner/docs/databases) , which is a collection of tables and other schema elements (for example, indexes and roles). Unlike a keyspace, you don't need to configure the replication location. Spanner replicates your data to the regions in your instance configuration. If your database contains [named schemas](https://docs.cloud.google.com/spanner/docs/named-schemas) , each named schema is also available as a keyspace. To refer to a table in a named schema, use `SCHEMA_NAME `` . `` TABLE_NAME` in your CQL statements.                                                                                                  |
| **Table**     | **Table** In both Cassandra and Spanner, tables are a collection of rows identified by a primary key specified in the table schema.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Partition** | **Split** Both Cassandra and Spanner scale by sharding data. In Cassandra, each shard is called a partition, while in Spanner, each shard is called a split. Cassandra uses hash-partitioning, which means that each row is independently assigned to a storage node based on a hash of the primary key. Spanner is range-sharded, which means that rows that are contiguous in the primary key keyspace are contiguous in storage as well (except at split boundaries). Spanner takes care of splitting and merging based on load and storage, and this is transparent to the application. The key implication is that unlike Cassandra, range scans over a prefix of the primary key is an efficient operation in Spanner.                   |
| **Row**       | **Row** In both Cassandra and Spanner, a row is a collection of columns identified uniquely by a primary key. Like Cassandra, Spanner supports composite primary keys. Unlike Cassandra, Spanner doesn't make a distinction between the partition key and clustering columns, because data is range-sharded. You can think of Spanner as only having clustering columns, with partitioning managed behind the scenes.                                                                                                                                                                                                                                                                                                                          |
| **Column**    | **Column** In both Cassandra and Spanner, a column is a set of data values that have the same type. There is one value for each row of a table. For more information about comparing Cassandra column types to Spanner, see [Data types](https://docs.cloud.google.com/spanner/docs/non-relational/cassandra-overview#data-types) .                                                                                                                                                                                                                                                                                                                                                                                                            |

## Architecture

A Cassandra cluster consists of a set of servers and storage colocated with those servers. A hash function maps rows from a partition keyspace to a virtual node (vnode). A set of vnodes is then randomly assigned to each server to serve a portion of the cluster keyspace. Storage for the vnodes is locally attached to the serving node. Client drivers connect directly to the serving nodes and handle load balancing and query routing.

A Spanner instance consists of a set of servers in a [replication topology](https://docs.cloud.google.com/spanner/docs/instance-configurations) . Spanner dynamically shards each table into row ranges based on CPU and disk usage. Shards are assigned to compute nodes for serving. Data is physically stored on Colossus, Google's distributed file system, separate from the compute nodes. Client drivers connect to Spanner's frontend servers which perform request routing and load balancing. To learn more, see the [Life of Spanner reads and writes](https://docs.cloud.google.com/spanner/docs/whitepapers/life-of-reads-and-writes) whitepaper.

At a high level, both architectures scale as resources are added to the underlying cluster. Spanner's compute and storage separation lets the load between compute nodes rebalance faster in response to workload changes. Unlike Cassandra, shard moves don't involve data moves as the data stays on Colossus. Moreover, Spanner's range-based partitioning might be more natural for applications that expect data to be sorted by partition key. The flip-side of range-based partitioning is that workloads that write to one end of the keyspace (for example, tables keyed by the current timestamp) might have hotspots if additional schema designs aren't considered. For more information about techniques for overcoming hotspots, see [Schema design best practices](https://docs.cloud.google.com/spanner/docs/schema-design) .

### Consistency

With Cassandra, you must specify a consistency level for each operation. If you use the quorum consistency level, a replica node majority must respond to the coordinator node for the operation to be considered successful. If you use a consistency level of one, Cassandra needs a [single replica node](https://cassandra.apache.org/doc/4.1/cassandra/architecture/dynamo.html#tunable-consistency) to respond for the operation to be considered successful.

Spanner provides strong consistency. The [Spanner API](https://docs.cloud.google.com/spanner/docs/reference/rest) doesn't expose replicas to the client. Spanner clients interact with Spanner as if it were a single machine database. A write is always written to a majority of replicas before Spanner reports its success to the user. Any subsequent reads reflect the newly written data. Applications can choose to read a snapshot of the database at a time in the past, which might have performance benefits over strong reads. For more information about the consistency properties of Spanner, see the [Transactions overview](https://docs.cloud.google.com/spanner/docs/transactions) .

Spanner was built to support the consistency and availability needed in large scale applications. Spanner provides strong consistency at scale and with high performance. For use cases that require it, Spanner supports [snapshot (stale) reads](https://docs.cloud.google.com/spanner/docs/reads#read_types) that relax freshness requirements.

When you use the Cassandra interface, Spanner ignores the consistency level that your Cassandra driver sends with each request. All reads and writes through the Cassandra interface are strongly consistent. Stale reads aren't available through the Cassandra interface.

## Cassandra interface

The Cassandra interface lets you take advantage of Spanner's fully managed, scalable, and highly available infrastructure using familiar Cassandra tools and syntax. This page helps you understand the capabilities and limitations of the Cassandra interface.

### Benefits of the Cassandra interface

- **Portability** : the Cassandra interface provides access to the breadth of Spanner features, using schemas, queries, and clients that are compatible with Cassandra. This simplifies moving an application built on Spanner to another Cassandra environment or vice-versa. This portability provides deployment flexibility and supports disaster recovery scenarios, such as a stressed exit.
- **Familiarity** : if you already use Cassandra, you can quickly get started with Spanner using many of the same CQL statements and types.
- **Uncompromisingly Spanner** : because it's built on Spanner's existing foundation, the Cassandra interface provides all of Spanner's existing availability, consistency, and price-performance benefits without having to compromise on any of the capabilities available in the complementary GoogleSQL ecosystem.

### CQL compatibility

- **CQL dialect support** : Spanner provides a subset of the CQL dialect, including Data Query Language (DQL), Data Manipulation Language (DML), lightweight transactions (LWT), aggregate and datetime functions.

- **Supported Cassandra functionality** : the Cassandra interface supports many of the most commonly used features of Cassandra. This includes core parts of the schema and type system, many common query shapes, a variety of functions and operators, and the key aspects of Cassandra's system catalog. Applications can use many Cassandra clients or drivers by connecting over Spanner's implementation of the Cassandra wire protocol.

- **Client and wire protocol support** : Spanner supports the core query capabilities of the [Cassandra wire protocol v4](https://github.com/apache/cassandra/blob/trunk/doc/native_protocol_v4.spec) using Cassandra Adapter, a lightweight client that runs alongside your application. This lets many Cassandra clients work as-is with a Spanner Cassandra interface database, while using Spanner's global endpoint and connection management and Identity and Access Management (IAM) authentication.

### Supported Cassandra data types

The following table shows supported Cassandra data types and maps each data type to the equivalent Spanner GoogleSQL data type.

|                                           | **Supported Cassandra data types**                                                                                                                                                                      | **Spanner GoogleSQL data type**                                                                                                                                                                                  |
|-------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Numeric types**                         | `tinyint` (8-bit signed integer)                                                                                                                                                                        | `INT64` (64-bit signed integer) Spanner supports a single 64-bit wide data type for signed integers.                                                                                                             |
| `smallint` (16-bit signed integer)        |                                                                                                                                                                                                         |                                                                                                                                                                                                                  |
| `int` (32-bit signed integer)             |                                                                                                                                                                                                         |                                                                                                                                                                                                                  |
| `bigint` (64-bit signed integer)          |                                                                                                                                                                                                         |                                                                                                                                                                                                                  |
| `float` (32-bit IEEE-754 floating point)  | `FLOAT32` (32-bit IEEE-754 floating point) or `FLOAT64` (64-bit IEEE-754 floating point) Spanner doesn't support `FLOAT32` key columns. To use a `float` column in a primary key, map it to `FLOAT64` . |                                                                                                                                                                                                                  |
| `double` (64-bit IEEE-754 floating point) | `FLOAT64` (64-bit IEEE-754 floating point)                                                                                                                                                              |                                                                                                                                                                                                                  |
| `decimal`                                 | For fixed precision decimal numbers, use the `NUMERIC` data type (precision 38 scale 9).                                                                                                                |                                                                                                                                                                                                                  |
| `varint` (variable precision integer)     | `NUMERIC` or `INT64` A `varint` column that maps to `NUMERIC` supports values with up to 29 integer digits. A `varint` column that maps to `INT64` supports 64-bit signed integer values.               |                                                                                                                                                                                                                  |
| **String types**                          | `text`                                                                                                                                                                                                  | `STRING(MAX)` Both `text` and `varchar` store and validate for UTF-8 strings. In Spanner, `STRING` columns need to specify their maximum length. There is no impact on storage; this is for validation purposes. |
| `varchar`                                 |                                                                                                                                                                                                         |                                                                                                                                                                                                                  |
| `ascii`                                   | `STRING(MAX)`                                                                                                                                                                                           |                                                                                                                                                                                                                  |
| `uuid`                                    | `STRING(MAX)`                                                                                                                                                                                           |                                                                                                                                                                                                                  |
| `timeuuid`                                | `STRING(MAX)`                                                                                                                                                                                           |                                                                                                                                                                                                                  |
| `inet`                                    | `STRING(MAX)`                                                                                                                                                                                           |                                                                                                                                                                                                                  |
| `blob`                                    | `BYTES(MAX)` To store binary data, use the `BYTES` data type.                                                                                                                                           |                                                                                                                                                                                                                  |
| **Date and time types**                   | `date`                                                                                                                                                                                                  | `DATE`                                                                                                                                                                                                           |
| `time`                                    | `INT64` Spanner doesn't support a dedicated time data type. Use `INT64` to store nanosecond duration.                                                                                                   |                                                                                                                                                                                                                  |
| `timestamp`                               | `TIMESTAMP`                                                                                                                                                                                             |                                                                                                                                                                                                                  |
| `duration`                                | `STRING(MAX)` Spanner doesn't support a stored duration type. Use `STRING` to store duration.                                                                                                           |                                                                                                                                                                                                                  |
| **Container types**                       | `set`                                                                                                                                                                                                   | `ARRAY` Spanner doesn't support a dedicated `set` data type. Use `ARRAY` columns to represent a `set` .                                                                                                          |
| `list`                                    | `ARRAY` Use `ARRAY` to store a list of typed objects.                                                                                                                                                   |                                                                                                                                                                                                                  |
| `map`                                     | `JSON` Spanner doesn't support a dedicated map type. Use `JSON` columns to represent maps.                                                                                                              |                                                                                                                                                                                                                  |
| **Other types**                           | `boolean`                                                                                                                                                                                               | `BOOL`                                                                                                                                                                                                           |
| `counter`                                 | `INT64`                                                                                                                                                                                                 |                                                                                                                                                                                                                  |

#### Data type annotations

The `cassandra_type` column option lets you define mappings between the Cassandra and Spanner data types. When you create a table in Spanner that you intend to interact with it using Cassandra-compatible queries, you can use the `cassandra_type` option to specify the corresponding Cassandra data type for each column. This mapping is then used by Spanner to correctly interpret and convert data when transferring it between the two database systems.

For example, if there's a table in Cassandra with the following schema:

```sql
CREATE TABLE Albums (
  albumId uuid,
  title varchar,
  artists set<varchar>,
  tags  map<varchar, varchar>,
  numberOfSongs tinyint,
  releaseDate date,
  copiesSold bigint,
  score frozen<set<int>>,
  -- Other columns
  PRIMARY KEY(albumId)
)
```

In Spanner, you use type annotations to map to the Cassandra data types, as shown in the following:

```sql
CREATE TABLE Albums (
  albumId       STRING(MAX) OPTIONS (cassandra_type = 'uuid'),
  title         STRING(MAX) OPTIONS (cassandra_type = 'varchar'),
  artists       ARRAY<STRING(MAX)> OPTIONS (cassandra_type = 'set<varchar>'),
  tags          JSON OPTIONS (cassandra_type = 'map<varchar, varchar>'),
  numberOfSongs INT64 OPTIONS (cassandra_type = 'tinyint'),
  releaseDate   DATE OPTIONS (cassandra_type = 'date'),
  copiesSold    INT64 OPTIONS (cassandra_type = 'bigint'),
  score         ARRAY<INT64> OPTIONS (cassandra_type = 'frozen<set<int>>'),
  -- Other columns
) PRIMARY KEY (albumId);
```

In the previous example, the `OPTIONS` clause maps the column's Spanner data type to its corresponding Cassandra data type.

- `albumId` (Spanner `STRING(MAX)` ) is mapped to `uuid` in Cassandra.
- `title` (Spanner `STRING(MAX)` ) is mapped to `varchar` in Cassandra.
- `artists` (Spanner `ARRAY<STRING(MAX)>` ) is mapped to `set<varchar>` in Cassandra.
- `tags` (Spanner `JSON` ) is mapped to `map<varchar,varchar>` in Cassandra.
- `numberOfSongs` (Spanner `INT64` ) is mapped to `tinyint` in Cassandra.
- `releaseDate` (Spanner `DATE` ) is mapped to `date` in Cassandra.
- `copiesSold` (Spanner `INT64` ) is mapped to `bigint` in Cassandra.
- `score` (Spanner `ARRAY<INT64>` ) is mapped to `frozen<set<int>>` in Cassandra.

##### Modify the `cassandra_type` option

You can use the `ALTER TABLE` statement to add, modify, or remove the `cassandra_type` option on existing columns.

To add a `cassandra_type` option to a column that doesn't have it yet, use the `ALTER TABLE` statement. For example, if the `albumId` column in the `Albums` table was created without a `cassandra_type` option, the following statement sets the option to `uuid` :

```sql
ALTER TABLE Albums ALTER COLUMN albumId SET OPTIONS (cassandra_type='uuid');
```

To modify an existing `cassandra_type` option, use the `ALTER TABLE` statement with the new `cassandra_type` value. For example, to change the `cassandra_type` of the `numberOfSongs` column in the Albums table from `tinyint` to `bigint` , use the following statement:

```sql
ALTER TABLE Albums ALTER COLUMN numberOfSongs SET OPTIONS (cassandra_type='bigint');
```

You can only make the following changes to an existing `cassandra_type` option:

| From     | To                                                                                                                                                         |
|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| tinyint  | smallint, int, bigint                                                                                                                                      |
| smallint | int, bigint                                                                                                                                                |
| int      | bigint                                                                                                                                                     |
| float    | double You can change `float` to `double` only if the column's Spanner data type is `FLOAT64` . The `double` type isn't compatible with `FLOAT32` columns. |
| text     | varchar                                                                                                                                                    |
| varchar  | text                                                                                                                                                       |
| ascii    | varchar, text                                                                                                                                              |

To remove the `cassandra_type` option from a column, set the option to `NULL` :

```sql
ALTER TABLE Albums ALTER COLUMN numberOfSongs SET OPTIONS (cassandra_type=NULL);
```

##### Direct and nuanced mappings

In many cases, the mapping between Spanner and Cassandra data types is straightforward. For example, a Spanner `STRING(MAX)` maps to a Cassandra `varchar` , and a Spanner `INT64` maps to a Cassandra `bigint` .

However, there are situations where the mapping requires more consideration and adjustment. For example, you might need to map a Cassandra `smallint` to a Spanner `INT64` .

### Supported Cassandra functions

The Cassandra interface supports the following CQL functions:

- **[Aggregate functions](https://cassandra.apache.org/doc/4.1/cassandra/cql/functions.html#aggregate-functions)** : `count` , `min` , `max` , `sum` , and `avg` . The `min` , `max` , and `count(column)` functions don't support `duration` or collection columns.
- **[Datetime functions](https://cassandra.apache.org/doc/4.1/cassandra/cql/functions.html#datetime-functions)** : `currentDate` , `currentTime` , and `currentTimestamp` . The `current_date` , `current_time` , and `current_timestamp` spellings are also supported.
- **[`CAST`](https://cassandra.apache.org/doc/4.1/cassandra/cql/functions.html#cast)** : converts a value to another data type, with the following exceptions:
  - You can cast `time` , `timeuuid` , and `counter` columns only to their own data type.
  - The argument to `CAST` must be a column or a function call. You can't cast a constant, such as `CAST(123.4 AS int)` .
- **`uuid()`** : generates a random UUID.
- **`TTL()`** : returns the number of seconds until a row expires. Because TTL applies at the row level, `TTL()` returns the same value for every column in a row. For more information, see [Time to live (TTL)](https://docs.cloud.google.com/spanner/docs/non-relational/cassandra-overview#time-to-live) .

The Cassandra interface doesn't support the following CQL functions:

- `currentTimeUUID` , `now` , `minTimeuuid` , and `maxTimeuuid`
- Time conversion functions, such as `toDate` , `toTimestamp` , and `toUnixTimestamp`
- Blob conversion functions, such as `bigintAsBlob` and `blobAsBigint`

For other unsupported language features, see [Unsupported Cassandra features on Spanner](https://docs.cloud.google.com/spanner/docs/non-relational/cassandra-overview#unsupported-cassandra-features) .

### Lightweight transactions

The Cassandra interface supports lightweight transactions (LWTs), which are `INSERT` , `UPDATE` , and `DELETE` statements that include an `IF NOT EXISTS` , `IF EXISTS` , or `IF `` CONDITION` clause. LWTs have the following limitations:

- You can't use LWTs in `BATCH` statements.
- `IF` conditions can't compare a column to `NULL` .
- `IF` conditions don't support the `IN` operator.
- `IF` conditions on collection columns support only the `=` and `!=` operators.

### Time to live (TTL)

The Cassandra interface supports the `USING TTL` option in `INSERT` and `UPDATE` statements and the `TTL()` function. TTL in Spanner operates at the *row level* , in contrast to Cassandra, where TTL logic can be applied at the *cell level* .

To use CQL TTL on a table, configure the table as follows:

- Add a nullable `TIMESTAMP` column to store the expiration timestamp of each row.
- Add a row deletion policy that uses the timestamp column with an interval of zero days, such as `ROW DELETION POLICY (OLDER_THAN(ExpiredAt, INTERVAL 0 DAY))` . When a statement includes `USING TTL` , the Cassandra interface stores the row's expiration time in the timestamp column, so a zero-day interval makes the row eligible for deletion as soon as it expires.
- Set the `cassandra_ttl_mode` table option to `row` .
- Optional: Set the `cassandra_default_ttl` table option to a default TTL, in seconds.

If the `cassandra_ttl_mode` option isn't set to `row` , statements that use `USING TTL` fail.

The Cassandra interface manages the timestamp column. The column isn't returned by `SELECT *` queries, and you can't read or write the column directly in CQL statements.

[Spanner TTL](https://docs.cloud.google.com/spanner/docs/ttl) deletion isn't instantaneous. An asynchronous background process deletes expired rows, and deletions can take up to 72 hours.

For more information, see [Enable TTL on Cassandra data](https://docs.cloud.google.com/spanner/docs/non-relational/migrate-from-cassandra-to-spanner#enable-ttl-on-cassandra) .

### Unsupported Cassandra features on Spanner

It's important to understand that the Cassandra interface provides the capabilities of Spanner through schemas, types, queries, and clients that are compatible with Cassandra. It doesn't support all of the features of Cassandra. Migrating an existing Cassandra application to Spanner, even using the Cassandra interface, likely requires some rework to accommodate unsupported Cassandra capabilities or differences in behavior, like query optimization or primary key design. However, once it's migrated, your workloads can take advantage of Spanner's reliability and unique multi-model capabilities.

The following list provides more information on unsupported Cassandra features:

- **Some CQL language features aren't supported** : user-defined types, user-defined functions, user-defined aggregates, the `tuple` data type, and the `token` function.
- **Spanner and Google Cloud control plane** : databases with Cassandra interfaces use Spanner and Google Cloud tools to provision, secure, monitor, and optimize instances. Spanner doesn't support tools, such as `nodetool` for administrative activities.

### DDL support

CQL DDL statements are not directly supported using Cassandra interface. For DDL changes, you must use the Google Cloud console, the Google Cloud CLI, or client libraries.

### Connectivity

- <div id="connect-cassandra">

  **Cassandra client support**

  Spanner lets you connect to databases from a variety of clients:

  - For Java and Go applications, you can run the Cassandra Adapter in-process with your application. You can also run the Cassandra Adapter as a sidecar proxy, either as a standalone process or in a Docker container. For more information, see [Connect to Spanner using the Cassandra Adapter](https://docs.cloud.google.com/spanner/docs/non-relational/connect-cassandra-adapter) .
  - When you run the Cassandra Adapter as a standalone process or in a Docker container, you can connect to it using `cqlsh` or another Cassandra client. By default, the Cassandra Adapter listens on `localhost:9042` . For more information, see [Connect the Cassandra Adapter to your application](https://docs.cloud.google.com/spanner/docs/non-relational/connect-cassandra-adapter#connect-adapter-to-application) .

  </div>

### Access control with IAM

To use the Cassandra interface, you need the following IAM permissions on the database:

- `spanner.sessions.create` and `spanner.databases.adapt` to connect to the database through the Cassandra Adapter.
- `spanner.databases.select` to run `SELECT` statements.
- `spanner.databases.write` to run `INSERT` , `UPDATE` , `DELETE` , and `BATCH` statements.

The `roles/spanner.databaseUser` role includes all of these permissions. For more information, see the [IAM overview](https://docs.cloud.google.com/spanner/docs/iam) .

For more information about how to grant Spanner IAM permissions, see [Apply IAM roles](https://docs.cloud.google.com/spanner/docs/grant-permissions) .

### Monitoring

Spanner provides the following metrics to help you monitor the Cassandra Adapter:

- `spanner.googleapis.com/api/adapter_request_count` : the number of adapter requests, sampled every 60 seconds. To count only failed requests, filter on the `status` or `adapter_status` label. To view the count as a rate per second, use the `ALIGN_RATE` aligner.
- `spanner.googleapis.com/api/adapter_request_latencies` : the distribution of server-side latencies, in seconds, for adapter requests. This metric doesn't include network latency between the client and Spanner.

Both metrics include a `database` label that you can use to filter metrics for a specific database.

You can create a custom Cloud Monitoring dashboard to display and monitor metrics for Cassandra Adapter. The custom dashboard contains the following charts, which aggregate metrics across all databases in the selected projects and instances:

- **P99 Request Latencies** : The 99th percentile distribution of server request latencies per `message_type` .

- **P50 Request Latencies** : The 50th percentile distribution of server request latencies per `message_type` .

- **API Requests Count by Message Type** : The API request rate per `message_type` .

- **API Requests Count by Op Type** : The API request rate per `op_type` .

- **Error rates** : The rate of API requests that return an `adapter_status` other than `OK` .

### Google Cloud console

1.  Download the [`cassandra-adapter-dashboard.json`](https://docs.cloud.google.com/static/spanner/docs/non-relational/cassandra-adapter-dashboard.json) file. This file has the information needed to populate a custom dashboard in Monitoring.

2.  In the Google Cloud console, go to the **Dashboards** page:

    If you use the search bar to find this page, then select the result whose subheading is **Monitoring** .

3.  In the **Dashboards Overview** page, click **Create Custom Dashboard** .

4.  In the dashboard toolbar, click the **Dashboard settings** icon. Then select **JSON** , followed by **JSON Editor** .

5.  In the **JSON Editor** pane, copy the contents of the `cassandra-adapter-dashboard.json` file you downloaded and paste it in the editor.

6.  To apply your changes to the dashboard, click **Apply changes** . If you don't want to use this dashboard, navigate back to the Dashboards Overview page.

7.  After the dashboard is created, click **Add Filter** . Then select either `project_id` or `instance_id` to monitor the Cassandra Adapter. To monitor a single database, add a filter on the `database` label.

### gcloud CLI

1.  Download the [`cassandra-adapter-dashboard.json`](https://docs.cloud.google.com/static/spanner/docs/non-relational/cassandra-adapter-dashboard.json) file. This file has the information needed to populate a custom dashboard in Monitoring.

2.  To create a dashboard in a project, use the `gcloud monitoring dashboards create` command:

    ```
    gcloud monitoring dashboards create --config-from-file=cassandra-adapter-dashboard.json
    ```

    For more information, see the [`gcloud monitoring dashboards create`](https://docs.cloud.google.com/sdk/gcloud/reference/monitoring/dashboards/create) reference.

Additionally, the following Spanner metrics are helpful for monitoring the Cassandra Adapter:

- [CPU utilization metrics](https://docs.cloud.google.com/spanner/docs/cpu-utilization) provide information about CPU usage for user and system tasks with breakdowns by priority and operation type.
- [Storage utilization metrics](https://docs.cloud.google.com/spanner/docs/storage-utilization) provide information about database and backup storage.
- [Spanner's built-in statistics tables](https://docs.cloud.google.com/spanner/docs/introspection) provide insights about queries, transactions, and reads to help you discover issues in your databases.

For a complete list of system insights, see [Monitor instances with system insights](https://docs.cloud.google.com/spanner/docs/monitoring-console) . To learn more about monitoring your Spanner resources, see [Monitor instances with Cloud Monitoring](https://docs.cloud.google.com/spanner/docs/monitoring-cloud) .

### Pricing

There is no additional charge for using the Cassandra endpoint. You are charged the standard Spanner pricing for the amount of compute capacity that your instance uses and the amount of storage that your database uses.

For more information, see [Spanner pricing](https://cloud.google.com/spanner/pricing) .

## What's next

- Learn how to [Migrate from Cassandra to Spanner](https://docs.cloud.google.com/spanner/docs/non-relational/migrate-from-cassandra-to-spanner) .
- Learn how to [Connect to Spanner using the Cassandra Adapter](https://docs.cloud.google.com/spanner/docs/non-relational/connect-cassandra-adapter) .
- Try the [Spanner for Cassandra users codelab](https://codelabs.developers.google.com/codelabs/spanner-cassandra-adapter-getting-started#0) .
