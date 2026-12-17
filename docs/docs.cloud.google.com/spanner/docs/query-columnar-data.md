---
name: documents/docs.cloud.google.com/spanner/docs/query-columnar-data
uri: https://docs.cloud.google.com/spanner/docs/query-columnar-data
title: Query columnar data
description: Accelerate analytical queries in Spanner by querying data stored in the in-memory columnar engine for faster scan performance.
data_source: docs.cloud.google.com
---

> **Note:** This feature is available with the Spanner Enterprise edition and Enterprise Plus edition. For more information, see the [Spanner editions overview](https://docs.cloud.google.com/spanner/docs/editions-overview) .

To accelerate analytical workloads and aggregations in Spanner, you can query data that the [Spanner columnar engine](https://docs.cloud.google.com/spanner/docs/columnar-engine) stores in columnar format, which scans only the columns that a query references instead of entire rows. To force or disable columnar scans, use the `scan_method` query hint. You can also read columnar data from BigQuery by using federated queries.

## Query columnar data

Spanner query engine analyzes queries and automatically selects the columnar format if it is beneficial. However, several classes of queries might still need the query hint to use the columnar format. The following are examples of how to use the `@{scan_method=columnar}` query hint:

### GoogleSQL

- `@{scan_method=columnar} SELECT COUNT(*) FROM Singers;`
- `SELECT COUNT(*) FROM Singers @{scan_method=columnar};`
- `@{scan_method=columnar} SELECT MsgBlob FROM Messages WHERE id='1234';`

### PostgreSQL

- `/*@ scan_method=columnar */ SELECT COUNT(*) FROM "Singers";`
- `SELECT COUNT(*) FROM "Singers" /*@ scan_method=columnar*/;`
- `/*@ scan_method=columnar */ SELECT "MsgBlob" FROM "Messages" WHERE id ='1234';`

In addition, you can disable the automatic selection of columnar explicitly by using the query hint `@{scan_method=no_columnar}` .

## Query Spanner columnar data using BigQuery federated queries

To read Spanner columnar data from BigQuery, you can either create an [external dataset](https://docs.cloud.google.com/bigquery/docs/spanner-external-datasets#create_an_external_dataset) or use the [`EXTERNAL_QUERY`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/federated_query_functions#external_query) function.

When you query external datasets, columnar data is automatically used if it's available and suitable for your query.

If you use the `EXTERNAL_QUERY` function, Spanner automatically uses the columnar data if it's available and appropriate for the workload. You can also include the `@{scan_method=columnar}` hint in the nested Spanner query.

In the following example for using the query hint:

- The first argument to `EXTERNAL_QUERY` specifies the external connection and dataset, `my-project.us.albums` .
- The second argument is a SQL query that selects `MarketingBudget` from the `AlbumInfo` table where `MarketingBudget` is less than 500,000.
- The `@{scan_method=columnar}` hint optimizes the external query for columnar scanning.
- The outer `SELECT` statement calculates the sum of the `MarketingBudget` values returned by the external query.
- The `AS total_marketing_spend` clause assigns an alias to the calculated sum.

```googlesql
SELECT SUM(MarketingBudget) AS total_marketing_spend
FROM
  EXTERNAL_QUERY(
    'my-project.us.albums',
    '@{scan_method=columnar} SELECT AlbumInfo.MarketingBudget FROM AlbumInfo WHERE AlbumInfo.MarketingBudget < 500000;');
```

## What's next

- Learn about [columnar engine](https://docs.cloud.google.com/spanner/docs/columnar-engine) .
- Learn how to [enable columnar engine](https://docs.cloud.google.com/spanner/docs/configure-columnar-engine) .
- Learn how to [monitor columnar engine](https://docs.cloud.google.com/spanner/docs/monitor-columnar-engine) .
