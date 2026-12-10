---
name: documents/docs.cloud.google.com/spanner/docs/user-defined-functions
uri: https://docs.cloud.google.com/spanner/docs/user-defined-functions
title: User-defined SQL functions overview
description: Learn about user-defined SQL scalar functions (SQL UDFs) in Spanner.
data_source: docs.cloud.google.com
---

This document describes user-defined SQL scalar functions (SQL UDFs) in Spanner for both the GoogleSQL and PostgreSQL dialects.

A user-defined function (UDF) lets you create a custom function that invokes a SQL expression. A scalar UDF accepts zero or more parameters as input and returns a single scalar value. Spanner supports only scalar UDFs; it doesn't support aggregate UDFs.

You define SQL UDFs within the schema using `CREATE FUNCTION` statements, so that you can invoke them later in queries and schema statements.

## UDF dependents

Objects that rely on the calculations of a SQL UDF are called *UDF dependents* . UDFs can only be changed if the objects that rely on them continue working. The limitations for changing UDFs are:

- **Logical generated columns:** you can modify the UDF if dependent columns remain valid. This means you must retain the same return type and parameter signature, and the UDF can't become volatile.
- **`STORED VOLATILE` generated columns:** you can modify the UDF if dependent columns remain valid. This means you must retain the same return type and parameter signature, and the UDF can't become volatile.
- **`STORED` generated columns:** you can't modify the UDF's logic because the values are computed at write time and stored. However, you can replace it with an identical definition to ensure that re-running SQL statements with `CREATE OR REPLACE FUNCTION` don't cause an error.
- **Check constraints:** you can't modify the UDF. This restriction ensures the integrity of the data validated by the constraint.
- **Default values:** you can change only the UDF body, provided the signature and other properties remain the same.
- **Views:** you can modify the UDF.
- **Other SQL UDFs:** you can modify the UDF.

You can't drop a SQL UDF if it is a dependency of another user-defined function, view, column expression, or task. An update to a SQL UDF fails if it breaks any fundamental rules, called *invariants* —such as the required data type—that any of its dependents rely on to work correctly. Spanner doesn't support cascading delete of a SQL UDF's dependents. If a column or table uses a SQL UDF, you can't delete the UDF until you remove those objects.

Direct dependency relationships between SQL UDFs and change streams can't be made. You can't reference a SQL UDF in a change stream definition or a change stream in a SQL UDF definition. Change streams don't impose additional alter restrictions on a SQL UDF beyond what is already enforced by other dependents.

## Features

The following features apply to both GoogleSQL and PostgreSQL SQL UDFs:

- **Function references** : you can reference functions in the UDF body, including built-in functions, other SQL UDFs, and Sequences. However, Spanner doesn't support recursion (a SQL UDF invoking itself).
- **Vectorized execution** : Spanner supports vectorized execution of SQL UDFs.
- **UDF invocation in column expressions** : you can invoke UDFs in column expressions (generated columns, check constraints, and default values). However, the UDF body must not contain scans or subqueries, and the return type must not be `TOKENLIST` . Additionally, the UDF properties must be compatible with the column expression type. For example, `STORED` generated columns and check constraints need a UDF to provide an unchanging, deterministic value.

## Limitations

The following limitations apply to both GoogleSQL and PostgreSQL SQL UDFs:

- **Overloading:** you can't create multiple functions with the same name but different signatures.
- **Language Specification:** you can't specify other languages (like JavaScript) for SQL UDFs; Spanner supports only SQL.
- **Rights:** Spanner UDFs support only `INVOKER` rights (executed with the privileges of the invoking user or role); they don't support `DEFINER` rights (executing with the privileges of the defining user or role).
- **Function Types:** Spanner UDFs don't support aggregate functions.
- **Data Types:** Spanner UDFs don't support `TABLE` or `ANY TABLE` type parameters.
- **Function Body:** you can't use multi-statement UDF bodies, Data Definition Language (DDL), or Data Manipulation Language (DML) statements within the function body.
- **Non-function schema dependencies:** Spanner UDFs don't support dependencies on objects like tables and views.
- **Default Schema:** you can't create UDFs in the default (unnamed) schema; you must use fully qualified names.

### GoogleSQL limitations

In addition to the general limitations, Spanner UDFs don't support the following features for SQL UDFs with GoogleSQL:

- **Keywords:** Spanner UDFs don't support `TEMPORARY` , `TEMP` , `PRIVATE` , or `PUBLIC` keywords.
- **Data Types:** Spanner UDFs don't support `ANY TYPE` parameters.
- **System Functions:** you can't use `PENDING_COMMIT_TIMESTAMP()` in the SQL UDF body or as an argument to a SQL UDF call.

### PostgreSQL limitations

In addition to the general limitations, specific configurations apply to the PostgreSQL dialect implementation:

- **Information Schema:** you can access SQL UDF metadata in the relevant `information_schema` tables, such as `routines` and `parameters` .
  - The tables may include custom Spanner columns like `SPANNER_TYPE` for DDL-compatible type names.
  - Spanner implements a `ROUTINES.SPANNER_DETERMINISM` column to show the user-specified determinism ( `IMMUTABLE` , `STABLE` , `VOLATILE` ) that import and export require.
- **Fully Qualified Access:** you must access UDFs in named schemas using their fully qualified function name (for example, `my_schema.upper()` ). This restriction prevents UDFs from shadowing built-in functions.
- **Data Types:** while PostgreSQL allows parameters to be defined as `ANY TYPE` , Spanner UDFs don't support `ANY TYPE` parameters.

## What's next

- Learn how to [Create and manage user-defined SQL functions](https://docs.cloud.google.com/spanner/docs/create-manage-user-defined-functions) .
