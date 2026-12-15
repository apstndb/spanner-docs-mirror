---
name: documents/docs.cloud.google.com/spanner/docs/tune-query-with-visualizer
uri: https://docs.cloud.google.com/spanner/docs/tune-query-with-visualizer
title: Tune a query using the query plan visualizer
description: Optimize Spanner query performance using the query plan visualizer in the {{dynamic_data.site_values.cloud_name_short}} console.
data_source: docs.cloud.google.com
---

The query plan visualizer lets you quickly understand the structure of the [query plan](https://docs.cloud.google.com/spanner/docs/query-execution-plans) chosen by Spanner to evaluate a query. This guide describes how to use a visual query plan to diagnose inefficiencies and tune slow queries.

For a detailed reference of the visualizer UI, metrics, and visual cues, see [Query plan visualizer overview](https://docs.cloud.google.com/spanner/docs/query-plan-visualizer-overview) .

## Before you begin

> **Note:** Spanner Studio (formerly labeled **Query** in the Google Cloud console) supports SQL, DML, and DDL operations in a single editor. For more information, see [Manage your data using the Google Cloud console](https://docs.cloud.google.com/spanner/docs/manage-data-using-console) .

To familiarize yourself with the parts of the Google Cloud console user interface mentioned in this guide, review the following sections:

### Run a query in Google Cloud console

You can run SQL queries on demand and open their visual execution plans from the **Explanation** tab in Spanner Studio. For step-by-step instructions, see [View an on-demand plan in Spanner Studio](https://docs.cloud.google.com/spanner/docs/query-plan-visualizer-overview#access-spanner-studio) .

### A tour of the query editor

The Spanner Studio page provides query tabs that let you type or paste SQL query and DML statements, run them against your database, and view their results and query execution plans. The key components of the Spanner Studio page are numbered in the following screenshot.

![**Figure 1.** Annotated query editor page.](https://docs.cloud.google.com/static/spanner/docs/images/console/annotated-query-editor.png)

1.  The *tab bar* shows the query tabs you have open. To create a new tab, click **New tab** .

    You can also use Gemini Code Assist to get AI-powered assistance. For more information, see [Write SQL with Gemini assistance](https://docs.cloud.google.com/spanner/docs/write-sql-gemini) .

2.  The *editor commands bar* provides these options:

    - The **Run** command executes the statements entered in the editing pane, producing query results in the **Results** tab and query execution plans in the **Explanation** tab. Change the default behavior using the drop-down to produce **Results only** or **Explanation only** .

      Highlighting something in the editor changes the **Run** command to **Run selected** , allowing you to execute what you have selected.

    - The **Save** command lets you create, save, and manage SQL scripts as saved queries. For more information, see [Saved queries overview](https://docs.cloud.google.com/spanner/docs/saved-queries) .

    - The **Format** command formats statements in the editor so that they are easier to read.

    - The **Clear** command deletes all text in the editor and clears the **Results** and **Explanation** subtabs.

    - The **Documentation** link opens a browser tab to Spanner documentation about SQL query syntax.

    Queries are validated automatically any time they are updated in the editor. If the statements are valid, the editor commands bar displays a confirmation check mark and the message **Valid** . If there are any issues, it displays an error message with details.

3.  The *editor* is where you enter SQL query and DML statements. Inputs are color-coded and line numbers are automatically added for multi-line statements.

    If you enter more than one statement in the editor, you must use a [terminating semicolon](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/lexical#terminating_semicolons) after each statement except the last one.

4.  The *bottom pane* of a query tab provides the following subtabs:
    - The **Results** subtab shows the results when you run the statements in the editor. For queries it shows a results table, and for DML statements like `INSERT` and `UPDATE` it shows a message about how many rows were affected.

      Optionally, click **Export** to export your query results. It provides the following options:

      - Download CSV
      - Download JSON
      - Export to Google Sheets
      - Copy to clipboard (CSV)
      - Copy to clipboard (TSV)
      - Copy to clipboard (JSON)

    - The **Explanation** subtab shows visual graphs of the query plans created when you run the statements in the editor.

### View sampled query plans

To compare the performance of a query over time, you can view [sampled query plans](https://docs.cloud.google.com/spanner/docs/query-execution-plans#sampled-plans) . For queries that consume higher CPU, Spanner retains sampled query plans for 30 days on the [Query insights](https://docs.cloud.google.com/spanner/docs/using-query-insights) page. Query plans aren't supported for queries with `partitionTokens` obtained from the `PartitionQuery` API or for [Partitioned DML](https://docs.cloud.google.com/spanner/docs/dml-partitioned) queries.

For step-by-step instructions, see [View a sampled plan in Query insights](https://docs.cloud.google.com/spanner/docs/query-plan-visualizer-overview#access-query-insights) .

### Take a tour of the query plan visualizer

After running a query in a query tab, click the **Explanation** tab below the query editor to open the query plan visualizer. Data flows from the bottom up, with tables and indexes at the bottom and the final output at the top. Use the **Expanded/Compact** view selector, zoom controls, and the mini-map in the upper-right corner of the graph to inspect large plans, or click an operator card to view its details.

![**Figure 2.** Example query plan visualization in Spanner Studio ( **Click to zoom in** ).](https://docs.cloud.google.com/static/spanner/docs/images/query-plan-visualizer-color.png)

![Visual query plan in Spanner Studio showing color-coded machine groups, Query summary, and Query execution timeline.](https://docs.cloud.google.com/static/spanner/docs/images/query-plan-visualizer-color.png)

For full details about the directed acyclic graph, visual performance cues, color-coded machine groups, [Query summary](https://docs.cloud.google.com/spanner/docs/query-plan-visualizer-overview#query-summary) , and [Query execution timeline](https://docs.cloud.google.com/spanner/docs/query-plan-visualizer-overview#query-execution-timeline) , see [Navigate the visualizer](https://docs.cloud.google.com/spanner/docs/query-plan-visualizer-overview#navigate-visualizer) .

To download a JSON version of an execution plan for troubleshooting and reload it in Spanner Studio later:

1.  In Spanner Studio, run a query.

2.  Click the **Explanation** tab.

3.  Click **Download JSON** . Saving the JSON doesn't save the query results. You can also share the file when contacting the Spanner team for [support](https://docs.cloud.google.com/spanner/docs/getting-support) .

4.  Save and copy the contents of the JSON file.

5.  Open a new query editor tab and enter:

    ```
    PROTO:
    CONTENT_OF_JSON
    ```

6.  Click **Run** .

7.  Click the **Explanation** tab below the query editor to view the downloaded execution plan.

## Tune a query that exhibits poor performance

> **PostgreSQL interface note:** The examples in this topic are intended for GoogleSQL-dialect databases.

This walkthrough illustrates how to inspect a slow join query in the query plan visualizer and test an optimization using a join hint. The SQL examples use the following `Singers` and `Concerts` tables:

```googlesql
CREATE TABLE Singers (
  SingerId   INT64 NOT NULL,
  FirstName  STRING(1024),
  LastName   STRING(1024),
  SingerInfo BYTES(MAX),
  BirthDate  DATE
) PRIMARY KEY(SingerId);

CREATE TABLE Concerts (
  VenueId      INT64 NOT NULL,
  SingerId     INT64 NOT NULL,
  ConcertDate  DATE NOT NULL,
  BeginTime    TIMESTAMP,
  EndTime      TIMESTAMP,
  TicketPrices ARRAY<INT64>
) PRIMARY KEY(VenueId, SingerId, ConcertDate);
```

This walkthrough assumes a production-scale dataset with millions of rows across the `Singers` and `Concerts` tables. Because `Concerts` is a separate top-level table (not interleaved in `Singers` ), joining the two tables on `SingerId` can span multiple database splits and servers.

To investigate why a reporting query that counts recent concerts per singer runs slowly, open the Google Cloud console, navigate to your database, and open the [query editor](https://docs.cloud.google.com/spanner/docs/tune-query-with-visualizer#query-editor-tour) . Enter the following query into the editor:

```sql
SELECT
  s.SingerId,
  s.LastName,
  COUNT(*) AS concert_count
FROM
  Concerts AS c
JOIN
  Singers AS s
ON
  c.SingerId = s.SingerId
WHERE
  c.ConcertDate >= DATE '2024-01-01'
GROUP BY
  s.SingerId,
  s.LastName;
```

You can click **Format** to format the query for readability. Confirm that the editor commands bar shows **Valid** , and then click **Run** .

The **Results** tab displays the returned rows; view the statement header or the **Explanation** tab for the total elapsed time. If the query takes longer than expected on a large dataset, open the execution plan to inspect whether the query is executing efficiently.

### Analyze slow query with the query plan visualizer

To examine how Spanner executed the query, click the **Explanation** tab below the query editor. Even on a large plan, look for the following indicators (see **Figure 2** in [Take a tour of the query plan visualizer](https://docs.cloud.google.com/spanner/docs/tune-query-with-visualizer#visual-plan-tour) for an example layout from another query, and [Query plan visualizer overview](https://docs.cloud.google.com/spanner/docs/query-plan-visualizer-overview) for full panel descriptions):

- **Query summary** : Review **Total elapsed time** , **CPU time** , and **Remote calls** . When a broad predicate such as `c.ConcertDate >= DATE '2024-01-01'` qualifies a large proportion of the `Concerts` table, high **Remote calls** alongside high row volume entering a distributed apply join signals expensive cross-split lookups.
- **Query execution timeline** : Review how many machine groups were involved in running the query and how long each ran. A machine group runs a contiguous set of operators sequentially for a set of splits. Different machine groups run in parallel, and transitions between color-coded machine groups require remote procedure calls (RPCs). Clicking a machine group in the timeline highlights the corresponding operators in the graph.
- **Graph visual cues and Prominent operators** : Look for thick connector lines (high row counts passed into the join), latency and CPU time bars, and entries in **Prominent operators** (highest latency, CPU time, or row count) on the map side of the join. A warning triangle on `Concerts` indicates a full table scan, which is expected here because `ConcertDate` isn't indexed (and a secondary index offers little benefit when most rows qualify).

If the visualizer shows that Spanner chose a distributed apply join ( `Distributed cross apply` ) when a large number of rows qualify the filter on `Concerts` , Spanner sends batches of qualifying rows across splits to perform scattered seeks into `Singers` . Because total seeks and batched remote calls scale with the qualifying row count, switching to a [hash join](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#join_methods) can improve performance.

### Improve the query

To test a hash join instead of an apply join, add a [join hint](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#join_hints) ( `JOIN@{JOIN_METHOD=HASH_JOIN}` ). A hash join uses set-based processing by building a hash table from one input and probing it with the other, rather than performing repeated batched lookups (scattered seeks) across splits. (For PostgreSQL-dialect databases, see [PostgreSQL join hints](https://docs.cloud.google.com/spanner/docs/reference/postgresql/query-syntax#join-hints) .)

Here is the updated query:

```sql
SELECT
  s.SingerId,
  s.LastName,
  COUNT(*) AS concert_count
FROM
  Concerts AS c
JOIN@{JOIN_METHOD=HASH_JOIN}
  Singers AS s
ON
  c.SingerId = s.SingerId
WHERE
  c.ConcertDate >= DATE '2024-01-01'
GROUP BY
  s.SingerId,
  s.LastName;
```

Run the updated query and compare the **Results** and **Explanation** tabs against the original execution (use the **Expanded/Compact** selector to compare overall plan shapes):

- Review **Total elapsed time** , **CPU time** , and **Remote calls** in **Query summary** to see whether execution cost dropped.
- Inspect the **Query execution timeline** to compare the time spent in each machine group.
- Verify that the join operator switched to `Hash join` and that scattered seeks from `Distributed cross apply` are replaced by table scans feeding the hash join.

### Conclusion

In this scenario, you ran a slow join query and used the query plan visualizer to inspect its execution plan for inefficiencies. The following tabs summarize the query and plan behavior before and after adding the join hint:

### Before

```sql
SELECT
  s.SingerId,
  s.LastName,
  COUNT(*) AS concert_count
FROM
  Concerts AS c
JOIN
  Singers AS s
ON
  c.SingerId = s.SingerId
WHERE
  c.ConcertDate >= DATE '2024-01-01'
GROUP BY
  s.SingerId,
  s.LastName;
```

When the optimizer chooses a distributed apply join and a large percentage of rows from `Concerts` match the filter, Spanner sends batches of qualifying rows across splits to perform scattered seeks into `Singers` , which can increase **Remote calls** and **Total elapsed time** .

### After

```sql
SELECT
  s.SingerId,
  s.LastName,
  COUNT(*) AS concert_count
FROM
  Concerts AS c
JOIN@{JOIN_METHOD=HASH_JOIN}
  Singers AS s
ON
  c.SingerId = s.SingerId
WHERE
  c.ConcertDate >= DATE '2024-01-01'
GROUP BY
  s.SingerId,
  s.LastName;
```

Adding `@{JOIN_METHOD=HASH_JOIN}` switches execution to a set-based hash join, replacing scattered seeks into `Singers` with sequential scans and reducing batched lookup RPCs ( **Remote calls** ) on large, low-selectivity joins.

A key indicator that a join might benefit from tuning is when a large proportion of rows from the outer table qualify the `WHERE` filter ( `c.ConcertDate >= DATE '2024-01-01'` in this example). Performing scattered seeks across splits for so many rows is often expensive; switching to a hash join—and comparing the plans in the query plan visualizer—can significantly improve performance.

> **Note:** Avoid relying on Spanner Studio for performance benchmarking. Always validate query hints against representative production-scale load tests. For details, see [Benchmark recommendations](https://docs.cloud.google.com/spanner/docs/query-tuning#benchmarking) .

## What's next

- Review the [Query plan visualizer overview](https://docs.cloud.google.com/spanner/docs/query-plan-visualizer-overview) for full UI and metric definitions.
- Learn additional optimization techniques in [Tune query performance](https://docs.cloud.google.com/spanner/docs/query-tuning) .
- For the complete query plan reference, refer to [Query execution plans](https://docs.cloud.google.com/spanner/docs/query-execution-plans) .
- For the complete operator reference, refer to [Query execution operators](https://docs.cloud.google.com/spanner/docs/query-execution-operators) .
