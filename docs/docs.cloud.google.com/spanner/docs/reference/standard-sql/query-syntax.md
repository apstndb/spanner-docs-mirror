---
name: documents/docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax
uri: https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax
title: Query syntax in GoogleSQL
description: Learn GoogleSQL query syntax in Spanner, including SELECT, FROM, joins, WHERE, GROUP BY, ORDER BY, set operators, and WITH clauses.
data_source: docs.cloud.google.com
---

> GoogleSQL is the new name for Google Standard SQL! New name, same great SQL dialect.

Query statements scan one or more tables or expressions and return the computed result rows. This topic describes the syntax for SQL queries in GoogleSQL for Spanner.

## SQL syntax notation rules

The following table lists and describes the syntax notation rules that GoogleSQL documentation commonly uses.

| Notation                      | Example            | Description                                                                          |
|-------------------------------|--------------------|--------------------------------------------------------------------------------------|
| Square brackets               | `[ ]`              | Optional clauses                                                                     |
| Parentheses                   | `( )`              | Literal parentheses                                                                  |
| Vertical bar                  | `|`                | Logical `XOR` (exclusive `OR` )                                                      |
| Curly braces                  | `{ }`              | A set of options, such as `{ a | b | c }` . Select one option.                       |
| Ellipsis                      | `...`              | The preceding item can repeat.                                                       |
| Comma                         | `,`                | Literal comma                                                                        |
| Comma followed by an ellipsis | `, ...`            | The preceding item can repeat in a comma-separated list.                             |
| Item list                     | `item [, ...]`     | One or more items                                                                    |
| `[item, ...]`                 | Zero or more items |                                                                                      |
| Double quotes                 | `""`               | The enclosed syntax characters (for example, `"{"..."}"` ) are literal and required. |
| Angle brackets                | `<>`               | Literal angle brackets                                                               |

## SQL syntax

```
query_statement:
  [ statement_hint_expr ]
  [ table_hint_expr ]
  [ group_hint_expr ]
  [ join_hint_expr ]
  query_expr

query_expr:
  [ WITH cte[, ...] ]
  { select | ( query_expr ) | set_operation }
  [ ORDER BY expression [{ ASC | DESC }] [, ...] ]
  [ LIMIT count [ OFFSET skip_rows ] ]
  [ FOR UPDATE ]

select:
  SELECT
    [ { ALL | DISTINCT } ]
    [ AS { typename | STRUCT | VALUE } ]
    select_list
  [ FROM from_clause[, ...] ]
  [ WHERE bool_expression ]
  [ GROUP [  group_hint_expr ] BY group_by_specification ]
  [ HAVING bool_expression ]
```

## `SELECT` statement

```
SELECT
  [ { ALL | DISTINCT } ]
  [ AS { typename | STRUCT | VALUE } ]
  select_list

select_list:
  { select_all | select_expression } [, ...]

select_all:
  [ expression. ]*
  [ EXCEPT ( column_name [, ...] ) ]
  [ REPLACE ( expression AS column_name [, ...] ) ]

select_expression:
  expression [ [ AS ] alias ]
```

The `SELECT` list defines the columns that the query will return. Expressions in the `SELECT` list can refer to columns in any of the `from_item` s in its corresponding `FROM` clause.

Each item in the `SELECT` list is one of:

- `*`
- `expression`
- `expression.*`

### `SELECT *`

`SELECT *` , often referred to as *select star* , produces one output column for each column that the `FROM` clause output returns. For example, in a `USING` join, `SELECT *` emits a single combined column per listed name rather than duplicate columns from each input.

```googlesql
SELECT * FROM (SELECT "apple" AS fruit, "carrot" AS vegetable);

/*-------+-----------+
 | fruit | vegetable |
 +-------+-----------+
 | apple | carrot    |
 +-------+-----------*/
```

### `SELECT expression`

Items in a `SELECT` list can be expressions. These expressions evaluate to a single value and produce one output column, with an optional explicit `alias` .

If the expression doesn't have an explicit alias, it receives an implicit alias according to the rules for [implicit aliases](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#implicit_aliases) , if possible. Otherwise, the column is anonymous and you can't refer to it by name elsewhere in the query.

### `SELECT expression.*`

An item in a `SELECT` list can also take the form of `expression.*` . This produces one output column for each column or top-level field of `expression` . The expression must either be a table alias or evaluate to a single value of a data type with fields, such as a STRUCT.

> **Note:** The `*` or `.*` wildcard preserves the order of the fields in the data structure on which they're operating.

The following query produces one output column for each column in the table `groceries` , aliased as `g` .

```googlesql
WITH groceries AS
  (SELECT "milk" AS dairy,
   "eggs" AS protein,
   "bread" AS grain)
SELECT g.*
FROM groceries AS g;

/*-------+---------+-------+
 | dairy | protein | grain |
 +-------+---------+-------+
 | milk  | eggs    | bread |
 +-------+---------+-------*/
```

More examples:

```googlesql
WITH locations AS
  (SELECT STRUCT("Seattle" AS city, "Washington" AS state) AS location
  UNION ALL
  SELECT STRUCT("Phoenix" AS city, "Arizona" AS state) AS location)
SELECT l.location.*
FROM locations l;

/*---------+------------+
 | city    | state      |
 +---------+------------+
 | Seattle | Washington |
 | Phoenix | Arizona    |
 +---------+------------*/
```

```googlesql
WITH locations AS
  (SELECT ARRAY<STRUCT<city STRING, state STRING>>[("Seattle", "Washington"),
    ("Phoenix", "Arizona")] AS location)
SELECT l.LOCATION[offset(0)].*
FROM locations l;

/*---------+------------+
 | city    | state      |
 +---------+------------+
 | Seattle | Washington |
 +---------+------------*/
```

### `SELECT * EXCEPT`

A `SELECT * EXCEPT` statement specifies the names of one or more columns to exclude from the result. All matching column names are omitted from the output.

```googlesql
WITH orders AS
  (SELECT 5 as order_id,
  "sprocket" as item_name,
  200 as quantity)
SELECT * EXCEPT (order_id)
FROM orders;

/*-----------+----------+
 | item_name | quantity |
 +-----------+----------+
 | sprocket  | 200      |
 +-----------+----------*/
```

> **Note:** `SELECT * EXCEPT` doesn't exclude columns that don't have names. Also, `SELECT * EXCEPT` and the [`EXCEPT`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#except) set operator have different use cases and rules.

### `SELECT * REPLACE`

A `SELECT * REPLACE` statement specifies one or more `expression AS identifier` clauses. Each identifier must match a column name from the `SELECT *` statement. In the output column list, the column that matches the identifier in a `REPLACE` clause is replaced by the expression in that `REPLACE` clause.

A `SELECT * REPLACE` statement doesn't change the names or order of columns. However, it can change the value and the value type.

```googlesql
WITH orders AS
  (SELECT 5 as order_id,
  "sprocket" as item_name,
  200 as quantity)
SELECT * REPLACE ("widget" AS item_name)
FROM orders;

/*----------+-----------+----------+
 | order_id | item_name | quantity |
 +----------+-----------+----------+
 | 5        | widget    | 200      |
 +----------+-----------+----------*/

WITH orders AS
  (SELECT 5 as order_id,
  "sprocket" as item_name,
  200 as quantity)
SELECT * REPLACE (quantity/2 AS quantity)
FROM orders;

/*----------+-----------+----------+
 | order_id | item_name | quantity |
 +----------+-----------+----------+
 | 5        | sprocket  | 100      |
 +----------+-----------+----------*/
```

> **Note:** `SELECT * REPLACE` doesn't replace columns that don't have names.

### `SELECT DISTINCT`

A `SELECT DISTINCT` statement discards duplicate rows and returns only the remaining rows. `SELECT DISTINCT` can't return columns of the following types:

- `PROTO`
- `STRUCT`
- `ARRAY`
- `GRAPH_ELEMENT`
- `GRAPH_PATH`

### `SELECT ALL`

A `SELECT ALL` statement returns all rows, including duplicate rows. `SELECT ALL` is the default behavior of `SELECT` .

### `STRUCT` values in `SELECT` statements

- Queries that return a `STRUCT` at the root of the return type aren't supported in Spanner APIs. For example, the following query is supported **only as a subquery** :

  ```googlesql
  SELECT STRUCT(1, 2) FROM Users;
  ```

- Returning an array of structs is supported. For example, the following queries **are** supported in Spanner APIs:

  ```googlesql
  SELECT ARRAY(SELECT STRUCT(1 AS A, 2 AS B)) FROM Users;
  ```

  ```googlesql
  SELECT ARRAY(SELECT AS STRUCT 1 AS a, 2 AS b) FROM Users;
  ```

- However, query shapes that can return an `ARRAY<STRUCT<...>>` typed `NULL` value or an `ARRAY<STRUCT<...>>` typed value with an element that's `NULL` aren't supported in Spanner APIs, so the following query is supported **only as a subquery** :

  ```googlesql
  SELECT ARRAY(SELECT IF(STARTS_WITH(Users.username, "a"), NULL, STRUCT(1, 2)))
  FROM Users;
  ```

> **Note:** Spanner uses conservative static analysis to detect whether a query can return a `NULL` array of structs or `NULL` struct elements. As a result, Spanner can reject some queries that never return `NULL` at runtime, so you might need to adjust the query shape. A reliable pattern for constructing an array of struct values is an `ARRAY(SELECT AS STRUCT ...)` subquery.

See [Querying `STRUCT` elements in an array](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/arrays#query_structs_in_an_array) for more examples of how to query `STRUCT` values inside an array.

Also see notes about using `STRUCT` values in [subqueries](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/subqueries) .

### `SELECT AS STRUCT`

```googlesql
SELECT AS STRUCT expr [[AS] struct_field_name1] [,...]
```

This produces a [value table](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#value_tables) with a STRUCT row type, where the STRUCT field names and types match the column names and types produced in the `SELECT` list.

Example:

```googlesql
SELECT ARRAY(SELECT AS STRUCT 1 a, 2 b)
```

`SELECT AS STRUCT` can be used in a scalar or array subquery to produce a single STRUCT type grouping multiple values together. Scalar and array subqueries (see [Subqueries](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/subqueries) ) are normally not allowed to return multiple columns, but can return a single column with STRUCT type.

Anonymous columns are allowed.

Example:

```googlesql
SELECT AS STRUCT 1 x, 2, 3
```

The query above produces STRUCT values of type `STRUCT<int64 x, int64, int64>.` The first field has the name `x` while the second and third fields are anonymous.

The example above produces the same result as this `SELECT AS VALUE` query using a struct constructor:

```googlesql
SELECT AS VALUE STRUCT(1 AS x, 2, 3)
```

Duplicate columns are allowed.

Example:

```googlesql
SELECT AS STRUCT 1 x, 2 y, 3 x
```

The query above produces STRUCT values of type `STRUCT<int64 x, int64 y, int64 x>.` The first and third fields have the same name `x` while the second field has the name `y` .

The example above produces the same result as this `SELECT AS VALUE` query using a struct constructor:

```googlesql
SELECT AS VALUE STRUCT(1 AS x, 2 AS y, 3 AS x)
```

### `SELECT AS typename`

```googlesql
SELECT AS typename
  expr [[AS] field]
  [, ...]
```

A `SELECT AS typename` statement produces a value table where the row type is a specific named type. Currently, [protocol buffers](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/protocol-buffers) are the only supported type that can be used with this syntax.

When selecting as a type that has fields, such as a proto message type, the `SELECT` list may produce multiple columns. Each produced column must have an explicit or [implicit](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#implicit_aliases) alias that matches a unique field of the named type.

When used with `SELECT DISTINCT` , or `GROUP BY` or `ORDER BY` using column ordinals, these operators are first applied on the columns in the `SELECT` list. The value construction happens last. This means that `DISTINCT` can be applied on the input columns to the value construction, including in cases where `DISTINCT` wouldn't be allowed after value construction because grouping isn't supported on the constructed type.

The following is an example of a `SELECT AS typename` query.

```googlesql
SELECT AS tests.TestProtocolBuffer mytable.key int64_val, mytable.name string_val
FROM mytable;
```

The query returns the output as a `tests.TestProtocolBuffer` protocol buffer. `mytable.key int64_val` means that values from the `key` column are stored in the `int64_val` field in the protocol buffer. Similarly, values from the `mytable.name` column are stored in the `string_val` protocol buffer field.

To learn more about protocol buffers, see [Work with protocol buffers](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/protocol-buffers) .

### `SELECT AS VALUE`

`SELECT AS VALUE` produces a [value table](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#value_tables) from any `SELECT` list that produces exactly one column. Instead of producing an output table with one column, possibly with a name, the output will be a value table where the row type is just the value type that was produced in the one `SELECT` column. Any alias the column had will be discarded in the value table.

Example:

```googlesql
SELECT AS VALUE 1
```

The query above produces a table with row type INT64.

Example:

```googlesql
SELECT AS VALUE STRUCT(1 AS a, 2 AS b) xyz
```

The query above produces a table with row type `STRUCT<a int64, b int64>` .

Example:

```googlesql
SELECT AS VALUE v FROM (SELECT AS STRUCT 1 a, true b) v WHERE v.b
```

Given a value table `v` as input, the query above filters out certain values in the `WHERE` clause, and then produces a value table using the exact same value that was in the input table. If the query above didn't use `SELECT AS VALUE` , then the output table schema would differ from the input table schema because the output table would be a regular table with a column named `v` containing the input value.

## `FROM` clause

```
FROM from_clause[, ...]

from_clause:
  from_item
  [ tablesample_operator ]

from_item:
  {
    table_name [ table_hint_expr ] [ as_alias ]
    | { join_operation | ( join_operation ) }
    | ( query_expr ) [ table_hint_expr ] [ as_alias ]
    | field_path
    | unnest_operator
    | cte_name [ table_hint_expr ] [ as_alias ]
    | graph_table_operator [ as_alias ]
  }

as_alias:
  [ AS ] alias
```

The `FROM` clause indicates the table or tables from which to retrieve rows, and specifies how to join those rows together to produce a single stream of rows for processing in the rest of the query.

#### `tablesample_operator`

See [TABLESAMPLE operator](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#tablesample_operator) .

#### `graph_table_operator`

See [GRAPH_TABLE operator](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/graph-sql-queries#graph_table_operator) .

#### `table_name`

The name of an existing table.

```
SELECT * FROM Roster;
```

#### `join_operation`

See [Join operation](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#join_types) .

#### `query_expr`

`( query_expr ) [ [ AS ] alias ]` is a [table subquery](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/subqueries#table_subquery_concepts) .

#### `field_path`

In the `FROM` clause, `field_path` is any path that resolves to a field within a data type. `field_path` can go arbitrarily deep into a nested data structure.

Some examples of valid `field_path` values include:

```googlesql
SELECT * FROM T1 t1, t1.array_column;

SELECT * FROM T1 t1, t1.struct_column.array_field;

SELECT (SELECT ARRAY_AGG(c) FROM t1.array_column c) FROM T1 t1;

SELECT a.struct_field1 FROM T1 t1, t1.array_of_structs a;

SELECT (SELECT STRING_AGG(a.struct_field1) FROM t1.array_of_structs a) FROM T1 t1;
```

Field paths in the `FROM` clause must end in an array or a repeated field. In addition, field paths can't contain arrays or repeated fields before the end of the path. For example, the path `array_column.some_array.some_array_field` is invalid because it contains an array before the end of the path.

> **Note:** If a path has only one name, it's interpreted as a table. To work around this, wrap the path using `UNNEST` , or use the fully-qualified path.

> **Note:** If a path has more than one name, and it matches a field name, it's interpreted as a field name. To force the path to be interpreted as a table name, wrap the path using `` ` `` .

#### `unnest_operator`

See [UNNEST operator](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#unnest_operator) .

#### `cte_name`

Common table expressions (CTEs) in a [`WITH` Clause](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#with_clause) act like temporary tables that you can reference anywhere in the `FROM` clause. In the example below, `subQ1` and `subQ2` are CTEs.

Example:

```googlesql
WITH
  subQ1 AS (SELECT * FROM Roster WHERE SchoolID = 52),
  subQ2 AS (SELECT SchoolID FROM subQ1)
SELECT DISTINCT * FROM subQ2;
```

## `UNNEST` operator

```
unnest_operator:
  {
    UNNEST( array ) [ as_alias ]
    | array_path [ as_alias ]
  }
  [ table_hint_expr ]
  [ WITH OFFSET [ as_alias ] ]

array:
  { array_expression | array_path }

as_alias:
  [AS] alias
```

The `UNNEST` operator takes an array and returns a table with one row for each element in the array. The output of `UNNEST` is one [value table](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#value_tables) column. For these `ARRAY` element types, `SELECT *` against the value table column returns multiple columns:

- `STRUCT`
- `PROTO`

Input values:

- `array_expression` : An expression that produces an array and that's not an array path.

- `array_path` : The path to an `ARRAY` type.

  - In an implicit `UNNEST` operation, the path must start with a [range variable](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#range_variables) name.
  - In an explicit `UNNEST` operation, the path can optionally start with a [range variable](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#range_variables) name.

  The `UNNEST` operation with any [correlated](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#correlated_join) `array_path` must be on the right side of a `CROSS JOIN` , `LEFT JOIN` , or `INNER JOIN` operation.

- `as_alias` : If specified, defines the explicit name of the value table column containing the array element values. It can be used to refer to the column elsewhere in the query.

- `WITH OFFSET` : `UNNEST` destroys the order of elements in the input array. Use this optional clause to return an additional column with the array element indexes, or *offsets* . Offset counting starts at zero for each row produced by the `UNNEST` operation. This column has an optional alias; If the optional alias isn't used, the default column name is `offset` .

  Example:

  ```googlesql
  SELECT * FROM UNNEST ([10,20,30]) as numbers WITH OFFSET;

  /*---------+--------+
   | numbers | offset |
   +---------+--------+
   | 10      | 0      |
   | 20      | 1      |
   | 30      | 2      |
   +---------+--------*/
  ```

You can also use `UNNEST` outside of the `FROM` clause with the [`IN` operator](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/operators#in_operators) .

For several ways to use `UNNEST` , including construction, flattening, and filtering, see [Work with arrays](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/arrays) .

To learn more about the ways you can use `UNNEST` explicitly and implicitly, see [Explicit and implicit `UNNEST`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#explicit_implicit_unnest) .

### `UNNEST` and structs

For an input array of structs, `UNNEST` returns a row for each struct, with a separate column for each field in the struct. The alias for each column is the name of the corresponding struct field.

Example:

```googlesql
SELECT *
FROM UNNEST(
  ARRAY<
    STRUCT<
      x INT64,
      y STRING,
      z ARRAY<INT64>>>[
        (1, 'foo', [10, 11]),
        (3, 'bar', [20, 21])]);

/*---+-----+----------+
 | x | y   | z        |
 +---+-----+----------+
 | 1 | foo | {10, 11} |
 | 3 | bar | {20, 21} |
 +---+-----+----------*/
```

### `UNNEST` and protocol buffers

You can use `UNNEST` with an array of protocol buffers or with repeated fields contained inside a protocol buffer.

#### Array of protocol buffers

For an input array of protocol buffers, `UNNEST` returns a row for each protocol buffer, with a separate column for each field in the protocol buffer. The alias for each column is the name of the corresponding protocol buffer field.

Example:

```googlesql
SELECT *
FROM UNNEST(
  ARRAY<googlesql.examples.music.Album>[
    NEW googlesql.examples.music.Album (
      'The Goldberg Variations' AS album_name,
      ['Aria', 'Variation 1', 'Variation 2'] AS song
    )
  ]
);

/*-------------------------+--------+----------------------------------+
 | album_name              | singer | song                             |
 +-------------------------+--------+----------------------------------+
 | The Goldberg Variations | NULL   | [Aria, Variation 1, Variation 2] |
 +-------------------------+--------+----------------------------------*/
```

As with structs, you can alias `UNNEST` to define a range variable. You can reference this alias in the `SELECT` list to return a value table where each row is a protocol buffer element from the array.

```googlesql
SELECT proto_value
FROM UNNEST(
  ARRAY<googlesql.examples.music.Album>[
    NEW googlesql.examples.music.Album (
      'The Goldberg Variations' AS album_name,
      ['Aria', 'Var. 1'] AS song
    )
  ]
) AS proto_value;

/*---------------------------------------------------------------------+
 | proto_value                                                         |
 +---------------------------------------------------------------------+
 | {album_name: "The Goldberg Variations" song: "Aria" song: "Var. 1"} |
 +---------------------------------------------------------------------*/
```

#### Repeated fields in a protocol buffer

GoogleSQL represents repeated fields inside a protocol buffer as arrays. When querying a table with a protocol buffer column, you can unnest its repeated fields directly.

Consider a table called `Music` with a protocol buffer column called `album` of type `googlesql.examples.music.Album` . In this table, `album` contains a repeated scalar `song` field and a single `singer` message field with a repeated `residence` message field (repeated residences, not repeated singers). Suppose `Music` contains two rows:

- `'The Goldberg Variations'` , which has three `song` values ( `'Aria'` , `'Var. 1'` , `'Var. 2'` ) and a `singer` message with two `residence` values ( `'Seattle'` , `'USA'` and `'Eugene'` , `'USA'` ).
- `'Mass in B Minor'` , which has an empty `song` field and no `singer` value.

The following query unnests the repeated scalar `song` field:

```googlesql
-- Unnest a repeated scalar field (song)
SELECT
  Music.album.album_name,
  song_title
FROM
  Music
CROSS JOIN
  UNNEST(Music.album.song) AS song_title;

/*-------------------------+------------+
 | album_name              | song_title |
 +-------------------------+------------+
 | The Goldberg Variations | Aria       |
 | The Goldberg Variations | Var. 1     |
 | The Goldberg Variations | Var. 2     |
 +-------------------------+------------*/
```

When you unnest repeated message fields, you can access the fields of each nested protocol buffer message using the dot operator:

```googlesql
-- Unnest a repeated message field (residence in singer)
SELECT
  Music.album.album_name,
  residence.city,
  residence.country
FROM
  Music
CROSS JOIN
  UNNEST(Music.album.singer.residence) AS residence;

/*-------------------------+---------+---------+
 | album_name              | city    | country |
 +-------------------------+---------+---------+
 | The Goldberg Variations | Seattle | USA     |
 | The Goldberg Variations | Eugene  | USA     |
 +-------------------------+---------+---------*/
```

To include rows where the repeated field is empty or `NULL` (for example, when a parent message is unset), use `LEFT JOIN UNNEST` :

```googlesql
-- Preserve albums with no songs
SELECT
  Music.album.album_name,
  song_title
FROM
  Music
LEFT JOIN
  UNNEST(Music.album.song) AS song_title;

/*-------------------------+------------+
 | album_name              | song_title |
 +-------------------------+------------+
 | The Goldberg Variations | Aria       |
 | The Goldberg Variations | Var. 1     |
 | The Goldberg Variations | Var. 2     |
 | Mass in B Minor         | NULL       |
 +-------------------------+------------*/
```

To return the zero-based index of each element in the repeated field, use `WITH OFFSET` :

```googlesql
-- Include the track number (offset) of each song
SELECT
  Music.album.album_name,
  song_title,
  offset
FROM
  Music
CROSS JOIN
  UNNEST(Music.album.song) AS song_title WITH OFFSET;

/*-------------------------+------------+--------+
 | album_name              | song_title | offset |
 +-------------------------+------------+--------+
 | The Goldberg Variations | Aria       | 0      |
 | The Goldberg Variations | Var. 1     | 1      |
 | The Goldberg Variations | Var. 2     | 2      |
 +-------------------------+------------+--------*/
```

### Explicit and implicit `UNNEST`

Array unnesting can be either explicit or implicit. To learn more, see the following sections.

#### Explicit unnesting

The `UNNEST` keyword is required in explicit unnesting. For example:

```googlesql
WITH Coordinates AS (SELECT [1,2] AS position)
SELECT results FROM Coordinates, UNNEST(Coordinates.position) AS results;
```

This example and the following examples use the `array_path` called `Coordinates.position` to illustrate unnesting.

#### Implicit unnesting

The `UNNEST` keyword isn't used in implicit unnesting.

For example:

```googlesql
WITH Coordinates AS (SELECT [1,2] AS position)
SELECT results FROM Coordinates, Coordinates.position AS results;
```

##### Tables and implicit unnesting

When you use `array_path` with implicit `UNNEST` , `array_path` must be prepended with the table. For example:

```googlesql
WITH Coordinates AS (SELECT [1,2] AS position)
SELECT results FROM Coordinates, Coordinates.position AS results;
```

### `UNNEST` and `NULL` values

`UNNEST` treats `NULL` values as follows:

- `NULL` and empty arrays produce zero rows.
- An array containing `NULL` values produces rows containing `NULL` values.

## `TABLESAMPLE` operator

```
tablesample_clause:
  TABLESAMPLE sample_method (sample_size percent_or_rows )

sample_method:
  { BERNOULLI | RESERVOIR }

sample_size:
  numeric_value_expression

percent_or_rows:
  { PERCENT | ROWS }
```

**Description**

You can use the `TABLESAMPLE` operator to select a random sample of a dataset. This operator is useful when you're working with tables that have large amounts of data and you don't need precise answers.

- `sample_method` : When using the `TABLESAMPLE` operator, you must specify the sampling algorithm to use:
  - `BERNOULLI` : Each row is independently selected with the probability given in the `percent` clause. As a result, you get approximately `N * percent/100` rows.
  - `RESERVOIR` : Takes as parameter an actual sample size K (expressed as a number of rows). If the input is smaller than K, it outputs the entire input relation. If the input is larger than K, reservoir sampling outputs a sample of size exactly K, where any sample of size K is equally likely.
- `sample_size` : The size of the sample.
- `percent_or_rows` : The `TABLESAMPLE` operator requires that you choose either `ROWS` or `PERCENT` . If you choose `PERCENT` , the value must be between 0 and 100. If you choose `ROWS` , the value must be greater than or equal to 0.

**Examples**

The following examples illustrate the use of the `TABLESAMPLE` operator.

Select from a table using the `RESERVOIR` sampling method:

```googlesql
SELECT MessageId
FROM Messages TABLESAMPLE RESERVOIR (100 ROWS);
```

Select from a table using the `BERNOULLI` sampling method:

```googlesql
SELECT MessageId
FROM Messages TABLESAMPLE BERNOULLI (0.1 PERCENT);
```

Use `TABLESAMPLE` with a subquery:

```googlesql
SELECT Subject FROM
(SELECT MessageId, Subject FROM Messages WHERE ServerId="test")
TABLESAMPLE BERNOULLI(50 PERCENT)
WHERE MessageId > 3;
```

Use a `TABLESAMPLE` operation with a join to another table.

```googlesql
SELECT S.Subject
FROM
(SELECT MessageId, ThreadId FROM Messages WHERE ServerId="test") AS R
TABLESAMPLE RESERVOIR(5 ROWS),
Threads AS S
WHERE S.ServerId="test" AND R.ThreadId = S.ThreadId;
```

## `GRAPH_TABLE` operator

To learn more about this operator, see [`GRAPH_TABLE` operator](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/graph-sql-queries#graph_table_operator) in the Graph Query Language (GQL) reference guide.

## Join operation

```
join_operation:
  { cross_join_operation | condition_join_operation }

cross_join_operation:
  from_item cross_join_operator [ join_hint_expr ] from_item

condition_join_operation:
  from_item condition_join_operator [ join_hint_expr ] from_item join_condition

cross_join_operator:
  { CROSS JOIN | , }

condition_join_operator:
  {
    [INNER] [ join_method ] JOIN
    | FULL [OUTER] [ join_method ] JOIN
    | LEFT [OUTER] [ join_method ] JOIN
    | RIGHT [OUTER] [ join_method ] JOIN
  }

join_method:
  { HASH }

join_condition:
  { on_clause | using_clause }

on_clause:
  ON bool_expression

using_clause:
  USING ( column_list )
```

The `JOIN` operation combines two `from_item` s so that the `SELECT` clause can query them as one source. It pairs rows from both `from_item` s, and a join condition filters those pairs to determine which rows appear in the output. The [join condition](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#join_conditions) ( `ON` , `USING` , or none) also determines which columns the output includes and how you reference them.

### `[INNER] JOIN`

An `INNER JOIN` , or simply `JOIN` , effectively calculates the Cartesian product of the two `from_item` s and discards all rows that don't meet the join condition. *Effectively* means that it's possible to implement an `INNER JOIN` without actually calculating the Cartesian product.

```googlesql
FROM A INNER JOIN B ON A.w = B.y

/*
Table A       Table B       Result
+-------+     +-------+     +---------------+
| w | x |  *  | y | z |  =  | w | x | y | z |
+-------+     +-------+     +---------------+
| 1 | a |     | 2 | k |     | 2 | b | 2 | k |
| 2 | b |     | 3 | m |     | 3 | c | 3 | m |
| 3 | c |     | 3 | n |     | 3 | c | 3 | n |
| 3 | d |     | 4 | p |     | 3 | d | 3 | m |
+-------+     +-------+     | 3 | d | 3 | n |
                            +---------------+
*/
```

```googlesql
FROM A INNER JOIN B USING (x)

/*
Table A       Table B       Result
+-------+     +-------+     +-----------+
| x | y |  *  | x | z |  =  | x | y | z |
+-------+     +-------+     +-----------+
| 1 | a |     | 2 | k |     | 2 | b | k |
| 2 | b |     | 3 | m |     | 3 | c | m |
| 3 | c |     | 3 | n |     | 3 | c | n |
| 3 | d |     | 4 | p |     | 3 | d | m |
+-------+     +-------+     | 3 | d | n |
                            +-----------+
*/
```

**Example**

This query performs an `INNER JOIN` on the [`Roster`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#roster_table) and [`TeamMascot`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#teammascot_table) tables.

```googlesql
SELECT Roster.LastName, TeamMascot.Mascot
FROM Roster JOIN TeamMascot ON Roster.SchoolID = TeamMascot.SchoolID;

/*---------------------------+
 | LastName   | Mascot       |
 +---------------------------+
 | Adams      | Jaguars      |
 | Buchanan   | Lakers       |
 | Coolidge   | Lakers       |
 | Davis      | Knights      |
 +---------------------------*/
```

You can use a [correlated](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#correlated_join) `INNER JOIN` to flatten an array into a set of rows. To learn more, see [Convert elements in an array to rows in a table](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/arrays#flattening_arrays) .

### `CROSS JOIN`

`CROSS JOIN` returns the Cartesian product of the two `from_item` s. In other words, it combines each row from the first `from_item` with each row from the second `from_item` .

If the rows of the two `from_item` s are independent, then the result has *M \* N* rows, given *M* rows in one `from_item` and *N* in the other. Note that this still holds for the case when either `from_item` has zero rows.

In a `FROM` clause, a `CROSS JOIN` can be written like this:

```googlesql
FROM A CROSS JOIN B

/*
Table A       Table B       Result
+-------+     +-------+     +---------------+
| w | x |  *  | y | z |  =  | w | x | y | z |
+-------+     +-------+     +---------------+
| 1 | a |     | 2 | c |     | 1 | a | 2 | c |
| 2 | b |     | 3 | d |     | 1 | a | 3 | d |
+-------+     +-------+     | 2 | b | 2 | c |
                            | 2 | b | 3 | d |
                            +---------------+
*/
```

You can use a [correlated](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#correlated_join) cross join to convert or flatten an array into a set of rows, though the (equivalent) `INNER JOIN` is preferred over `CROSS JOIN` for this case. To learn more, see [Convert elements in an array to rows in a table](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/arrays#flattening_arrays) .

**Examples**

This query performs an `CROSS JOIN` on the [`Roster`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#roster_table) and [`TeamMascot`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#teammascot_table) tables.

```googlesql
SELECT Roster.LastName, TeamMascot.Mascot
FROM Roster CROSS JOIN TeamMascot;

/*---------------------------+
 | LastName   | Mascot       |
 +---------------------------+
 | Adams      | Jaguars      |
 | Adams      | Knights      |
 | Adams      | Lakers       |
 | Adams      | Mustangs     |
 | Buchanan   | Jaguars      |
 | Buchanan   | Knights      |
 | Buchanan   | Lakers       |
 | Buchanan   | Mustangs     |
 | ...                       |
 +---------------------------*/
```

### Comma cross join (,)

[`CROSS JOIN`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#cross_join) s can be written implicitly with a comma. This is called a comma cross join.

A comma cross join looks like this in a `FROM` clause:

```googlesql
FROM A, B

/*
Table A       Table B       Result
+-------+     +-------+     +---------------+
| w | x |  *  | y | z |  =  | w | x | y | z |
+-------+     +-------+     +---------------+
| 1 | a |     | 2 | c |     | 1 | a | 2 | c |
| 2 | b |     | 3 | d |     | 1 | a | 3 | d |
+-------+     +-------+     | 2 | b | 2 | c |
                            | 2 | b | 3 | d |
                            +---------------+
*/
```

You can't write comma cross joins inside parentheses. To learn more, see [Join operations in a sequence](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#sequences_of_joins) .

```googlesql
FROM (A, B)  // INVALID
```

You can use a [correlated](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#correlated_join) comma cross join to convert or flatten an array into a set of rows. To learn more, see [Convert elements in an array to rows in a table](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/arrays#flattening_arrays) .

**Examples**

This query performs a comma cross join on the [`Roster`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#roster_table) and [`TeamMascot`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#teammascot_table) tables.

```googlesql
SELECT Roster.LastName, TeamMascot.Mascot
FROM Roster, TeamMascot;

/*---------------------------+
 | LastName   | Mascot       |
 +---------------------------+
 | Adams      | Jaguars      |
 | Adams      | Knights      |
 | Adams      | Lakers       |
 | Adams      | Mustangs     |
 | Buchanan   | Jaguars      |
 | Buchanan   | Knights      |
 | Buchanan   | Lakers       |
 | Buchanan   | Mustangs     |
 | ...                       |
 +---------------------------*/
```

### `FULL [OUTER] JOIN`

A `FULL OUTER JOIN` (or simply `FULL JOIN` ) returns all fields for all matching rows in both `from_items` that meet the join condition. If a given row from one `from_item` doesn't join to any row in the other `from_item` , the row returns with `NULL` values for all columns from the other `from_item` .

```googlesql
FROM A FULL OUTER JOIN B ON A.w = B.y

/*
Table A       Table B       Result
+-------+     +-------+     +---------------------------+
| w | x |  *  | y | z |  =  | w    | x    | y    | z    |
+-------+     +-------+     +---------------------------+
| 1 | a |     | 2 | k |     | 1    | a    | NULL | NULL |
| 2 | b |     | 3 | m |     | 2    | b    | 2    | k    |
| 3 | c |     | 3 | n |     | 3    | c    | 3    | m    |
| 3 | d |     | 4 | p |     | 3    | c    | 3    | n    |
+-------+     +-------+     | 3    | d    | 3    | m    |
                            | 3    | d    | 3    | n    |
                            | NULL | NULL | 4    | p    |
                            +---------------------------+
*/
```

```googlesql
FROM A FULL OUTER JOIN B USING (x)

/*
Table A       Table B       Result
+-------+     +-------+     +--------------------+
| x | y |  *  | x | z |  =  | x    | y    | z    |
+-------+     +-------+     +--------------------+
| 1 | a |     | 2 | k |     | 1    | a    | NULL |
| 2 | b |     | 3 | m |     | 2    | b    | k    |
| 3 | c |     | 3 | n |     | 3    | c    | m    |
| 3 | d |     | 4 | p |     | 3    | c    | n    |
+-------+     +-------+     | 3    | d    | m    |
                            | 3    | d    | n    |
                            | 4    | NULL | p    |
                            +--------------------+
*/
```

**Example**

This query performs a `FULL JOIN` on the [`Roster`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#roster_table) and [`TeamMascot`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#teammascot_table) tables.

```googlesql
SELECT Roster.LastName, TeamMascot.Mascot
FROM Roster FULL JOIN TeamMascot ON Roster.SchoolID = TeamMascot.SchoolID;

/*---------------------------+
 | LastName   | Mascot       |
 +---------------------------+
 | Adams      | Jaguars      |
 | Buchanan   | Lakers       |
 | Coolidge   | Lakers       |
 | Davis      | Knights      |
 | Eisenhower | NULL         |
 | NULL       | Mustangs     |
 +---------------------------*/
```

### `LEFT [OUTER] JOIN`

The result of a `LEFT OUTER JOIN` (or simply `LEFT JOIN` ) for two `from_item` s always retains all rows of the left `from_item` in the `JOIN` operation, even if no rows in the right `from_item` satisfy the join predicate.

All rows from the *left* `from_item` are retained; if a given row from the left `from_item` doesn't join to any row in the *right* `from_item` , the row will return with `NULL` values for all columns exclusively from the right `from_item` . Rows from the right `from_item` that don't join to any row in the left `from_item` are discarded.

```googlesql
FROM A LEFT OUTER JOIN B ON A.w = B.y

/*
Table A       Table B       Result
+-------+     +-------+     +---------------------------+
| w | x |  *  | y | z |  =  | w    | x    | y    | z    |
+-------+     +-------+     +---------------------------+
| 1 | a |     | 2 | k |     | 1    | a    | NULL | NULL |
| 2 | b |     | 3 | m |     | 2    | b    | 2    | k    |
| 3 | c |     | 3 | n |     | 3    | c    | 3    | m    |
| 3 | d |     | 4 | p |     | 3    | c    | 3    | n    |
+-------+     +-------+     | 3    | d    | 3    | m    |
                            | 3    | d    | 3    | n    |
                            +---------------------------+
*/
```

```googlesql
FROM A LEFT OUTER JOIN B USING (x)

/*
Table A       Table B       Result
+-------+     +-------+     +--------------------+
| x | y |  *  | x | z |  =  | x    | y    | z    |
+-------+     +-------+     +--------------------+
| 1 | a |     | 2 | k |     | 1    | a    | NULL |
| 2 | b |     | 3 | m |     | 2    | b    | k    |
| 3 | c |     | 3 | n |     | 3    | c    | m    |
| 3 | d |     | 4 | p |     | 3    | c    | n    |
+-------+     +-------+     | 3    | d    | m    |
                            | 3    | d    | n    |
                            +--------------------+
*/
```

**Example**

This query performs a `LEFT JOIN` on the [`Roster`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#roster_table) and [`TeamMascot`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#teammascot_table) tables.

```googlesql
SELECT Roster.LastName, TeamMascot.Mascot
FROM Roster LEFT JOIN TeamMascot ON Roster.SchoolID = TeamMascot.SchoolID;

/*---------------------------+
 | LastName   | Mascot       |
 +---------------------------+
 | Adams      | Jaguars      |
 | Buchanan   | Lakers       |
 | Coolidge   | Lakers       |
 | Davis      | Knights      |
 | Eisenhower | NULL         |
 +---------------------------*/
```

### `RIGHT [OUTER] JOIN`

The result of a `RIGHT OUTER JOIN` (or simply `RIGHT JOIN` ) for two `from_item` s always retains all rows of the right `from_item` in the `JOIN` operation, even if no rows in the left `from_item` satisfy the join predicate.

All rows from the *right* `from_item` are returned; if a given row from the right `from_item` doesn't join to any row in the *left* `from_item` , the row will return with `NULL` values for all columns exclusively from the left `from_item` . Rows from the left `from_item` that don't join to any row in the right `from_item` are discarded.

```googlesql
FROM A RIGHT OUTER JOIN B ON A.w = B.y

/*
Table A       Table B       Result
+-------+     +-------+     +---------------------------+
| w | x |  *  | y | z |  =  | w    | x    | y    | z    |
+-------+     +-------+     +---------------------------+
| 1 | a |     | 2 | k |     | 2    | b    | 2    | k    |
| 2 | b |     | 3 | m |     | 3    | c    | 3    | m    |
| 3 | c |     | 3 | n |     | 3    | c    | 3    | n    |
| 3 | d |     | 4 | p |     | 3    | d    | 3    | m    |
+-------+     +-------+     | 3    | d    | 3    | n    |
                            | NULL | NULL | 4    | p    |
                            +---------------------------+
*/
```

```googlesql
FROM A RIGHT OUTER JOIN B USING (x)

/*
Table A       Table B       Result
+-------+     +-------+     +--------------------+
| x | y |  *  | x | z |  =  | x    | y    | z    |
+-------+     +-------+     +--------------------+
| 1 | a |     | 2 | k |     | 2    | b    | k    |
| 2 | b |     | 3 | m |     | 3    | c    | m    |
| 3 | c |     | 3 | n |     | 3    | c    | n    |
| 3 | d |     | 4 | p |     | 3    | d    | m    |
+-------+     +-------+     | 3    | d    | n    |
                            | 4    | NULL | p    |
                            +--------------------+
*/
```

**Example**

This query performs a `RIGHT JOIN` on the [`Roster`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#roster_table) and [`TeamMascot`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#teammascot_table) tables.

```googlesql
SELECT Roster.LastName, TeamMascot.Mascot
FROM Roster RIGHT JOIN TeamMascot ON Roster.SchoolID = TeamMascot.SchoolID;

/*---------------------------+
 | LastName   | Mascot       |
 +---------------------------+
 | Adams      | Jaguars      |
 | Buchanan   | Lakers       |
 | Coolidge   | Lakers       |
 | Davis      | Knights      |
 | NULL       | Mustangs     |
 +---------------------------*/
```

### Join conditions

A [join operation](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#join_types) pairs rows from two `from_item` s, and a join condition filters those pairs to determine which rows appear in the output.

The types of join conditions are the [`ON` clause](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#on_clause) and the [`USING` clause](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#using_clause) . Your choice of join condition also determines the output columns. Joins with an `ON` clause or no join condition output every column from both inputs separately, whereas joins with a `USING` clause combine each listed column into a single output column.

When you use the `JOIN` keyword, you typically need an `ON` or `USING` clause to specify the join condition. An exception is the [`CROSS JOIN` operator](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#cross_join) , which doesn't support an `ON` or `USING` clause.

#### `ON` clause

```googlesql
ON bool_expression
```

**Description**

The `ON` clause determines which rows from a join operation appear in the output. Given a row from the Cartesian product of two `from_item` s, if `bool_expression` evaluates to `TRUE` , the join includes that row in the output.

Definitions:

- `bool_expression` : The boolean expression that specifies the condition for the join. This is frequently a [comparison operation](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/operators#comparison_operators) or logical combination of comparison operators.

Details:

A join without a `USING` clause, such as a join with an `ON` clause or a [`CROSS JOIN`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#cross_join) , produces one output column for each column in each input table.

A `NULL` join condition evaluation is equivalent to a `FALSE` evaluation.

When you use a column-order-sensitive operation, such as `UNION` or [`SELECT *`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#select_star) , with a join that doesn't have a `USING` clause, the resulting table contains all columns from the left input in order, followed by all columns from the right input in order.

If both inputs contain a column with the same name:

- Each column keeps its original name in the join output, so `SELECT *` includes both. Duplicate column names in a `SELECT` list aren't inherently a syntax error, as described in [duplicate aliases](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#duplicate_aliases) .
- Referencing that column name without qualification produces an [ambiguous alias](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#ambiguous_aliases) error. To reference either column explicitly, qualify it with a [range variable](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#range_variables) , such as a table name or alias (for example, `A.x` or `B.x` ), assuming each input's column names are unique.

**Examples**

The following examples show how to use the `ON` clause:

```googlesql
WITH
  A AS ( SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 3),
  B AS ( SELECT 2 as x UNION ALL SELECT 3 UNION ALL SELECT 4)
SELECT * FROM A INNER JOIN B ON A.x = B.x;

WITH
  A AS ( SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 3),
  B AS ( SELECT 2 as x UNION ALL SELECT 3 UNION ALL SELECT 4)
SELECT A.x, B.x FROM A INNER JOIN B ON A.x = B.x;

/*
Table A   Table B   Result (A.x, B.x)
+---+     +---+     +-------+
| x |  *  | x |  =  | x | x |
+---+     +---+     +-------+
| 1 |     | 2 |     | 2 | 2 |
| 2 |     | 3 |     | 3 | 3 |
| 3 |     | 4 |     +-------+
+---+     +---+
*/
```

```googlesql
WITH
  A AS ( SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT NULL),
  B AS ( SELECT 2 as x UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5)
SELECT * FROM A LEFT OUTER JOIN B ON A.x = B.x;

WITH
  A AS ( SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT NULL),
  B AS ( SELECT 2 as x UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5)
SELECT A.x, B.x FROM A LEFT OUTER JOIN B ON A.x = B.x;

/*
Table A    Table B   Result
+------+   +---+     +-------------+
| x    | * | x |  =  | x    | x    |
+------+   +---+     +-------------+
| 1    |   | 2 |     | 1    | NULL |
| 2    |   | 3 |     | 2    | 2    |
| 3    |   | 4 |     | 3    | 3    |
| NULL |   | 5 |     | NULL | NULL |
+------+   +---+     +-------------+
*/
```

```googlesql
WITH
  A AS ( SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT NULL),
  B AS ( SELECT 2 as x UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5)
SELECT * FROM A FULL OUTER JOIN B ON A.x = B.x;

WITH
  A AS ( SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT NULL),
  B AS ( SELECT 2 as x UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5)
SELECT A.x, B.x FROM A FULL OUTER JOIN B ON A.x = B.x;

/*
Table A    Table B   Result
+------+   +---+     +-------------+
| x    | * | x |  =  | x    | x    |
+------+   +---+     +-------------+
| 1    |   | 2 |     | 1    | NULL |
| 2    |   | 3 |     | 2    | 2    |
| 3    |   | 4 |     | 3    | 3    |
| NULL |   | 5 |     | NULL | NULL |
+------+   +---+     | NULL | 4    |
                     | NULL | 5    |
                     +-------------+
*/
```

#### `USING` clause

```googlesql
USING ( column_name_list )

column_name_list:
    column_name[, ...]
```

**Description**

The `USING` clause determines which rows from a join operation appear in the output. The `USING` clause performs an [equality comparison operation](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/operators#comparison_operators) on the columns named in `column_name_list` . Each column name in `column_name_list` must appear in both input tables. Given a row from the Cartesian product of two `from_item` s, if the equality comparisons all evaluate to `TRUE` , the join includes that row in the output.

Definitions:

- `column_name_list` : A list of columns to include in the join condition.
- `column_name` : The column that exists in both of the tables that you are joining.

Details:

A `NULL` join condition evaluation is equivalent to a `FALSE` evaluation.

A join with a `USING` clause generates a single combined output column for each unique column name in `column_name_list` instead of producing separate output columns from both inputs. When you use a column-order-sensitive operation, such as `UNION` or [`SELECT *`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#select_star) , with a `USING` join condition, the resulting table contains columns in the following order:

- One combined output column for each unique column from `column_name_list` , in the order it first appears in the `USING` clause.
- All other columns of the left input in the order they appear in the input.
- All other columns of the right input in the order they appear in the input.

Each combined output column keeps the same name as its corresponding column in `column_name_list` :

- An `INNER JOIN` or `LEFT OUTER JOIN` populates the column from the left input and keeps the left column's data type.
- A `RIGHT OUTER JOIN` populates the column from the right input and keeps the right column's data type.
- A `FULL OUTER JOIN` populates the column by [coalescing](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/conditional_expressions#coalesce) values from the left and right inputs in that order, using their common supertype.

Although `USING` excludes the original left and right input columns named in `column_name_list` from `SELECT *` , both unqualified and qualified references still work in clauses such as `SELECT` , `WHERE` , `GROUP BY` , and `ORDER BY` :

- An unqualified reference to a column in `column_name_list` resolves unambiguously to the combined output column, not to either original input column.
- A qualified reference using a [range variable](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#range_variables) , such as a table name or alias (for example, `A.x` or `B.x` ), resolves to the original column from that input table. Referencing a qualified input column is primarily useful in outer joins when you need to check for `NULL` values from unmatched rows in the left or right input.

In a `SELECT` list, a [qualified wildcard](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#select_expression_star) (for example, `A.*` or `B.*` ) includes all original columns from that input.

Columns that aren't in `column_name_list` follow the same rules as [joins without a `USING` clause](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#on_clause) . If both inputs contain a column with the same name outside `column_name_list` , `SELECT *` outputs both columns with that name, and an unqualified reference produces an [ambiguous alias](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#ambiguous_aliases) error. To reference either column explicitly, qualify it with a [range variable](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#range_variables) , such as a table name or alias (for example, `A.y` or `B.y` ), assuming each input's column names are unique.

A column name inside the `USING` clause can't be qualified by a table name.

**Examples**

The following example shows how to use the `USING` clause with one column name in the column name list:

```googlesql
WITH
  A AS ( SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 9 UNION ALL SELECT NULL),
  B AS ( SELECT 2 as x UNION ALL SELECT 9 UNION ALL SELECT 9 UNION ALL SELECT 5)
SELECT * FROM A INNER JOIN B USING (x);

/*
Table A    Table B   Result
+------+   +---+     +---+
| x    | * | x |  =  | x |
+------+   +---+     +---+
| 1    |   | 2 |     | 2 |
| 2    |   | 9 |     | 9 |
| 9    |   | 9 |     | 9 |
| NULL |   | 5 |     +---+
+------+   +---+
*/
```

The following example shows how to use the `USING` clause with multiple column names in the column name list:

```googlesql
WITH
  A AS (
    SELECT 1 as x, 15 as y UNION ALL
    SELECT 2, 10 UNION ALL
    SELECT 9, 16 UNION ALL
    SELECT NULL, 12),
  B AS (
    SELECT 2 as x, 10 as y UNION ALL
    SELECT 9, 17 UNION ALL
    SELECT 9, 16 UNION ALL
    SELECT 5, 15)
SELECT * FROM A INNER JOIN B USING (x, y);

/*
Table A         Table B        Result
+-----------+   +---------+     +---------+
| x    | y  | * | x  | y  |  =  | x  | y  |
+-----------+   +---------+     +---------+
| 1    | 15 |   | 2  | 10 |     | 2  | 10 |
| 2    | 10 |   | 9  | 17 |     | 9  | 16 |
| 9    | 16 |   | 9  | 16 |     +---------+
| NULL | 12 |   | 5  | 15 |
+-----------+   +---------+
*/
```

The following examples show additional ways in which to use the `USING` clause with one column name in the column name list:

```googlesql
WITH
  A AS ( SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 9 UNION ALL SELECT NULL),
  B AS ( SELECT 2 as x UNION ALL SELECT 9 UNION ALL SELECT 9 UNION ALL SELECT 5)
SELECT x, A.x, B.x FROM A INNER JOIN B USING (x)

/*
Table A    Table B   Result
+------+   +---+     +--------------------+
| x    | * | x |  =  | x    | A.x  | B.x  |
+------+   +---+     +--------------------+
| 1    |   | 2 |     | 2    | 2    | 2    |
| 2    |   | 9 |     | 9    | 9    | 9    |
| 9    |   | 9 |     | 9    | 9    | 9    |
| NULL |   | 5 |     +--------------------+
+------+   +---+
*/
```

```googlesql
WITH
  A AS ( SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 9 UNION ALL SELECT NULL),
  B AS ( SELECT 2 as x UNION ALL SELECT 9 UNION ALL SELECT 9 UNION ALL SELECT 5)
SELECT x, A.x, B.x FROM A LEFT OUTER JOIN B USING (x)

/*
Table A    Table B   Result
+------+   +---+     +--------------------+
| x    | * | x |  =  | x    | A.x  | B.x  |
+------+   +---+     +--------------------+
| 1    |   | 2 |     | 1    | 1    | NULL |
| 2    |   | 9 |     | 2    | 2    | 2    |
| 9    |   | 9 |     | 9    | 9    | 9    |
| NULL |   | 5 |     | 9    | 9    | 9    |
+------+   +---+     | NULL | NULL | NULL |
                     +--------------------+
*/
```

```googlesql
WITH
  A AS ( SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 2 UNION ALL SELECT NULL),
  B AS ( SELECT 2 as x UNION ALL SELECT 9 UNION ALL SELECT 9 UNION ALL SELECT 5)
SELECT x, A.x, B.x FROM A RIGHT OUTER JOIN B USING (x)

/*
Table A    Table B   Result
+------+   +---+     +--------------------+
| x    | * | x |  =  | x    | A.x  | B.x  |
+------+   +---+     +--------------------+
| 1    |   | 2 |     | 2    | 2    | 2    |
| 2    |   | 9 |     | 2    | 2    | 2    |
| 2    |   | 9 |     | 9    | NULL | 9    |
| NULL |   | 5 |     | 9    | NULL | 9    |
+------+   +---+     | 5    | NULL | 5    |
                     +--------------------+
*/
```

```googlesql
WITH
  A AS ( SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 2 UNION ALL SELECT NULL),
  B AS ( SELECT 2 as x UNION ALL SELECT 9 UNION ALL SELECT 9 UNION ALL SELECT 5)
SELECT x, A.x, B.x FROM A FULL OUTER JOIN B USING (x);

/*
Table A    Table B   Result
+------+   +---+     +--------------------+
| x    | * | x |  =  | x    | A.x  | B.x  |
+------+   +---+     +--------------------+
| 1    |   | 2 |     | 1    | 1    | NULL |
| 2    |   | 9 |     | 2    | 2    | 2    |
| 2    |   | 9 |     | 2    | 2    | 2    |
| NULL |   | 5 |     | NULL | NULL | NULL |
+------+   +---+     | 9    | NULL | 9    |
                     | 9    | NULL | 9    |
                     | 5    | NULL | 5    |
                     +--------------------+
*/
```

The following example shows how to use the `USING` clause with only some column names in the column name list.

```googlesql
WITH
  A AS (
    SELECT 1 as x, 15 as y UNION ALL
    SELECT 2, 10 UNION ALL
    SELECT 9, 16 UNION ALL
    SELECT NULL, 12),
  B AS (
    SELECT 2 as x, 10 as y UNION ALL
    SELECT 9, 17 UNION ALL
    SELECT 9, 16 UNION ALL
    SELECT 5, 15)
SELECT * FROM A INNER JOIN B USING (x);

/*
Table A         Table B         Result (x, A.y, B.y)
+-----------+   +---------+     +-------------+
| x    | y  | * | x  | y  |  =  | x | y  | y  |
+-----------+   +---------+     +-------------+
| 1    | 15 |   | 2  | 10 |     | 2 | 10 | 10 |
| 2    | 10 |   | 9  | 17 |     | 9 | 16 | 17 |
| 9    | 16 |   | 9  | 16 |     | 9 | 16 | 16 |
| NULL | 12 |   | 5  | 15 |     +-------------+
+-----------+   +---------+
*/
```

The following query performs an `INNER JOIN` on the [`Roster`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#roster_table) and [`TeamMascot`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#teammascot_table) table. The query returns the rows from `Roster` and `TeamMascot` where `Roster.SchoolID` is the same as `TeamMascot.SchoolID` . The results include a single `SchoolID` column.

```googlesql
SELECT * FROM Roster INNER JOIN TeamMascot USING (SchoolID);

/*----------------------------------------+
 | SchoolID   | LastName   | Mascot       |
 +----------------------------------------+
 | 50         | Adams      | Jaguars      |
 | 52         | Buchanan   | Lakers       |
 | 52         | Coolidge   | Lakers       |
 | 51         | Davis      | Knights      |
 +----------------------------------------*/
```

#### `ON` and `USING` equivalency

The [`ON`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#on_clause) and [`USING`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#using_clause) join conditions aren't equivalent, but they share some rules and sometimes they can produce similar results.

In the following examples, observe which rows and columns inner and outer joins return, and how each join condition handles `NULL` values. In particular, `ON` outputs every column from both inputs separately, whereas `USING` combines each listed column into a single output column.

```googlesql
WITH
  A AS (SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 3),
  B AS (SELECT 2 as x UNION ALL SELECT 3 UNION ALL SELECT 4)
SELECT * FROM A INNER JOIN B ON A.x = B.x;

WITH
  A AS (SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 3),
  B AS (SELECT 2 as x UNION ALL SELECT 3 UNION ALL SELECT 4)
SELECT * FROM A INNER JOIN B USING (x);

/*
Table A   Table B   Result ON     Result USING
+---+     +---+     +-------+     +---+
| x |  *  | x |  =  | x | x |     | x |
+---+     +---+     +-------+     +---+
| 1 |     | 2 |     | 2 | 2 |     | 2 |
| 2 |     | 3 |     | 3 | 3 |     | 3 |
| 3 |     | 4 |     +-------+     +---+
+---+     +---+
*/
```

```googlesql
WITH
  A AS (SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT NULL),
  B AS (SELECT 2 as x UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5)
SELECT * FROM A LEFT OUTER JOIN B ON A.x = B.x;

WITH
  A AS (SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT NULL),
  B AS (SELECT 2 as x UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5)
SELECT * FROM A LEFT OUTER JOIN B USING (x);

/*
Table A    Table B   Result ON           Result USING
+------+   +---+     +-------------+     +------+
| x    | * | x |  =  | x    | x    |     | x    |
+------+   +---+     +-------------+     +------+
| 1    |   | 2 |     | 1    | NULL |     | 1    |
| 2    |   | 3 |     | 2    | 2    |     | 2    |
| 3    |   | 4 |     | 3    | 3    |     | 3    |
| NULL |   | 5 |     | NULL | NULL |     | NULL |
+------+   +---+     +-------------+     +------+
*/
```

```googlesql
WITH
  A AS (SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 3),
  B AS (SELECT 2 as x UNION ALL SELECT 3 UNION ALL SELECT 4)
SELECT * FROM A FULL OUTER JOIN B ON A.x = B.x;

WITH
  A AS (SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 3),
  B AS (SELECT 2 as x UNION ALL SELECT 3 UNION ALL SELECT 4)
SELECT * FROM A FULL OUTER JOIN B USING (x);

/*
Table A   Table B   Result ON           Result USING
+---+     +---+     +-------------+     +---+
| x |  *  | x |  =  | x    | x    |     | x |
+---+     +---+     +-------------+     +---+
| 1 |     | 2 |     | 1    | NULL |     | 1 |
| 2 |     | 3 |     | 2    | 2    |     | 2 |
| 3 |     | 4 |     | 3    | 3    |     | 3 |
+---+     +---+     | NULL | 4    |     | 4 |
                    +-------------+     +---+
*/
```

Although `ON` and `USING` aren't equivalent, they can return the same results in some situations if you specify the columns you want to return.

In the following examples, observe what is returned when a specific row is produced for inner and outer joins. Also, look at how each join condition handles `NULL` values.

```googlesql
WITH
  A AS (SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT NULL),
  B AS (SELECT 2 as x UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5)
SELECT A.x FROM A INNER JOIN B ON A.x = B.x;

WITH
  A AS (SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT NULL),
  B AS (SELECT 2 as x UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5)
SELECT x FROM A INNER JOIN B USING (x);

/*
Table A    Table B   Result ON     Result USING
+------+   +---+     +---+         +---+
| x    | * | x |  =  | x |         | x |
+------+   +---+     +---+         +---+
| 1    |   | 2 |     | 2 |         | 2 |
| 2    |   | 3 |     | 3 |         | 3 |
| 3    |   | 4 |     +---+         +---+
| NULL |   | 5 |
+------+   +---+
*/
```

```googlesql
WITH
  A AS (SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT NULL),
  B AS (SELECT 2 as x UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5)
SELECT A.x FROM A LEFT OUTER JOIN B ON A.x = B.x;

WITH
  A AS (SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT NULL),
  B AS (SELECT 2 as x UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5)
SELECT x FROM A LEFT OUTER JOIN B USING (x);

/*
Table A    Table B   Result ON    Result USING
+------+   +---+     +------+     +------+
| x    | * | x |  =  | x    |     | x    |
+------+   +---+     +------+     +------+
| 1    |   | 2 |     | 1    |     | 1    |
| 2    |   | 3 |     | 2    |     | 2    |
| 3    |   | 4 |     | 3    |     | 3    |
| NULL |   | 5 |     | NULL |     | NULL |
+------+   +---+     +------+     +------+
*/
```

```googlesql
WITH
  A AS (SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT NULL),
  B AS (SELECT 2 as x UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5)
SELECT A.x FROM A FULL OUTER JOIN B ON A.x = B.x;

WITH
  A AS (SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT NULL),
  B AS (SELECT 2 as x UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5)
SELECT x FROM A FULL OUTER JOIN B USING (x);

/*
Table A    Table B   Result ON    Result USING
+------+   +---+     +------+     +------+
| x    | * | x |  =  | x    |     | x    |
+------+   +---+     +------+     +------+
| 1    |   | 2 |     | 1    |     | 1    |
| 2    |   | 3 |     | 2    |     | 2    |
| 3    |   | 4 |     | 3    |     | 3    |
| NULL |   | 5 |     | NULL |     | NULL |
+------+   +---+     | NULL |     | 4    |
                     | NULL |     | 5    |
                     +------+     +------+
*/
```

```googlesql
WITH
  A AS (SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT NULL),
  B AS (SELECT 2 as x UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5)
SELECT B.x FROM A FULL OUTER JOIN B ON A.x = B.x;

WITH
  A AS (SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT NULL),
  B AS (SELECT 2 as x UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5)
SELECT x FROM A FULL OUTER JOIN B USING (x);

/*
Table A    Table B   Result ON    Result USING
+------+   +---+     +------+     +------+
| x    | * | x |  =  | x    |     | x    |
+------+   +---+     +------+     +------+
| 1    |   | 2 |     | 2    |     | 1    |
| 2    |   | 3 |     | 3    |     | 2    |
| 3    |   | 4 |     | NULL |     | 3    |
| NULL |   | 5 |     | NULL |     | NULL |
+------+   +---+     | 4    |     | 4    |
                     | 5    |     | 5    |
                     +------+     +------+
*/
```

In the following example, observe what is returned when `COALESCE` is used with the `ON` clause. It provides the same results as a query with the `USING` clause.

```googlesql
WITH
  A AS (SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT NULL),
  B AS (SELECT 2 as x UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5)
SELECT COALESCE(A.x, B.x) FROM A FULL OUTER JOIN B ON A.x = B.x;

WITH
  A AS (SELECT 1 as x UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT NULL),
  B AS (SELECT 2 as x UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5)
SELECT x FROM A FULL OUTER JOIN B USING (x);

/*
Table A    Table B   Result ON    Result USING
+------+   +---+     +------+     +------+
| x    | * | x |  =  | x    |     | x    |
+------+   +---+     +------+     +------+
| 1    |   | 2 |     | 1    |     | 1    |
| 2    |   | 3 |     | 2    |     | 2    |
| 3    |   | 4 |     | 3    |     | 3    |
| NULL |   | 5 |     | NULL |     | NULL |
+------+   +---+     | 4    |     | 4    |
                     | 5    |     | 5    |
                     +------+     +------+
*/
```

### Join operations in a sequence

The `FROM` clause can contain multiple `JOIN` operations in a sequence. `JOIN` s are bound from left to right. For example:

```googlesql
FROM A JOIN B USING (x) JOIN C USING (x)

-- A JOIN B USING (x)        = result_1
-- result_1 JOIN C USING (x) = result_2
-- result_2                  = return value
```

You can also insert parentheses to group `JOIN` s:

```googlesql
FROM ( (A JOIN B USING (x)) JOIN C USING (x) )

-- A JOIN B USING (x)        = result_1
-- result_1 JOIN C USING (x) = result_2
-- result_2                  = return value
```

With parentheses, you can group `JOIN` s so that they are bound in a different order:

```googlesql
FROM ( A JOIN (B JOIN C USING (x)) USING (x) )

-- B JOIN C USING (x)       = result_1
-- A JOIN result_1          = result_2
-- result_2                 = return value
```

When comma cross joins are present in a query with a sequence of JOINs, they group from left to right like other `JOIN` types:

```googlesql
FROM A JOIN B USING (x) JOIN C USING (x), D

-- A JOIN B USING (x)        = result_1
-- result_1 JOIN C USING (x) = result_2
-- result_2 CROSS JOIN D     = return value
```

There can't be a `RIGHT JOIN` or `FULL JOIN` after a comma cross join unless it's parenthesized:

```googlesql
FROM A, B RIGHT JOIN C ON TRUE // INVALID
```

```googlesql
FROM A, B FULL JOIN C ON TRUE  // INVALID
```

```googlesql
FROM A, B JOIN C ON TRUE       // VALID
```

```googlesql
FROM A, (B RIGHT JOIN C ON TRUE) // VALID
```

```googlesql
FROM A, (B FULL JOIN C ON TRUE)  // VALID
```

### Correlated join operation

A join operation is *correlated* when the right `from_item` contains a reference to at least one range variable or column name introduced by the left `from_item` .

In a correlated join operation, rows from the right `from_item` are determined by a row from the left `from_item` . Consequently, `RIGHT OUTER` and `FULL OUTER` joins can't be correlated because right `from_item` rows can't be determined in the case when there is no row from the left `from_item` .

All correlated join operations must reference an array in the right `from_item` .

This is a conceptual example of a correlated join operation that includes a [correlated subquery](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/subqueries#correlated_subquery_concepts) :

```googlesql
FROM A JOIN UNNEST(ARRAY(SELECT AS STRUCT * FROM B WHERE A.ID = B.ID)) AS C
```

- Left `from_item` : `A`
- Right `from_item` : `UNNEST(...) AS C`
- A correlated subquery: `(SELECT AS STRUCT * FROM B WHERE A.ID = B.ID)`

This is another conceptual example of a correlated join operation. `array_of_IDs` is part of the left `from_item` but is referenced in the right `from_item` .

```googlesql
FROM A JOIN UNNEST(A.array_of_IDs) AS C
```

The [`UNNEST` operator](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#unnest_operator) can be explicit or implicit. These are both allowed:

```googlesql
FROM A JOIN UNNEST(A.array_of_IDs) AS IDs
```

```googlesql
FROM A JOIN A.array_of_IDs AS IDs
```

In a correlated join operation, the right `from_item` is re-evaluated against each distinct row from the left `from_item` . In the following conceptual example, the correlated join operation first evaluates `A` and `B` , then `A` and `C` :

```googlesql
FROM
  A
  JOIN
  UNNEST(ARRAY(SELECT AS STRUCT * FROM B WHERE A.ID = B.ID)) AS C
  ON A.Name = C.Name
```

**Caveats**

- In a correlated `LEFT JOIN` , when the input table on the right side is empty for some row from the left side, it's as if no rows from the right side satisfied the join condition in a regular `LEFT JOIN` . When there are no joining rows, a row with `NULL` values for all columns on the right side is generated to join with the row from the left side.
- In a correlated `CROSS JOIN` , when the input table on the right side is empty for some row from the left side, it's as if no rows from the right side satisfied the join condition in a regular correlated `INNER JOIN` . This means that the row is dropped from the results.

**Examples**

This is an example of a correlated join, using the [Roster](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#roster_table) and [PlayerStats](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#playerstats_table) tables:

```googlesql
SELECT *
FROM
  Roster
JOIN
  UNNEST(
    ARRAY(
      SELECT AS STRUCT *
      FROM PlayerStats
      WHERE PlayerStats.OpponentID = Roster.SchoolID
    )) AS PlayerMatches
  ON PlayerMatches.LastName = 'Buchanan'

/*------------+----------+----------+------------+--------------+
 | LastName   | SchoolID | LastName | OpponentID | PointsScored |
 +------------+----------+----------+------------+--------------+
 | Adams      | 50       | Buchanan | 50         | 13           |
 | Eisenhower | 77       | Buchanan | 77         | 0            |
 +------------+----------+----------+------------+--------------*/
```

A common pattern for a correlated `LEFT JOIN` is to have an `UNNEST` operation on the right side that references an array from some column introduced by input on the left side. For rows where that array is empty or `NULL` , the `UNNEST` operation produces no rows on the right input. In that case, a row with a `NULL` entry in each column of the right input is created to join with the row from the left input. For example:

```googlesql
SELECT A.name, item, ARRAY_LENGTH(A.items) item_count_for_name
FROM
  UNNEST(
    [
      STRUCT(
        'first' AS name,
        [1, 2, 3, 4] AS items),
      STRUCT(
        'second' AS name,
        [] AS items)]) AS A
LEFT JOIN
  A.items AS item;

/*--------+------+---------------------+
 | name   | item | item_count_for_name |
 +--------+------+---------------------+
 | first  | 1    | 4                   |
 | first  | 2    | 4                   |
 | first  | 3    | 4                   |
 | first  | 4    | 4                   |
 | second | NULL | 0                   |
 +--------+------+---------------------*/
```

In the case of a correlated `INNER JOIN` or `CROSS JOIN` , when the input on the right side is empty for some row from the left side, the final row is dropped from the results. For example:

```googlesql
SELECT A.name, item
FROM
  UNNEST(
    [
      STRUCT(
        'first' AS name,
        [1, 2, 3, 4] AS items),
      STRUCT(
        'second' AS name,
        [] AS items)]) AS A
INNER JOIN
  A.items AS item;

/*-------+------+
 | name  | item |
 +-------+------+
 | first | 1    |
 | first | 2    |
 | first | 3    |
 | first | 4    |
 +-------+------*/
```

## `WHERE` clause

```
WHERE bool_expression
```

The `WHERE` clause filters the results of the `FROM` clause.

Only rows whose `bool_expression` evaluates to `TRUE` are included. Rows whose `bool_expression` evaluates to `NULL` or `FALSE` are discarded.

The evaluation of a query with a `WHERE` clause is typically completed in this order:

- `FROM`
- `WHERE`
- `GROUP BY` and aggregation
- `HAVING`
- `DISTINCT`
- `ORDER BY`
- `LIMIT`

Evaluation order doesn't always match syntax order.

The `WHERE` clause only references columns available via the `FROM` clause; it can't reference `SELECT` list aliases.

**Examples**

This query returns all rows from the [`Roster`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#roster_table) table where the `SchoolID` column has the value `52` :

```googlesql
SELECT * FROM Roster
WHERE SchoolID = 52;
```

The `bool_expression` can contain multiple sub-conditions:

```googlesql
SELECT * FROM Roster
WHERE STARTS_WITH(LastName, "Mc") OR STARTS_WITH(LastName, "Mac");
```

Expressions in an `INNER JOIN` have an equivalent expression in the `WHERE` clause. For example, a query using `INNER` `JOIN` and `ON` has an equivalent expression using `CROSS JOIN` and `WHERE` . For example, the following two queries are equivalent:

```googlesql
SELECT Roster.LastName, TeamMascot.Mascot
FROM Roster INNER JOIN TeamMascot
ON Roster.SchoolID = TeamMascot.SchoolID;
```

```googlesql
SELECT Roster.LastName, TeamMascot.Mascot
FROM Roster CROSS JOIN TeamMascot
WHERE Roster.SchoolID = TeamMascot.SchoolID;
```

## `GROUP BY` clause

```
GROUP [ group_hint_expr ] BY groupable_items
```

**Description**

The `GROUP BY` clause groups together rows in a table that share common values for certain columns. For a group of rows in the source table with non-distinct values, the `GROUP BY` clause aggregates them into a single combined row. This clause is commonly used when aggregate functions are present in the `SELECT` list, or to eliminate redundancy in the output.

**Definitions**

- `group_hint_expr` : Hints that you can apply to the `GROUP BY` clause. To learn more, see [Group hints](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#group_hints) .
- `groupable_items` : Group rows in a table that share common values for certain columns. To learn more, see [Group rows by groupable items](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#group_by_grouping_item) .

### Group rows by groupable items

```
GROUP BY groupable_item[, ...]

groupable_item:
  {
    value
    | value_alias
    | column_ordinal
  }
```

**Description**

The `GROUP BY` clause can include [groupable](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#data_type_properties) expressions and their ordinals.

**Definitions**

- `value` : An expression that represents a non-distinct, groupable value. To learn more, see [Group rows by values](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#group_by_values) .
- `value_alias` : An alias for `value` . To learn more, see [Group rows by values](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#group_by_values) .
- `column_ordinal` : An `INT64` value that represents the ordinal assigned to a groupable expression in the `SELECT` list. To learn more, see [Group rows by column ordinals](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#group_by_col_ordinals) .

#### Group rows by values

The `GROUP BY` clause can group rows in a table with non-distinct values in the `GROUP BY` clause. For example:

```googlesql
WITH PlayerStats AS (
  SELECT 'Adams' as LastName, 'Noam' as FirstName, 3 as PointsScored UNION ALL
  SELECT 'Buchanan', 'Jie', 0 UNION ALL
  SELECT 'Coolidge', 'Kiran', 1 UNION ALL
  SELECT 'Adams', 'Noam', 4 UNION ALL
  SELECT 'Buchanan', 'Jie', 13)
SELECT SUM(PointsScored) AS total_points, LastName
FROM PlayerStats
GROUP BY LastName;

/*--------------+----------+
 | total_points | LastName |
 +--------------+----------+
 | 7            | Adams    |
 | 13           | Buchanan |
 | 1            | Coolidge |
 +--------------+----------*/
```

`GROUP BY` clauses may also refer to aliases. If a query contains aliases in the `SELECT` clause, those aliases override names in the corresponding `FROM` clause. For example:

```googlesql
WITH PlayerStats AS (
  SELECT 'Adams' as LastName, 'Noam' as FirstName, 3 as PointsScored UNION ALL
  SELECT 'Buchanan', 'Jie', 0 UNION ALL
  SELECT 'Coolidge', 'Kiran', 1 UNION ALL
  SELECT 'Adams', 'Noam', 4 UNION ALL
  SELECT 'Buchanan', 'Jie', 13)
SELECT SUM(PointsScored) AS total_points, LastName AS last_name
FROM PlayerStats
GROUP BY last_name;

/*--------------+-----------+
 | total_points | last_name |
 +--------------+-----------+
 | 7            | Adams     |
 | 13           | Buchanan  |
 | 1            | Coolidge  |
 +--------------+-----------*/
```

To learn more about the data types that are supported for values in the `GROUP BY` clause, see [Groupable data types](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#data_type_properties) .

#### Group rows by column ordinals

The `GROUP BY` clause can refer to expression names in the `SELECT` list. The `GROUP BY` clause also allows ordinal references to expressions in the `SELECT` list, using integer values. `1` refers to the first value in the `SELECT` list, `2` the second, and so forth. The value list can combine ordinals and value names. The following queries are equivalent:

```googlesql
WITH PlayerStats AS (
  SELECT 'Adams' as LastName, 'Noam' as FirstName, 3 as PointsScored UNION ALL
  SELECT 'Buchanan', 'Jie', 0 UNION ALL
  SELECT 'Coolidge', 'Kiran', 1 UNION ALL
  SELECT 'Adams', 'Noam', 4 UNION ALL
  SELECT 'Buchanan', 'Jie', 13)
SELECT SUM(PointsScored) AS total_points, LastName, FirstName
FROM PlayerStats
GROUP BY LastName, FirstName;

/*--------------+----------+-----------+
 | total_points | LastName | FirstName |
 +--------------+----------+-----------+
 | 7            | Adams    | Noam      |
 | 13           | Buchanan | Jie       |
 | 1            | Coolidge | Kiran     |
 +--------------+----------+-----------*/
```

```googlesql
WITH PlayerStats AS (
  SELECT 'Adams' as LastName, 'Noam' as FirstName, 3 as PointsScored UNION ALL
  SELECT 'Buchanan', 'Jie', 0 UNION ALL
  SELECT 'Coolidge', 'Kiran', 1 UNION ALL
  SELECT 'Adams', 'Noam', 4 UNION ALL
  SELECT 'Buchanan', 'Jie', 13)
SELECT SUM(PointsScored) AS total_points, LastName, FirstName
FROM PlayerStats
GROUP BY 2, 3;

/*--------------+----------+-----------+
 | total_points | LastName | FirstName |
 +--------------+----------+-----------+
 | 7            | Adams    | Noam      |
 | 13           | Buchanan | Jie       |
 | 1            | Coolidge | Kiran     |
 +--------------+----------+-----------*/
```

## `HAVING` clause

```
HAVING bool_expression
```

The `HAVING` clause filters the results produced by `GROUP BY` or aggregation. The query must include a `GROUP BY` clause or aggregation in the `SELECT` list. The `HAVING` clause is evaluated once for every row produced by `GROUP BY` or aggregation.

Only rows whose `bool_expression` evaluates to `TRUE` are included. Rows whose `bool_expression` evaluates to `NULL` or `FALSE` are discarded.

The evaluation of a query with a `HAVING` clause is typically completed in this order:

- `FROM`
- `WHERE`
- `GROUP BY` and aggregation
- `HAVING`
- `DISTINCT`
- `ORDER BY`
- `LIMIT`

Evaluation order doesn't always match syntax order.

The `HAVING` clause can reference columns from the `FROM` clause, `SELECT` list aliases, and [correlated](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/subqueries#correlated_subquery_concepts) columns from an outer query. Outside aggregate functions, column references in the `HAVING` clause must refer to grouped columns from the `GROUP BY` clause, `SELECT` list aliases, or correlated outer columns. For example, the following query references a grouped column and an aggregate expression:

```googlesql
SELECT LastName
FROM PlayerStats
GROUP BY LastName
HAVING LastName != 'Coolidge' AND SUM(PointsScored) > 5;
```

If a query contains aliases in the `SELECT` list, you can reference those aliases in the `HAVING` clause:

```googlesql
SELECT LastName, SUM(PointsScored) AS total
FROM PlayerStats
GROUP BY LastName
HAVING total > 5;
```

If an alias has the same name as a `FROM` clause column, the alias overrides the unqualified column name, both outside and inside aggregate functions in `HAVING` . Table-qualified references, such as `PlayerStats.PointsScored` , still refer to the `FROM` clause column. For example, in the following query, `PointsScored` in `HAVING` refers to the `SELECT` list alias rather than the `PlayerStats` column:

```googlesql
SELECT LastName, SUM(PointsScored) AS PointsScored
FROM PlayerStats
GROUP BY LastName
HAVING PointsScored > 5;
```

Inside aggregate functions in `HAVING` , you can reference `FROM` clause columns or `SELECT` list aliases whose expressions don't contain aggregate functions. Referencing a `SELECT` list alias that contains an aggregate function produces an error:

```googlesql
-- Invalid: PointsScored refers to the SELECT list alias, so this query
-- aggregates an aggregation.
SELECT LastName, SUM(PointsScored) AS PointsScored
FROM PlayerStats
GROUP BY LastName
HAVING SUM(PointsScored) > 5;
```

To aggregate the `FROM` clause column instead, qualify the column name with the table name:

```googlesql
SELECT LastName, SUM(PointsScored) AS PointsScored
FROM PlayerStats
GROUP BY LastName
HAVING SUM(PlayerStats.PointsScored) > 5;
```

### Mandatory `GROUP BY` clause or aggregation

To use a `HAVING` clause, the query must include at least one of the following:

- A `GROUP BY` clause
- Aggregation in the `SELECT` list

An aggregate function in the `HAVING` clause itself doesn't satisfy this requirement. The following query produces an error:

```googlesql
-- Invalid: no GROUP BY clause or aggregation in SELECT.
SELECT 1
FROM PlayerStats
HAVING SUM(PointsScored) > 15;
```

When the query meets this requirement, the `HAVING` expression doesn't have to contain an aggregate function or filter an aggregated value. Conditions that reference only grouped columns or constants are valid in the `HAVING` clause, even though you could also write them in the `WHERE` clause. In the `HAVING` clause, you can use any valid boolean expression over grouped columns, aggregate expressions, `SELECT` list aliases, correlated outer columns, or constants.

#### `GROUP BY` clause without aggregation

A query with a `GROUP BY` clause can include a `HAVING` clause even when there's no aggregate function anywhere in the query:

```googlesql
SELECT LastName, OpponentID
FROM PlayerStats
GROUP BY LastName, OpponentID
HAVING OpponentID > 50;
```

#### Aggregate function in the `SELECT` list

An aggregate function in the `SELECT` list satisfies the `HAVING` requirement without a `GROUP BY` clause:

```googlesql
SELECT SUM(PointsScored) AS total
FROM PlayerStats
HAVING total > 15;
```

When the `SELECT` list contains an aggregate function and the query also has a `GROUP BY` clause, the `HAVING` clause can filter on a grouped column rather than the aggregated value:

```googlesql
SELECT LastName, SUM(PointsScored) AS total
FROM PlayerStats
GROUP BY LastName
HAVING LastName = 'Adams';
```

#### Aggregate function only in the `HAVING` clause

An aggregate function in `HAVING` alone doesn't satisfy the requirement, but you can include one as long as the query also meets the requirement in another way, such as with a `GROUP BY` clause:

```googlesql
SELECT LastName
FROM PlayerStats
GROUP BY LastName
HAVING SUM(PointsScored) > 5;
```

#### Aggregation in both the `SELECT` list and `HAVING` clause

When both the `SELECT` list and the `HAVING` clause contain aggregate functions, the functions and the columns they reference don't need to be the same. In the following example, `COUNT()` and `SUM()` are different aggregate functions and take different inputs:

```googlesql
SELECT LastName, COUNT(*)
FROM PlayerStats
GROUP BY LastName
HAVING SUM(PointsScored) > 5;
```

## `ORDER BY` clause

```
ORDER BY expression
  [COLLATE collation_specification]
  [{ ASC | DESC }]
  [, ...]

collation_specification:
  language_tag[:collation_attribute]
```

The `ORDER BY` clause specifies a column or expression as the sort criterion for the result set. If an `ORDER BY` clause isn't present, the order of the results of a query isn't defined. Column aliases from a `FROM` clause or `SELECT` list are allowed. If a query contains aliases in the `SELECT` clause, those aliases override names in the corresponding `FROM` clause. The data type of `expression` must be [orderable](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#orderable_data_types) .

**Optional Clauses**

- `COLLATE` : You can use the `COLLATE` clause to refine how data is ordered by an `ORDER BY` clause. *Collation* refers to a set of rules that determine how strings are compared according to the conventions and standards of a particular written language, region, or country. These rules might define the correct character sequence, with options for specifying case-insensitivity. You can use `COLLATE` only on columns of type `STRING` .

  `collation_specification` represents the collation specification for the `COLLATE` clause. The collation specification can be a string literal or a query parameter. To learn more see [collation specification details](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/collation-concepts#collate_spec_details) .

- `ASC | DESC` : Sort the results in ascending or descending order of `expression` values. `ASC` is the default value.

**Examples**

Use the default sort order (ascending).

```googlesql
SELECT x, y
FROM (SELECT 1 AS x, true AS y UNION ALL
      SELECT 9, true)
ORDER BY x;

/*------+-------+
 | x    | y     |
 +------+-------+
 | 1    | true  |
 | 9    | true  |
 +------+-------*/
```

Use descending sort order.

```googlesql
SELECT x, y
FROM (SELECT 1 AS x, true AS y UNION ALL
      SELECT 9, true)
ORDER BY x DESC;

/*------+-------+
 | x    | y     |
 +------+-------+
 | 9    | true  |
 | 1    | true  |
 +------+-------*/
```

It's possible to order by multiple columns. In the example below, the result set is ordered first by `SchoolID` and then by `LastName` :

```googlesql
SELECT LastName, PointsScored, OpponentID
FROM PlayerStats
ORDER BY SchoolID, LastName;
```

When used in conjunction with [set operators](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#set_operators) , the `ORDER BY` clause applies to the result set of the entire query; it doesn't apply only to the closest `SELECT` statement. For this reason, it can be helpful (though it isn't required) to use parentheses to show the scope of the `ORDER BY` .

This query without parentheses:

```googlesql
SELECT * FROM Roster
UNION ALL
SELECT * FROM TeamMascot
ORDER BY SchoolID;
```

is equivalent to this query with parentheses:

```googlesql
( SELECT * FROM Roster
  UNION ALL
  SELECT * FROM TeamMascot )
ORDER BY SchoolID;
```

but isn't equivalent to this query, where the `ORDER BY` clause applies only to the second `SELECT` statement:

```googlesql
SELECT * FROM Roster
UNION ALL
( SELECT * FROM TeamMascot
  ORDER BY SchoolID );
```

You can also use integer literals as column references in `ORDER BY` clauses. An integer literal becomes an ordinal (for example, counting starts at 1) into the `SELECT` list.

Example - the following two queries are equivalent:

```googlesql
SELECT SUM(PointsScored), LastName
FROM PlayerStats
GROUP BY LastName
ORDER BY LastName;
```

```googlesql
SELECT SUM(PointsScored), LastName
FROM PlayerStats
GROUP BY 2
ORDER BY 2;
```

Collate results using English - Canada:

```googlesql
SELECT Place
FROM Locations
ORDER BY Place COLLATE "en_CA"
```

Collate results using a parameter:

```googlesql
#@collate_param = "arg_EG"
SELECT Place
FROM Locations
ORDER BY Place COLLATE @collate_param
```

Using multiple `COLLATE` clauses in a statement:

```googlesql
SELECT APlace, BPlace, CPlace
FROM Locations
ORDER BY APlace COLLATE "en_US" ASC,
         BPlace COLLATE "ar_EG" DESC,
         CPlace COLLATE "en" DESC
```

Case insensitive collation:

```googlesql
SELECT Place
FROM Locations
ORDER BY Place COLLATE "en_US:ci"
```

Default Unicode case-insensitive collation:

```googlesql
SELECT Place
FROM Locations
ORDER BY Place COLLATE "und:ci"
```

## Set operators

```
query_expr
  
  {
    UNION { ALL | DISTINCT } |
    INTERSECT { ALL | DISTINCT } |
    EXCEPT { ALL | DISTINCT }
  }
  
  query_expr
```

Set operators combine or filter results from two or more input queries into a single result set.

**Definitions**

- `query_expr` : One of two input queries whose results are combined or filtered into a single result set.
- `UNION` : Returns the combined results of the left and right input queries. Values in columns that are matched by position are concatenated vertically.
- `INTERSECT` : Returns rows that are found in the results of both the left and right input queries.
- `EXCEPT` : Returns rows from the left input query that aren't present in the right input query.
- `ALL` : Executes the set operation on all rows.
- `DISTINCT` : Excludes duplicate rows in the set operation.

**Positional column matching**

- Columns from input queries are matched by their position in the queries. That is, the first column in the first input query is paired with the first column in the second input query and so on.
- The input queries on each side of the operator must return the same number of columns.

**Other column-related rules**

- For set operations other than `UNION ALL` , all column types must support equality comparison.
- The results of the set operation always use the column names from the first input query.
- The results of the set operation always use the supertypes of input types in corresponding columns, so paired columns must also have either the same data type or a common supertype.

**Parenthesized set operators**

- Parentheses must be used to separate different set operations. Set operations like `UNION ALL` and `UNION DISTINCT` are considered different.
- Parentheses are also used to group set operations and control order of operations. In `EXCEPT` set operations, for example, query results can vary depending on the operation grouping.

The following examples illustrate the use of parentheses with set operations:

```googlesql
-- Same set operations, no parentheses.
query1
UNION ALL
query2
UNION ALL
query3;
```

```googlesql
-- Different set operations, parentheses needed.
query1
UNION ALL
(
  query2
  UNION DISTINCT
  query3
);
```

```googlesql
-- Invalid
query1
UNION ALL
query2
UNION DISTINCT
query3;
```

```googlesql
-- Same set operations, no parentheses.
query1
EXCEPT ALL
query2
EXCEPT ALL
query3;

-- Equivalent query with optional parentheses, returns same results.
(
  query1
  EXCEPT ALL
  query2
)
EXCEPT ALL
query3;
```

```googlesql
-- Different execution order with a subquery, parentheses needed.
query1
EXCEPT ALL
(
  query2
  EXCEPT ALL
  query3
);
```

**Set operator behavior with duplicate rows**

Consider a given row `R` that appears exactly `m` times in the first input query and `n` times in the second input query, where `m >= 0` and `n >= 0` :

- For `UNION ALL` , row `R` appears exactly `m + n` times in the result.
- For `INTERSECT ALL` , row `R` appears exactly `MIN(m, n)` times in the result.
- For `EXCEPT ALL` , row `R` appears exactly `MAX(m - n, 0)` times in the result.
- For `UNION DISTINCT` , the `DISTINCT` is computed after the `UNION` is computed, so row `R` appears exactly one time.
- For `INTERSECT DISTINCT` , row `R` appears once in the output if `m > 0` and `n > 0` .
- For `EXCEPT DISTINCT` , row `R` appears once in the output if `m > 0` and `n = 0` .
- If more than two input queries are used, the above operations generalize and the output is the same as if the input queries were combined incrementally from left to right.

### `UNION`

The `UNION` operator returns the combined results of the left and right input queries. Columns are matched according to the rules described previously and rows are concatenated vertically.

**Examples**

```googlesql
SELECT * FROM UNNEST(ARRAY<INT64>[1, 2, 3]) AS number
UNION ALL
SELECT 1;

/*--------+
 | number |
 +--------+
 | 1      |
 | 2      |
 | 3      |
 | 1      |
 +--------*/
```

```googlesql
SELECT * FROM UNNEST(ARRAY<INT64>[1, 2, 3]) AS number
UNION DISTINCT
SELECT 1;

/*--------+
 | number |
 +--------+
 | 1      |
 | 2      |
 | 3      |
 +--------*/
```

The following example shows multiple chained operators:

```googlesql
SELECT * FROM UNNEST(ARRAY<INT64>[1, 2, 3]) AS number
UNION DISTINCT
SELECT 1
UNION DISTINCT
SELECT 2;

/*--------+
 | number |
 +--------+
 | 1      |
 | 2      |
 | 3      |
 +--------*/
```

### `INTERSECT`

The `INTERSECT` operator returns rows that are found in the results of both the left and right input queries.

**Examples**

```googlesql
SELECT * FROM UNNEST(ARRAY<INT64>[1, 2, 3, 3, 4]) AS number
INTERSECT ALL
SELECT * FROM UNNEST(ARRAY<INT64>[2, 3, 3, 5]) AS number;

/*--------+
 | number |
 +--------+
 | 2      |
 | 3      |
 | 3      |
 +--------*/
```

```googlesql
SELECT * FROM UNNEST(ARRAY<INT64>[1, 2, 3, 3, 4]) AS number
INTERSECT DISTINCT
SELECT * FROM UNNEST(ARRAY<INT64>[2, 3, 3, 5]) AS number;

/*--------+
 | number |
 +--------+
 | 2      |
 | 3      |
 +--------*/
```

The following example shows multiple chained operations:

```googlesql
SELECT * FROM UNNEST(ARRAY<INT64>[1, 2, 3, 3, 4]) AS number
INTERSECT DISTINCT
SELECT * FROM UNNEST(ARRAY<INT64>[2, 3, 3, 5]) AS number
INTERSECT DISTINCT
SELECT * FROM UNNEST(ARRAY<INT64>[3, 3, 4, 5]) AS number;

/*--------+
 | number |
 +--------+
 | 3      |
 +--------*/
```

### `EXCEPT`

The `EXCEPT` operator returns rows from the left input query that aren't present in the right input query.

**Examples**

```googlesql
SELECT * FROM UNNEST(ARRAY<INT64>[1, 2, 3, 3, 4]) AS number
EXCEPT ALL
SELECT * FROM UNNEST(ARRAY<INT64>[1, 2]) AS number;

/*--------+
 | number |
 +--------+
 | 3      |
 | 3      |
 | 4      |
 +--------*/
```

```googlesql
SELECT * FROM UNNEST(ARRAY<INT64>[1, 2, 3, 3, 4]) AS number
EXCEPT DISTINCT
SELECT * FROM UNNEST(ARRAY<INT64>[1, 2]) AS number;

/*--------+
 | number |
 +--------+
 | 3      |
 | 4      |
 +--------*/
```

The following example shows multiple chained operations:

```googlesql
SELECT * FROM UNNEST(ARRAY<INT64>[1, 2, 3, 3, 4]) AS number
EXCEPT DISTINCT
SELECT * FROM UNNEST(ARRAY<INT64>[1, 2]) AS number
EXCEPT DISTINCT
SELECT * FROM UNNEST(ARRAY<INT64>[1, 4]) AS number;

/*--------+
 | number |
 +--------+
 | 3      |
 +--------*/
```

The following example modifies the execution behavior of the set operations. The first input query is used against the result of the last two input queries instead of the values of the last two queries individually. In this example, the `EXCEPT` result of the last two input queries is `2` . Therefore, the `EXCEPT` results of the entire query are any values other than `2` in the first input query.

```googlesql
SELECT * FROM UNNEST(ARRAY<INT64>[1, 2, 3, 3, 4]) AS number
EXCEPT DISTINCT
(
  SELECT * FROM UNNEST(ARRAY<INT64>[1, 2]) AS number
  EXCEPT DISTINCT
  SELECT * FROM UNNEST(ARRAY<INT64>[1, 4]) AS number
);

/*--------+
 | number |
 +--------+
 | 1      |
 | 3      |
 | 4      |
 +--------*/
```

## `LIMIT` and `OFFSET` clause

```googlesql
LIMIT count [ OFFSET skip_rows ]
```

Limits the number of rows to return in a query. Optionally includes the ability to skip over rows.

**Definitions**

- `LIMIT` : Limits the number of rows to produce.

  `count` is an `INT64` constant expression that represents the non-negative, non- `NULL` limit. No more than `count` rows are produced. `LIMIT 0` returns 0 rows.

  If there is a set operation, `LIMIT` is applied after the set operation is evaluated.

- `OFFSET` : Skips a specific number of rows before applying `LIMIT` .

  `skip_rows` is an `INT64` constant expression that represents the non-negative, non- `NULL` number of rows to skip.

**Details**

The rows that are returned by `LIMIT` and `OFFSET` have undefined order unless these clauses are used after `ORDER BY` .

A constant expression can be represented by a general expression, literal, or parameter value.

> **Note:** Although the `LIMIT` clause limits the rows that a query produces, it doesn't limit the amount of data processed by that query.

**Examples**

```googlesql
SELECT *
FROM UNNEST(ARRAY<STRING>['a', 'b', 'c', 'd', 'e']) AS letter
ORDER BY letter ASC LIMIT 2;

/*---------+
 | letter  |
 +---------+
 | a       |
 | b       |
 +---------*/
```

```googlesql
SELECT *
FROM UNNEST(ARRAY<STRING>['a', 'b', 'c', 'd', 'e']) AS letter
ORDER BY letter ASC LIMIT 3 OFFSET 1;

/*---------+
 | letter  |
 +---------+
 | b       |
 | c       |
 | d       |
 +---------*/
```

## `FOR UPDATE` clause

```googlesql
SELECT expression
FOR UPDATE;

UPDATE
expression;
```

In [serializable isolation](https://cloud.google.com/spanner/docs/isolation-levels#serializable) , when you use the `SELECT` query to scan a table, add a `FOR UPDATE` clause to enable exclusive locks at the row-and-column granularity level, otherwise known as cell-level. The lock remains in place for the lifetime of the read-write transaction. During this time, the `FOR UPDATE` clause prevents other transactions from modifying the locked cells until the current transaction completes. For more information, see [Use SELECT FOR UPDATE in serializable isolation](https://cloud.google.com/spanner/docs/use-select-for-update-serializable) .

Unlike in serializable isolation, `FOR UPDATE` doesn't acquire locks under repeatable read isolation. For more information, see [Use SELECT FOR UPDATE in repeatable read isolation](https://cloud.google.com/spanner/docs/use-select-for-update-repeatable-read) .

Example:

```googlesql
SELECT MarketingBudget
FROM Albums
WHERE SingerId = 1 and AlbumId = 1
FOR UPDATE;

UPDATE Albums
SET MarketingBudget = 100000
WHERE SingerId = 1 and AlbumId = 1;
```

You can't use the `FOR UPDATE` clause in the following ways:

- In combination with the [`LOCK_SCANNED_RANGES`](https://cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#statement_hints) hint
- In full-text search queries
- In read-only transactions
- Within DDL statements

## `WITH` clause

```
WITH cte[, ...]
```

A `WITH` clause contains one or more common table expressions (CTEs). A CTE acts like a temporary table that you can reference within a single query expression. Each CTE binds the results of a [subquery](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/subqueries) to a table name, which can be used elsewhere in the same query expression, but [rules apply](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#cte_rules) .

### CTEs

```
cte:
  cte_name AS ( query_expr )
```

A common table expression (CTE) contains a [subquery](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/subqueries) and a name associated with the CTE.

- A CTE can't reference itself.
- A CTE can be referenced by the query expression that contains the `WITH` clause, but [rules apply](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#cte_rules) .

##### Examples

In this example, a `WITH` clause defines two CTEs that are referenced in the related set operation, where one CTE is referenced by each of the set operation's input query expressions:

```googlesql
WITH subQ1 AS (SELECT SchoolID FROM Roster),
     subQ2 AS (SELECT OpponentID FROM PlayerStats)
SELECT * FROM subQ1
UNION ALL
SELECT * FROM subQ2
```

`WITH` isn't supported *in* a subquery. This returns an error:

```googlesql
SELECT account
FROM (
  WITH result AS (SELECT * FROM NPCs)
  SELECT *
  FROM result)
```

You can use a `WITH` clause in the query of an `INSERT` statement. You can't use a `WITH` clause in `UPDATE` or `DELETE` statements.

Depending on the query plan, Spanner either inlines a CTE where it's referenced or materializes it as a temporary table in memory. Spanner dynamically allocates memory for materialized temporary tables. If not enough memory is available, the query fails.

You can use a `FOR UPDATE` clause in a CTE subquery to lock the scanned range of the subquery.

The following query exclusively locks `col1` and `col2` in table `t` .

```googlesql
WITH t1 AS (SELECT col1, col2 FROM t FOR UPDATE)
SELECT * FROM t1;
```

However, a `FOR UPDATE` clause in the outer query won't propagate into the CTE. In the following example, an exclusive lock won't apply to any cells in table `t` .

```googlesql
WITH t2 AS (SELECT col1, col2 FROM t)
SELECT * FROM t2 FOR UPDATE;
```

### CTE rules and constraints

Common table expressions (CTEs) can be referenced inside the query expression that contains the `WITH` clause.

Here are some general rules and constraints to consider when working with CTEs:

- Each CTE in the same `WITH` clause must have a unique name.
- A CTE defined in a `WITH` clause is only visible to other CTEs in the same `WITH` clause that were defined after it.
- A local CTE overrides an outer CTE or table with the same name.
- A CTE on a subquery may not reference correlated columns from the outer query.
- `UNION DISTINCT` isn't allowed inside a `WITH RECURSIVE` clause.

### CTE visibility

References between common table expressions (CTEs) in the `WITH` clause can go backward but not forward.

This is what happens when you have two CTEs that reference themselves or each other in a `WITH` clause. Assume that `A` is the first CTE and `B` is the second CTE in the clause:

- A references A = Invalid
- A references B = Invalid
- B references A = Valid
- A references B references A = Invalid (cycles aren't allowed)

This produces an error. `A` can't reference itself because self-references aren't supported:

```googlesql
WITH
  A AS (SELECT 1 AS n UNION ALL (SELECT n + 1 FROM A WHERE n < 3))
SELECT * FROM A

-- Error
```

This produces an error. `A` can't reference `B` because references between CTEs can go backwards but not forwards:

```googlesql
WITH
  A AS (SELECT * FROM B),
  B AS (SELECT 1 AS n)
SELECT * FROM B

-- Error
```

`B` can reference `A` because references between CTEs can go backwards:

```googlesql
WITH
  A AS (SELECT 1 AS n),
  B AS (SELECT * FROM A)
SELECT * FROM B

/*---+
 | n |
 +---+
 | 1 |
 +---*/
```

This produces an error. `A` and `B` reference each other, which creates a cycle:

```googlesql
WITH
  A AS (SELECT * FROM B),
  B AS (SELECT * FROM A)
SELECT * FROM B

-- Error
```

## Using aliases

An alias is a temporary name given to a table, column, or expression present in a query. You can introduce explicit aliases in the `SELECT` list or `FROM` clause, or GoogleSQL infers an implicit alias for some expressions. Expressions with neither an explicit nor implicit alias are anonymous and the query can't reference them by name.

### Explicit aliases

You can introduce explicit aliases in either the `FROM` clause or the `SELECT` list.

In a `FROM` clause, you can introduce explicit aliases for any item, including tables, arrays, subqueries, and `UNNEST` clauses, using `[AS] alias` . The `AS` keyword is optional.

Example:

```googlesql
SELECT s.FirstName, s2.SongName
FROM Singers AS s, (SELECT * FROM Songs) AS s2;
```

You can introduce explicit aliases for any expression in the `SELECT` list using `[AS] alias` . The `AS` keyword is optional.

Example:

```googlesql
SELECT s.FirstName AS name, LOWER(s.FirstName) AS lname
FROM Singers s;
```

### Implicit aliases

In the `SELECT` list, if there is an expression that doesn't have an explicit alias, GoogleSQL assigns an implicit alias according to the following rules. There can be multiple columns with the same alias in the `SELECT` list.

- For identifiers, the alias is the identifier. For example, `SELECT abc` implies `AS abc` .
- For path expressions, the alias is the last identifier in the path. For example, `SELECT abc.def.ghi` implies `AS ghi` .
- For field access using the "dot" member field access operator, the alias is the field name. For example, `SELECT (struct_function()).fname` implies `AS fname` .

> **Note:** If you omit whitespace between a literal and an alias, GoogleSQL returns a "Missing whitespace" error. For example, `SELECT 123 abc` implies `SELECT 123 AS abc, but` SELECT 123abc\` produces the error.

In all other cases, there is no implicit alias, so the column is anonymous and can't be referenced by name. The data from that column will still be returned and the displayed query results may have a generated label for that column, but the label can't be used like an alias.

In a `FROM` clause, `from_item` s aren't required to have an alias. The following rules apply:

- If there is an expression that doesn't have an explicit alias, GoogleSQL assigns an implicit alias in these cases:
  - For identifiers, the alias is the identifier. For example, `FROM abc` implies `AS abc` .
  - For path expressions, the alias is the last identifier in the path. For example, `FROM abc.def.ghi` implies `AS ghi`
  - The column produced using `WITH OFFSET` has the implicit alias `offset` .
- Table subqueries don't have implicit aliases.
- `FROM UNNEST(x)` doesn't have an implicit alias.

### Alias visibility

After you introduce an explicit alias in a query, there are restrictions on where else in the query you can reference that alias. These restrictions on alias visibility are the result of GoogleSQL name scoping rules.

#### Visibility in the `FROM` clause

GoogleSQL processes aliases in a `FROM` clause from left to right, and aliases are visible only to subsequent path expressions in a `FROM` clause.

Example:

Assume the `Singers` table had a `Concerts` column of `ARRAY` type.

```googlesql
SELECT FirstName
FROM Singers AS s, s.Concerts;
```

Invalid:

```googlesql
SELECT FirstName
FROM s.Concerts, Singers AS s;  // INVALID.
```

`FROM` clause aliases are **not** visible to subqueries in the same `FROM` clause. Subqueries in a `FROM` clause can't contain correlated references to other tables in the same `FROM` clause.

Invalid:

```googlesql
SELECT FirstName
FROM Singers AS s, (SELECT (2020 - ReleaseDate) FROM s)  // INVALID.
```

You can use any column name from a table in the `FROM` as an alias anywhere in the query, with or without qualification with the table name.

Example:

```googlesql
SELECT FirstName, s.ReleaseDate
FROM Singers s WHERE ReleaseDate = 1975;
```

If the `FROM` clause contains an explicit alias, you must use the explicit alias instead of the implicit alias for the remainder of the query (see [Implicit Aliases](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#implicit_aliases) ). A table alias is useful for brevity or to eliminate ambiguity in cases such as self-joins, where the same table is scanned multiple times during query processing.

Example:

```googlesql
SELECT * FROM Singers as s, Songs as s2
ORDER BY s.LastName
```

Invalid — `ORDER BY` doesn't use the table alias:

```googlesql
SELECT * FROM Singers as s, Songs as s2
ORDER BY Singers.LastName;  // INVALID.
```

#### Visibility in the `SELECT` list

Aliases in the `SELECT` list are visible only to the following clauses:

- `GROUP BY` clause
- `ORDER BY` clause
- `HAVING` clause

Example:

```googlesql
SELECT LastName AS last, SingerID
FROM Singers
ORDER BY last;
```

Invalid:

```googlesql
SELECT LastName AS last, SingerID
FROM Singers
WHERE last = "Smith";  // INVALID.
```

#### Visibility in the `GROUP BY` , `ORDER BY` , and `HAVING` clauses

These three clauses, `GROUP BY` , `ORDER BY` , and `HAVING` , can refer to only the following values:

- Tables in the `FROM` clause and any of their columns.
- Aliases from the `SELECT` list.

`GROUP BY` and `ORDER BY` can also refer to a third group:

- Integer literals, which refer to items in the `SELECT` list. The integer `1` refers to the first item in the `SELECT` list, `2` refers to the second item, etc.

Example:

```googlesql
SELECT SingerID AS sid, COUNT(Songid) AS s2id
FROM Songs
GROUP BY 1
ORDER BY 2 DESC;
```

The previous query is equivalent to:

```googlesql
SELECT SingerID AS sid, COUNT(Songid) AS s2id
FROM Songs
GROUP BY sid
ORDER BY s2id DESC;
```

### Duplicate aliases

A `SELECT` list or subquery containing multiple explicit or implicit aliases of the same name is allowed, as long as the alias name isn't referenced elsewhere in the query, since the reference would be [ambiguous](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#ambiguous_aliases) .

Example:

```googlesql
SELECT 1 AS a, 2 AS a;

/*---+---+
 | a | a |
 +---+---+
 | 1 | 2 |
 +---+---*/
```

### Ambiguous aliases

GoogleSQL provides an error if accessing a name is ambiguous, meaning it can resolve to more than one unique object in the query or in a table schema, including the schema of a destination table.

The following query contains column names that conflict between tables, since both `Singers` and `Songs` have a column named `SingerID` :

```googlesql
SELECT SingerID
FROM Singers, Songs;
```

The following query contains aliases that are ambiguous in the `GROUP BY` clause because they are duplicated in the `SELECT` list:

```googlesql
SELECT FirstName AS name, LastName AS name,
FROM Singers
GROUP BY name;
```

The following query contains aliases that are ambiguous in the `SELECT` list and `FROM` clause because they share a column and field with same name.

- Assume the `Person` table has three columns: `FirstName` , `LastName` , and `PrimaryContact` .
- Assume the `PrimaryContact` column represents a struct with these fields: `FirstName` and `LastName` .

The alias `P` is ambiguous and will produce an error because `P.FirstName` in the `GROUP BY` clause could refer to either `Person.FirstName` or `Person.PrimaryContact.FirstName` .

```googlesql
SELECT FirstName, LastName, PrimaryContact AS P
FROM Person AS P
GROUP BY P.FirstName;
```

A name is *not* ambiguous in `GROUP BY` , `ORDER BY` or `HAVING` if it's both a column name and a `SELECT` list alias, as long as the name resolves to the same underlying object. In the following example, the alias `BirthYear` isn't ambiguous because it resolves to the same underlying column, `Singers.BirthYear` .

```googlesql
SELECT LastName, BirthYear AS BirthYear
FROM Singers
GROUP BY BirthYear;
```

### Range variables

In GoogleSQL, a range variable is a table expression alias in the `FROM` clause. Sometimes a range variable is known as a `table alias` . A range variable lets you reference rows being scanned from a table expression. A table expression represents an item in the `FROM` clause that returns a table. Common items that this expression can represent include tables, [value tables](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#value_tables) , and [subqueries](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/subqueries) . You can't assign a range variable directly to a [join](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#join_types) or parenthesized join. Instead, qualify columns using the range variables of the underlying inputs.

In general, a range variable provides a reference to the rows of a table expression. A range variable can be used to qualify a column reference and unambiguously identify the related table, for example `range_variable.column_1` .

When referencing a range variable on its own without a specified column suffix, the result of a table expression is the row type of the related table. Value tables have explicit row types, so for range variables related to value tables, the result type is the value table's row type. Other tables don't have explicit row types, and for those tables, the range variable type is a dynamically defined struct that includes all of the columns in the table.

**Examples**

In these examples, the `WITH` clause is used to emulate a temporary table called `Grid` . This table has columns `x` and `y` . A range variable called `Coordinate` refers to the current row as the table is scanned. `Coordinate` can be used to access the entire row or columns in the row.

The following example selects column `x` from range variable `Coordinate` , which in effect selects column `x` from table `Grid` .

```googlesql
WITH Grid AS (SELECT 1 x, 2 y)
SELECT Coordinate.x FROM Grid AS Coordinate;

/*---+
 | x |
 +---+
 | 1 |
 +---*/
```

The following example selects all columns from range variable `Coordinate` , which in effect selects all columns from table `Grid` .

```googlesql
WITH Grid AS (SELECT 1 x, 2 y)
SELECT Coordinate.* FROM Grid AS Coordinate;

/*---+---+
 | x | y |
 +---+---+
 | 1 | 2 |
 +---+---*/
```

The following example selects the range variable `Coordinate` , which is a reference to rows in table `Grid` . Since `Grid` isn't a value table, the result type of `Coordinate` is a struct that contains all the columns from `Grid` .

```googlesql
WITH Grid AS (SELECT 1 x, 2 y)
SELECT Coordinate FROM Grid AS Coordinate;

/*--------------+
 | Coordinate   |
 +--------------+
 | {x: 1, y: 2} |
 +--------------*/
```

## Hints

```
@{hint_key=hint_value[, ...]}
```

GoogleSQL supports hints, which make the query optimizer use a specific operator in the execution plan. If performance is an issue for you, a hint might be able to help by suggesting a different query execution plan shape.

The syntax for specifying hints differs between the GoogleSQL and PostgreSQL dialects:

- **GoogleSQL dialect:** Hints use the format `@{ hint_key = value, ... }` .
- **PostgreSQL dialect:** Hints use a comment-like format `/*@ hint_key = value, ... */` .

While the syntax varies, the available hints and their intended effects remain largely consistent. For details on PostgreSQL hint syntax and usage, see [Hints in PostgreSQL](https://docs.cloud.google.com/spanner/docs/reference/postgresql/lexical#hints) .

**Definitions**

- `hint_key` : The name of the hint key.
- `hint_value` : The value for `hint_key` .

**Examples**

```googlesql
@{KEY_ONE=TRUE}
```

```googlesql
@{KEY_TWO=10, KEY_THREE=FALSE}
```

### Statement hints

The following query statement hints are supported:

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th>Hint key</th>
<th>Possible values</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>USE_ADDITIONAL_PARALLELISM</code></td>
<td><code>TRUE</code><br />
| <code>FALSE</code> (default)</td>
<td><p>If <code>TRUE</code> , the execution engine favors using more parallelism when possible.</p>
<p>Because this hint can reduce the resources available to other operations, if you run latency-sensitive operations on the same instance, avoid using this hint or send the query with a lower <a href="https://docs.cloud.google.com/spanner/docs/cpu-utilization#task-priority">request priority</a> (such as medium or low).</p>
<p>For more information about tuning query parallelism, see <a href="https://docs.cloud.google.com/spanner/docs/query-tuning#increase_parallelism">Increase parallelism</a> .</p></td>
</tr>
<tr class="even">
<td><code>OPTIMIZER_VERSION</code></td>
<td><code>1</code> to <code>N</code><br />
| <code>latest_version</code><br />
| <code>default_version</code><br />
</td>
<td><p>Executes the query using the specified optimizer version. Possible values are <code>1</code> to <code>N</code> (the latest optimizer version), <code>default_version</code> , or <code>latest_version</code> . If the hint isn't set, the optimizer executes against the optimizer version that's set in database options or specified through the client API. If neither is set, the optimizer uses the <a href="https://docs.cloud.google.com/spanner/docs/query-optimizer/manage-query-optimizer#default-version">default version</a> .</p>
<p>In terms of version setting precedence, the value set by the client API takes precedence over the value in the database options and the value set by this hint takes precedence over everything else.</p>
<p>For more information, see <a href="https://docs.cloud.google.com/spanner/docs/query-optimizer/overview">Query optimizer</a> .</p></td>
</tr>
<tr class="odd">
<td><code>OPTIMIZER_STATISTICS_PACKAGE</code></td>
<td><code>package_name</code><br />
| <code>latest</code></td>
<td><p>Executes the query using the specified optimizer statistics package. Possible values for <em><code>package_name</code></em> can be found by running the following query:</p>
<pre class="sql"><code>SELECT * FROM INFORMATION_SCHEMA.SPANNER_STATISTICS</code></pre>
<p>If the hint isn't set, the optimizer executes against the package that's set in the database option or specified through the client API. If neither is set, the optimizer defaults to the latest package.</p>
<p>The value set by the client API takes precedence over the value in the database options and the value set by this hint takes precedence over everything else.</p>
<p>The specified package needs to be pinned by the database option or have <code>allow_gc=false</code> to prevent garbage collection.</p>
<p>For more information, see <a href="https://docs.cloud.google.com/spanner/docs/query-optimizer/overview#statistics-packages">Query optimizer statistics packages</a> .</p></td>
</tr>
<tr class="even">
<td><code>ALLOW_DISTRIBUTED_MERGE</code></td>
<td><code>TRUE</code> (default)<br />
| <code>FALSE</code></td>
<td><p>If <code>TRUE</code> (default), the engine favors using a distributed merge sort algorithm for certain <code>ORDER BY</code> queries. When applicable, global sorts are changed to local sorts. This approach sorts data in parallel, close to where it's stored. The locally sorted data is then merged to provide globally sorted data. This optimization removes full global sorts and can improve latency.</p>
<p>To compare query performance with and without distributed merge, set this hint to <code>FALSE</code> .</p></td>
</tr>
<tr class="odd">
<td><code>LOCK_SCANNED_RANGES</code></td>
<td><code>exclusive</code><br />
| <code>shared</code> (default)</td>
<td><p>Use this hint to request an exclusive lock on a set of ranges scanned by a transaction. Acquiring an exclusive lock helps in scenarios when you observe high write contention, that is, you notice that multiple transactions are concurrently trying to read and write to the same data, resulting in a large number of aborts.</p>
<p>Without the hint, multiple simultaneous transactions can acquire shared locks and then try to upgrade to exclusive locks. This situation causes a deadlock because each transaction's shared lock prevents the other transactions from upgrading to an exclusive lock. Spanner aborts all but one of the transactions.</p>
<p>When requesting an exclusive lock using this hint, one transaction acquires the lock and proceeds to execute, while other transactions wait their turn for the lock. Throughput is still limited because the conflicting transactions can only be performed one at a time, but in this case Spanner is always making progress on one transaction, saving time that would otherwise be spent aborting and retrying transactions.</p>
<p>This hint is supported on all statement types, both query and DML.</p>
<p>Spanner always enforces <a href="https://docs.cloud.google.com/spanner/docs/transactions#serializability_and_external_consistency">serializability</a> . Lock mode hints can affect which transactions wait or abort in contended workloads, but don't change the isolation level.</p>
<p>Because this is just a hint, it shouldn't be considered equivalent to a mutex. In other words, you shouldn't use Spanner exclusive locks as a mutual exclusion mechanism for the execution of code outside of Spanner. For more information, see <a href="https://docs.cloud.google.com/spanner/docs/transactions#locking">Locking</a> .</p>
<p>You can't use both the <code>FOR UPDATE</code> clause and the <code>LOCK_SCANNED_RANGES</code> hint in the same query. An error is returned. For more information, see <a href="https://docs.cloud.google.com/spanner/docs/use-select-for-update-serializable">Use SELECT FOR UPDATE in serializable isolation</a> .</p></td>
</tr>
<tr class="even">
<td><code>SCAN_METHOD</code></td>
<td>Omitted (default: <code>AUTO</code> )<br />
| <code>BATCH</code><br />
| <code>ROW</code><br />
| <code>COLUMNAR</code><br />
| <code>NO_COLUMNAR</code></td>
<td><p>Use this hint to enforce the query scan method. If you omit the hint, Spanner uses the <code>AUTO</code> scan method, which can use batch-oriented query processing and, if available, <a href="https://docs.cloud.google.com/spanner/docs/columnar-engine">columnar-formatted data</a> to improve query performance. You can't manually set the scan method to <code>AUTO</code> . You can set the hint to one of the following values:</p>
<ul>
<li><code>BATCH</code> : Uses batch-oriented execution.</li>
<li><code>ROW</code> : Forces the scan to read row-formatted data and use row-oriented execution.</li>
<li><code>COLUMNAR</code> : Reads columnar-formatted data, if available, and uses batch-oriented execution.</li>
<li><code>NO_COLUMNAR</code> : Like <code>AUTO</code> , allows automatic selection of batch-oriented query processing but doesn't use columnar-formatted data.</li>
</ul>
<p>For more information, see <a href="https://docs.cloud.google.com/spanner/docs/query-tuning#optimize-scans">Batch-oriented scans</a> .</p></td>
</tr>
<tr class="odd">
<td><code>EXECUTION_METHOD</code></td>
<td>Omitted (default: <code>DEFAULT</code> )<br />
| <code>BATCH</code><br />
| <code>ROW</code></td>
<td><p>Use this hint to enforce the query execution method.</p>
<p>The default Spanner query execution method is <code>DEFAULT</code> . The <code>DEFAULT</code> setting specifies that batch-oriented execution might be used to improve query performance, depending on the heuristics of the query. To change the execution method, set this hint to <code>BATCH</code> or <code>ROW</code> . You can't manually set the query execution method to <code>DEFAULT</code> . To use the default method, remove the statement hint.</p>
<p>For more information, see <a href="https://docs.cloud.google.com/spanner/docs/query-tuning#enforce-execution-method">Enforce the execution method used by the query</a> .</p></td>
</tr>
<tr class="even">
<td><code>USE_UNENFORCED_FOREIGN_KEY</code></td>
<td><code>TRUE</code> (default)<br />
| <code>FALSE</code></td>
<td><p>If <code>TRUE</code> (default), the query optimizer relies on <a href="https://docs.cloud.google.com/spanner/docs/foreign-keys/overview#informational-foreign-keys">informational ( <code>NOT ENFORCED</code> ) foreign key</a> relationships to improve query performance. For example, the optimizer can remove redundant scans and push some <code>LIMIT</code> operators through the join operators. The <code>USE_UNENFORCED_FOREIGN_KEY</code> hint overrides the value of the <code>use_unenforced_foreign_key_for_query_optimization</code> database option for the applied statement. If the data is inconsistent with the foreign key relationships, relying on them can produce incorrect query results.</p></td>
</tr>
<tr class="odd">
<td><code>ALLOW_TIMESTAMP_PREDICATE_PUSHDOWN</code></td>
<td><code>TRUE</code> (default)<br />
| <code>FALSE</code></td>
<td>If set to <code>TRUE</code> , the query execution engine uses the timestamp predicate pushdown optimization technique. This technique improves the efficiency of queries that use timestamps and data with an age-based tiered storage policy. To turn off this optimization for a query, set the hint to <code>FALSE</code> . For more information, see <a href="https://docs.cloud.google.com/spanner/docs/sql-best-practices#optimize-timestamp-predicate-pushdown">Optimize queries with timestamp predicate pushdown</a> .</td>
</tr>
<tr class="even">
<td><code>AUTO_PARAMETER</code></td>
<td><code>"ON"</code><br />
| <code>"OFF"</code><br />
| <code>"AUTO"</code> (default)</td>
<td><p>If <code>"AUTO"</code> (default), Spanner determines when to automatically convert SQL literals into parameters.</p>
<p>Setting this hint to <code>"ON"</code> converts all literals in the SQL statement to parameters.</p>
<p>Setting this hint to <code>"OFF"</code> preserves all SQL literals and doesn't convert them into parameters. The query is compiled separately for each distinct set of literal values.</p></td>
</tr>
<tr class="odd">
<td><code>RANDOMIZE_QUERY_ROOT</code></td>
<td><code>TRUE</code><br />
| <code>FALSE</code> (default)</td>
<td><p>If <code>TRUE</code> , Spanner routes the query for execution to a random query coordinator server instead of using the <a href="https://cloud.google.com/blog/topics/developers-practitioners/behind-the-scenes-of-cloud-spanners-executequery-request">location hint computed by the <code>PrepareQuery</code> request</a> .</p>
<p>For high-fanout queries, the default location hint is evaluated using the first <a href="https://docs.cloud.google.com/spanner/docs/schema-and-data-model#database-splits">split</a> or element based on some order. This behavior forces the server hosting that first split to consistently act as the root query coordinator, which can cause hotspotting. The <code>RANDOMIZE_QUERY_ROOT</code> hint alleviates this hotspotting by bypassing the location hint and picking a random query coordinator server instead, distributing load more evenly.</p></td>
</tr>
</tbody>
</table>

### Table hints

The following table hints are supported:

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th>Hint key</th>
<th>Possible values</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>FORCE_INDEX</code></td>
<td><code>STRING</code></td>
<td><ul>
<li>If set to the name of an index, use that index instead of the base table. If the index can't provide all needed columns, perform a back join with the base table.</li>
<li>If set to the string <code>_BASE_TABLE</code> , use the base table for the index strategy instead of an index. When you use <code>FORCE_INDEX</code> as a statement hint, <code>_BASE_TABLE</code> is the only valid value. For example, the <code>@{FORCE_INDEX=_BASE_TABLE}</code> statement hint makes Spanner use the base table instead of an index for every table scan in the statement, unless a <code>FORCE_INDEX</code> table hint specifies an index name for that scan.</li>
</ul>
<p>Note: <code>FORCE_INDEX</code> is actually a directive, not a hint, which means an error is raised if the index doesn't exist.</p></td>
</tr>
<tr class="even">
<td><code>GROUPBY_SCAN_OPTIMIZATION</code></td>
<td><code>TRUE</code><br />
| <code>FALSE</code></td>
<td><p>The group by scan optimization can make queries faster if they use <code>GROUP BY</code> or <code>SELECT DISTINCT</code> . It can be applied if the grouping keys can form a prefix of the underlying table or index key, and if the query requires only the first row from each group.</p>
<p>By default, the optimizer applies this optimization only when it estimates that doing so makes the query more efficient. The hint overrides that decision. If you set the hint to <code>FALSE</code> , the optimizer doesn't consider the optimization. If you set the hint to <code>TRUE</code> , the optimizer applies the optimization as long as it's valid to do so.</p></td>
</tr>
<tr class="odd">
<td><code>SCAN_METHOD</code></td>
<td><code>BATCH</code><br />
| <code>ROW</code><br />
| <code>COLUMNAR</code><br />
| <code>NO_COLUMNAR</code><br />
| <code>BATCH_NO_COLUMNAR</code></td>
<td><p>Use this hint to enforce the query scan method. If you omit the hint, Spanner uses the <code>AUTO</code> scan method, which can use batch-oriented execution and, if available, <a href="https://docs.cloud.google.com/spanner/docs/columnar-engine">columnar-formatted data</a> to improve query performance. You can't set <code>AUTO</code> explicitly. Specify one of the following values:</p>
<ul>
<li><code>BATCH</code> : Uses batch-oriented execution.</li>
<li><code>ROW</code> : Forces the scan to read row-formatted data and use row-oriented execution.</li>
<li><code>COLUMNAR</code> : Reads columnar-formatted data, if available, and uses batch-oriented execution.</li>
<li><code>NO_COLUMNAR</code> : Works like <code>AUTO</code> , but doesn't use columnar-formatted data. Spanner can still choose batch-oriented execution.</li>
<li><code>BATCH_NO_COLUMNAR</code> : Forces the scan to read row-formatted data and use batch-oriented execution.</li>
</ul>
<p>For more information, see <a href="https://docs.cloud.google.com/spanner/docs/query-tuning#optimize-scans">Batch-oriented scans</a> .</p></td>
</tr>
<tr class="even">
<td><code>INDEX_STRATEGY</code></td>
<td><code>FORCE_INDEX_UNION</code></td>
<td><p>Use the <code>INDEX_STRATEGY=FORCE_INDEX_UNION</code> hint to access data, using the Index Union pattern (reading from two or more indexes and unioning the results). This hint is useful when the condition in the <code>WHERE</code> clause is a disjunction. If an index union isn't possible, an error is raised.</p></td>
</tr>
<tr class="odd">
<td><code>SEEKABLE_KEY_SIZE</code></td>
<td><code>0</code> to <code>16</code></td>
<td><p>Forces the seekable key size to be equal to the specified value.</p>
<p>The seekable key size is the length of the key (primary key or index key) that's used in a <a href="https://docs.cloud.google.com/spanner/docs/query-operators-leaf#scan">seekable condition</a> , while the rest of the key is used in a <a href="https://docs.cloud.google.com/spanner/docs/query-operators-leaf#filter_scan">residual condition</a> .</p>
<p>This hint requires the <code>FORCE_INDEX</code> hint to also be specified.</p></td>
</tr>
</tbody>
</table>

The following example shows how to use a [secondary index](https://docs.cloud.google.com/spanner/docs/secondary-indexes) when reading from a table, by appending an index directive of the form `@{FORCE_INDEX=index_name}` to the table name:

```googlesql
SELECT s.SingerId, s.FirstName, s.LastName, s.SingerInfo
FROM Singers@{FORCE_INDEX=SingersByFirstLastName} AS s
WHERE s.FirstName = "Catalina" AND s.LastName > "M";
```

You can include multiple indexes in a query, though only a single index is supported for each distinct table reference. Example:

```googlesql
SELECT s.SingerId, s.FirstName, s.LastName, s.SingerInfo, c.ConcertDate
FROM Singers@{FORCE_INDEX=SingersByFirstLastName} AS s JOIN
     Concerts@{FORCE_INDEX=ConcertsBySingerId} AS c ON s.SingerId = c.SingerId
WHERE s.FirstName = "Catalina" AND s.LastName > "M";
```

For more information about index directives, see [Specify an index in a SQL statement](https://docs.cloud.google.com/spanner/docs/secondary-indexes#index-directive) .

### Join hints

The following join hints are supported:

| Hint key               | Possible values                                                  | Description                                                                                                                                                                                                                                                                                                                     |
|------------------------|------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `FORCE_JOIN_ORDER`     | `TRUE` `FALSE` (default)                                         | If set to `TRUE` , use the join order that's specified in the query.                                                                                                                                                                                                                                                            |
| `JOIN_METHOD`          | `HASH_JOIN` `APPLY_JOIN` `MERGE_JOIN` `PUSH_BROADCAST_HASH_JOIN` | When implementing a logical join, choose a specific alternative to use for the underlying join method. Learn more in [Join methods](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#join_methods) . To use a HASH join, either use `HASH JOIN` or `JOIN@{JOIN_METHOD=HASH_JOIN}` , but not both. |
| `HASH_JOIN_BUILD_SIDE` | `BUILD_LEFT` `BUILD_RIGHT`                                       | Specifies which side of the hash join is used as the build side. Can only be used with `JOIN_METHOD=HASH_JOIN`                                                                                                                                                                                                                  |
| `BATCH_MODE`           | `TRUE` (default) `FALSE`                                         | Used to disable batched apply join in favor of row-at-a-time apply join. Can only be used with `JOIN_METHOD=APPLY_JOIN` .                                                                                                                                                                                                       |
| `FACTORIZED_MODE`      | `FACTORIZE_LEFT` `FACTORIZE_RIGHT` `FACTORIZE_BOTH`              | Specifies which sides of the join should be factorized (deduplicated) prior to the join. Learn more in [Factorized Mode](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#factorized_mode) .                                                                                                      |
| `HASH_JOIN_EXECUTION`  | `MULTI_PASS` (default) `ONE_PASS`                                | For a hash join, specifies what should be done when the hash table size reaches its memory limit. Can only be used when `JOIN_METHOD=HASH_JOIN` . See [Hash Join Execution](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#hash_join_execution) for more details.                               |

#### Join methods

Join methods are specific implementations of the various logical join types. Some join methods are available only for certain join types. The choice of which join method to use depends on the specifics of your query and of the data being queried. The best way to figure out if a particular join method helps with the performance of your query is to try the method and view the resulting [query execution plan](https://cloud.google.com/spanner/docs/query-execution-plans) . See [Query Execution Operators](https://cloud.google.com/spanner/docs/query-execution-operators) for more details.

| Join Method                | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Operands                                                                                                                                                                                                                                                                                                                                                        |
|----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `HASH_JOIN`                | The hash join operator builds a hash table out of one side (the build side), and probes in the hash table for all the elements in the other side (the probe side).                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Different variants are used for various join types. View the query execution plan for your query to see which variant is used. Read more about the [Hash join operator](https://cloud.google.com/spanner/docs/query-execution-operators#hash-join) .                                                                                                            |
| `APPLY_JOIN`               | The apply join operator gets each item from one side (the input side), and evaluates the subquery on other side (the map side) using the values of the item from the input side.                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Different variants are used for various join types. Cross apply is used for inner join, and outer apply is used for left joins. Read more about the [Cross apply operator](https://cloud.google.com/spanner/docs/query-execution-operators#cross-apply) and [Outer apply operator](https://cloud.google.com/spanner/docs/query-execution-operators#outer-apply) |
| `MERGE_JOIN`               | The merge join operator joins two streams of sorted data. The optimizer adds Sort operators to the plan if the data isn't already providing the required sort property for the given join condition. The engine provides a distributed merge sort by default, which when coupled with merge join may allow for larger joins, potentially avoiding disk spilling and improving scale and latency.                                                                                                                                                                                                                                        | Different variants are used for various join types. View the query execution plan for your query to see which variant is used. Read more about the [Merge join operator](https://cloud.google.com/spanner/docs/query-execution-operators#merge-join) .                                                                                                          |
| `PUSH_BROADCAST_HASH_JOIN` | The push broadcast hash join operator builds a batch of data from the build side of the join. The batch is then sent in parallel to all the local splits of the probe side of the join. On each of the local servers, a hash join is executed between the batch and the local data. This join is most likely to be beneficial when the input can fit within one batch, but isn't strict. Another potential area of benefit is when operations can be distributed to the local servers, such as an aggregation that occurs after a join. A push broadcast hash join can distribute some aggregation where a traditional hash join can't. | Different variants are used for various join types. View the query execution plan for your query to see which variant is used. Read more about the [Push broadcast hash join operator](https://cloud.google.com/spanner/docs/query-execution-operators#push-broadcast-hash-join) .                                                                              |

#### Factorized mode

When you execute a join, multiple rows on one side can match a single row or multiple rows on the other side. This can lead to overhead from repeated join-key comparisons or hashtable probes during execution.

Factorization is a join execution technique that reduces redundant work by deduplicating join-key values on one or both sides before joining them. Deduplication decreases the number of processed rows and eliminates repeated computations without altering the join result. Use the hint values `FACTORIZE_LEFT` , `FACTORIZE_RIGHT` , or `FACTORIZE_BOTH` to explicitly control which join sides are factorized. Factorized mode is supported only for INNER JOINs with equality conditions.

Explicit deduplication can introduce its own overhead, potentially outweighing the benefits of factorized join execution. The performance impact depends on several factors, including the join-key's duplication factor, the chosen join method (hash, apply, or merge), the join cardinality (for example, one-to-many, many-to-one, or many-to-many), and the overall join topology. However, the most benefit is expected for queries with a large number of many-to-many joins, which is typical in graph traversal scenarios. For more guidance on when to apply the factorized execution mode, see [Best practices for tuning Spanner Graph queries](https://docs.cloud.google.com/spanner/docs/graph/best-practices-tuning-queries#use-factorized-execution) .

#### Hash Join Execution

To execute a hash join between two tables, Spanner first scans rows from the build side and loads them into a hash table. Then it scans rows from the probe side, while comparing them against the hash table. If the hash table reaches its memory limit, depending on the value of the `HASH_JOIN_EXECUTION` query hint, the hash join has one of the following behaviors:

- `HASH_JOIN_EXECUTION=MULTI_PASS` (default): The query engine splits the build side table into partitions in a way that the size of a hash table corresponding to each partition is less than the memory size limit. For every partition of the build side table, the probe side is scanned once.
- `HASH_JOIN_EXECUTION=ONE_PASS` : The query engine writes both the build side table and the probe side table to disk in partitions in a way that the hash table of the build side table in each partition is less than the memory limit. The probe side is only scanned once.

### Group hints

The following group hints specify the implementation method for the `GROUP BY` operator:

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th>Hint key</th>
<th>Possible values</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>GROUP_METHOD</code></td>
<td><code>HASH_GROUP</code><br />
| <code>STREAM_GROUP</code></td>
<td><ul>
<li><code>HASH_GROUP</code> : Uses hash-based aggregation. Spanner builds an in-memory hash table to compute aggregates across input rows.</li>
<li><code>STREAM_GROUP</code> : Uses stream-based aggregation. Spanner reads from presorted input and computes aggregates without buffering entire groups in memory. Stream-based aggregation is faster and uses less memory than hash-based aggregation, but requires the input to be sorted on the grouping keys (for example, by using an index).</li>
</ul></td>
</tr>
</tbody>
</table>

**Example**

The following example forces stream-based aggregation for a `GROUP BY` clause:

```googlesql
SELECT SingerId, COUNT(*) AS SongCount
FROM Songs
GROUP @{GROUP_METHOD=STREAM_GROUP} BY SingerId;
```

### Graph hints

Hints are supported for graphs. For more information, see [Graph hints](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/graph-query-statements#graph_hints) .

## Value tables

In addition to standard SQL *tables* , GoogleSQL supports *value tables* . In a value table, rather than having rows made up of a list of columns, each row is a single value of a specific type, and there are no column names.

The following example uses a `SELECT AS VALUE` subquery to produce a value table of `STRUCT` values. The outer `SELECT *` query unpacks the struct fields into columns `a` and `b` :

```googlesql
SELECT * FROM (SELECT AS VALUE STRUCT(123 AS a, FALSE AS b))

/*-----+-------+
 | a   | b     |
 +-----+-------+
 | 123 | FALSE |
 +-----+-------*/
```

Value tables often, though not exclusively, contain values of compound data types. A value table can consist of any supported GoogleSQL data type, although value tables consisting of scalar types occur less frequently than structs.

### Value table support and limitations

Spanner doesn't support value tables as base tables in database schemas, and a top-level query can't return a value table.

Value tables can also occur as the output of the [`UNNEST`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#unnest_operator) operator or a [subquery](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/subqueries) . The [`WITH` clause](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#with_clause) introduces a value table if the subquery used produces a value table.

In contexts that expect a query with exactly one column, you can use a query that produces a value table instead. For example, scalar and array [subqueries](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/subqueries) normally require a single-column query, but in GoogleSQL, they also accept a query that produces a value table.

### Use a set operation on a value table

In set operations such as `UNION ALL` , you can combine a query that returns a regular table with a query that returns a value table. The regular table must have a single column whose type matches, or shares a common [supertype](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/conversion_rules#supertypes) with, the value table's type. The first input query determines whether the result is a value table or a regular table.

## Appendix A: examples with sample data

These examples include statements which perform queries on the [`Roster`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#roster_table) and [`TeamMascot`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#teammascot_table) , and [`PlayerStats`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#playerstats_table) tables.

### Sample tables

The following tables are used to illustrate the behavior of different query clauses in this reference.

#### Roster table

The `Roster` table includes a list of player names ( `LastName` ) and the unique ID assigned to their school ( `SchoolID` ). It looks like this:

```googlesql
/*-----------------------+
 | LastName   | SchoolID |
 +-----------------------+
 | Adams      | 50       |
 | Buchanan   | 52       |
 | Coolidge   | 52       |
 | Davis      | 51       |
 | Eisenhower | 77       |
 +-----------------------*/
```

You can use this `WITH` clause to emulate a temporary table name for the examples in this reference:

```googlesql
WITH Roster AS
 (SELECT 'Adams' as LastName, 50 as SchoolID UNION ALL
  SELECT 'Buchanan', 52 UNION ALL
  SELECT 'Coolidge', 52 UNION ALL
  SELECT 'Davis', 51 UNION ALL
  SELECT 'Eisenhower', 77)
SELECT * FROM Roster
```

#### PlayerStats table

The `PlayerStats` table includes a list of player names ( `LastName` ) and the unique ID assigned to the opponent they played in a given game ( `OpponentID` ) and the number of points scored by the athlete in that game ( `PointsScored` ).

```googlesql
/*----------------------------------------+
 | LastName   | OpponentID | PointsScored |
 +----------------------------------------+
 | Adams      | 51         | 3            |
 | Buchanan   | 77         | 0            |
 | Coolidge   | 77         | 1            |
 | Adams      | 52         | 4            |
 | Buchanan   | 50         | 13           |
 +----------------------------------------*/
```

You can use this `WITH` clause to emulate a temporary table name for the examples in this reference:

```googlesql
WITH PlayerStats AS
 (SELECT 'Adams' as LastName, 51 as OpponentID, 3 as PointsScored UNION ALL
  SELECT 'Buchanan', 77, 0 UNION ALL
  SELECT 'Coolidge', 77, 1 UNION ALL
  SELECT 'Adams', 52, 4 UNION ALL
  SELECT 'Buchanan', 50, 13)
SELECT * FROM PlayerStats
```

#### TeamMascot table

The `TeamMascot` table includes a list of unique school IDs ( `SchoolID` ) and the mascot for that school ( `Mascot` ).

```googlesql
/*---------------------+
 | SchoolID | Mascot   |
 +---------------------+
 | 50       | Jaguars  |
 | 51       | Knights  |
 | 52       | Lakers   |
 | 53       | Mustangs |
 +---------------------*/
```

You can use this `WITH` clause to emulate a temporary table name for the examples in this reference:

```googlesql
WITH TeamMascot AS
 (SELECT 50 as SchoolID, 'Jaguars' as Mascot UNION ALL
  SELECT 51, 'Knights' UNION ALL
  SELECT 52, 'Lakers' UNION ALL
  SELECT 53, 'Mustangs')
SELECT * FROM TeamMascot
```

### `GROUP BY` clause

Example:

```googlesql
SELECT LastName, SUM(PointsScored)
FROM PlayerStats
GROUP BY LastName;
```

| LastName | SUM |
|----------|-----|
| Adams    | 7   |
| Buchanan | 13  |
| Coolidge | 1   |

### `UNION`

The `UNION` operator combines the result sets of two or more `SELECT` statements by pairing columns from the result set of each `SELECT` statement and vertically concatenating them.

Example:

```googlesql
SELECT Mascot AS X, SchoolID AS Y
FROM TeamMascot
UNION ALL
SELECT LastName, PointsScored
FROM PlayerStats;
```

Results:

| X        | Y   |
|----------|-----|
| Jaguars  | 50  |
| Knights  | 51  |
| Lakers   | 52  |
| Mustangs | 53  |
| Adams    | 3   |
| Buchanan | 0   |
| Coolidge | 1   |
| Adams    | 4   |
| Buchanan | 13  |

### `INTERSECT`

This query returns the last names that are present in both Roster and PlayerStats.

```googlesql
SELECT LastName
FROM Roster
INTERSECT ALL
SELECT LastName
FROM PlayerStats;
```

Results:

| LastName |
|----------|
| Adams    |
| Coolidge |
| Buchanan |

### `EXCEPT`

The query below returns last names in Roster that are **not** present in PlayerStats.

```googlesql
SELECT LastName
FROM Roster
EXCEPT DISTINCT
SELECT LastName
FROM PlayerStats;
```

Results:

| LastName   |
|------------|
| Eisenhower |
| Davis      |

Reversing the order of the `SELECT` statements will return last names in PlayerStats that are **not** present in Roster:

```googlesql
SELECT LastName
FROM PlayerStats
EXCEPT DISTINCT
SELECT LastName
FROM Roster;
```

Results:

```googlesql
(empty)
```
