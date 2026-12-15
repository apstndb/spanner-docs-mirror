---
name: documents/docs.cloud.google.com/spanner/docs/open-source-jdbc
uri: https://docs.cloud.google.com/spanner/docs/open-source-jdbc
title: Spanner JDBC driver
description: Review supported features and capabilities for the Google-authored Spanner JDBC driver.
data_source: docs.cloud.google.com
---

This page describes the Spanner JDBC driver, which is recommended and authored by Google.

Google offers an open-source JDBC driver for Spanner. The open-source driver enables applications to access Spanner through the Java Database Connectivity (JDBC) API.

This page answers frequently asked questions about the Spanner JDBC driver. To learn how to use the driver, see [Connect JDBC to a GoogleSQL-dialect database](https://docs.cloud.google.com/spanner/docs/use-oss-jdbc) .

## DML and DDL support

The Spanner JDBC driver supports data manipulation language (DML) and data definition language (DDL) statements.

## Parent-child and interleaved table relationships

Interleaved table relationships are mapped to foreign key relationships in JDBC. In Spanner, a record in the child table interleaved with a parent has its primary key dependent on the associated parent table record's primary key. Spanner defines the child table's *parent primary key* portion of its primary key as the foreign key, referencing the parent table's primary key.

As a result, you can navigate the interleaved table relationships by using the foreign key metadata calls in `DatabaseMetaData` . For more information, see [About schemas](https://docs.cloud.google.com/spanner/docs/schema-and-data-model) .

## Data type support

The Spanner JDBC driver doesn't support the Spanner `STRUCT` data type. All other types have appropriate mappings.

## Index support

You can use indexes in `SELECT` queries by using the appropriate [query syntax](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax) . The open-source driver can also create and modify indexes as DDL statements. You can access information about particular indexes by using the `DatabaseMetaData.getIndexInfo()` method.

## Parameterized query support

The Spanner JDBC driver supports positional parameterization.

## Connection pools

The Spanner JDBC driver doesn't pool or reuse JDBC `Connection` objects, and it doesn't automatically close open JDBC connections after 60 seconds. Internally, the driver pools the underlying Spanner client instances and shares them across JDBC connections that use the same connection properties. The driver closes an underlying Spanner client instance if it has had no open JDBC connections for 60 seconds.

To provide your own pool, use any standard JDBC connection pool. Configure the pool to use the driver class `com.google.cloud.spanner.jdbc.JdbcDriver` and set a valid Spanner JDBC connection URL.

## Limitations

The Spanner JDBC driver is subject to the limits of the underlying Spanner service. For more information, see [Quotas and limits](https://docs.cloud.google.com/spanner/quotas) .

## Support

For support options, see [Get support](https://docs.cloud.google.com/spanner/docs/getting-support) .

## What's next

Learn how to [Connect JDBC to a GoogleSQL-dialect database](https://docs.cloud.google.com/spanner/docs/use-oss-jdbc) .
