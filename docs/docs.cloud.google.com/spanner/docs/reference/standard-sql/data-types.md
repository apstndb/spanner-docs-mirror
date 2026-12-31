---
name: documents/docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types
uri: https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types
title: Data types in GoogleSQL
description: Review GoogleSQL data types in Spanner, including value ranges, valid column and key types, storage size, and ordering and comparison rules.
data_source: docs.cloud.google.com
---

This page provides an overview of all GoogleSQL for Spanner data types, including information about their value domains. For information on data type literals and constructors, see [Lexical structure and syntax](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/lexical#literals) .

## Data type list

| Name                                                                                                                      | Summary                                                                                                                                                                                                                                                                                                      |
|---------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Array type](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#array_type)                     | An ordered list of zero or more elements of any non-array type. SQL type name: `ARRAY`                                                                                                                                                                                                                       |
| [Boolean type](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#boolean_type)                 | A value that can be either `TRUE` or `FALSE` . SQL type name: `BOOL` SQL aliases: `BOOLEAN`                                                                                                                                                                                                                  |
| [Bytes type](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#bytes_type)                     | Variable-length binary data. SQL type name: `BYTES`                                                                                                                                                                                                                                                          |
| [Date type](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#date_type)                       | A Gregorian calendar date, independent of time zone. SQL type name: `DATE`                                                                                                                                                                                                                                   |
| [Enum type](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#enum_type)                       | Named type that enumerates a list of possible values. SQL type name: `ENUM`                                                                                                                                                                                                                                  |
| [Graph element type](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#graph_element_type)     | An element in a property graph. Can be a `GRAPH_NODE` or `GRAPH_EDGE` . SQL type name: `GRAPH_ELEMENT`                                                                                                                                                                                                       |
| [Graph path type](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#graph_path_type)           | A path in a property graph. SQL type name: `GRAPH_PATH`                                                                                                                                                                                                                                                      |
| [Interval type](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#interval_type)               | A duration of time, without referring to any specific point in time. SQL type name: `INTERVAL`                                                                                                                                                                                                               |
| [JSON type](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#json_type)                       | Represents JSON, a lightweight data-interchange format. SQL type name: `JSON`                                                                                                                                                                                                                                |
| [Numeric types](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#numeric_types)               | A numeric value. Several types are supported. A 64-bit integer. SQL type name: `INT64` A decimal value with precision of 38 digits. SQL type name: `NUMERIC` An approximate single precision numeric value. SQL type name: `FLOAT32` An approximate double precision numeric value. SQL type name: `FLOAT64` |
| [Protocol buffer type](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#protocol_buffer_type) | A protocol buffer. SQL type name: `PROTO`                                                                                                                                                                                                                                                                    |
| [String type](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#string_type)                   | Variable-length character data. SQL type name: `STRING`                                                                                                                                                                                                                                                      |
| [Struct type](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#struct_type)                   | Container of ordered fields. SQL type name: `STRUCT`                                                                                                                                                                                                                                                         |
| [Timestamp type](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#timestamp_type)             | A timestamp value represents an absolute point in time, independent of any time zone or convention such as daylight saving time (DST). SQL type name: `TIMESTAMP`                                                                                                                                            |
| [Tokenlist type](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#tokenlist_type)             | A list of zero or more tokens. SQL type name: `TOKENLIST`                                                                                                                                                                                                                                                    |
| [UUID type](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#uuid_type)                       | A universally unique identifier (UUID) represented as a 128-bit number. SQL type name: `UUID`                                                                                                                                                                                                                |

## Data type properties

When you store and query data, the following properties apply to data types.

### Nullable data types

All data types are nullable, which means that `NULL` is a valid value.

### Orderable data types

Expressions of orderable data types can be used in an `ORDER BY` clause. Applies to all data types except for:

- `ARRAY`
- `PROTO`
- `STRUCT`
- `TOKENLIST`
- `GRAPH_ELEMENT`
- `GRAPH_PATH`

#### Ordering `NULL` s

In the context of the `ORDER BY` clause, `NULL` s are the minimum possible value; that is, `NULL` s appear first in `ASC` sorts and last in `DESC` sorts.

To learn more about using `ASC` and `DESC` , see the [`ORDER BY` clause](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#order_by_clause) .

#### Ordering floating points

Floating point values are sorted in this order, from least to greatest:

1.  `NULL`
2.  `NaN` — All `NaN` values are considered equal when sorting.
3.  `-inf`
4.  Negative numbers
5.  0 or -0 — All zero values are considered equal when sorting.
6.  Positive numbers
7.  `+inf`

### Groupable data types

Groupable data types can generally appear in an expression following `GROUP BY` and `DISTINCT` . All data types are supported except for:

- `PROTO`
- `TOKENLIST`
- `ARRAY`
- `STRUCT`
- `GRAPH_PATH`

#### Grouping with floating point types

Groupable floating point types can appear in an expression following `GROUP BY` and `DISTINCT` .

Special floating point values are grouped in the following way, including both grouping done by a `GROUP BY` clause and grouping done by the `DISTINCT` keyword:

- `NULL`
- `NaN` — All `NaN` values are considered equal when grouping.
- `-inf`
- 0 or -0 — All zero values are considered equal when grouping.
- `+inf`

### Comparable data types

Values of the same comparable data type can be compared to each other. All data types are supported except for:

- `PROTO`
- `TOKENLIST`

Notes:

- Equality comparisons for array data types are supported as long as the element types are the same, and the element types are comparable. Less than and greater than comparisons aren't supported.
- Equality comparisons for structs are supported field by field, in field order. Field names are ignored. Less than and greater than comparisons aren't supported.
- Equality comparisons for graph elements are supported. Less than and greater than comparisons aren't supported.
- Equality comparisons for graph paths are supported. Less than and greater than comparisons aren't supported.
- All types that support comparisons can be used in a `JOIN` condition. For more information about join conditions, see [Join operation](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#join_types) .

## Spanner data type rules

The following sections describe column type rules and storage sizes for data types in Spanner tables and indexes.

### Valid column types

All data types are valid column types, except for:

- `STRUCT`
- `INTERVAL`
- `GRAPH_ELEMENT`
- `GRAPH_PATH`

### Valid key column types

All data types are valid key column types for primary keys, foreign keys, and secondary indexes, except for:

- `FLOAT32`
- `ARRAY`
- `JSON`
- `STRUCT`
- `PROTO`
- `INTERVAL`
- `GRAPH_ELEMENT`
- `GRAPH_PATH`
- `TOKENLIST`

`NaN` values aren't allowed in `FLOAT64` key columns.

### Storage size for data types

Each data type includes 8 bytes of storage overhead, in addition to the following values:

- `ARRAY` : The sum of the size of its elements.
- `BOOL` : 1 byte.
- `BYTES` : The number of bytes.
- `DATE` : 4 bytes.
- `ENUM` : 4 bytes.
- `FLOAT32` : 4 bytes.
- `FLOAT64` : 8 bytes.
- `INT64` : 8 bytes.
- `JSON` : The number of bytes in UTF-8 encoding of the JSON-formatted string equivalent after canonicalization.
- `NUMERIC` : A function of both the precision and scale of the value being stored. The value `0` is stored as 1 byte. The storage size for all other values varies between 6 and 22 bytes.
- `PROTO` : The number of bytes in the serialized protocol buffer.
- `STRING` : The number of bytes in its UTF-8 encoding.
- `TIMESTAMP` : 12 bytes.
- `UUID` : 16 bytes.

## Array type

| Name    | Description                                                     |
|---------|-----------------------------------------------------------------|
| `ARRAY` | An ordered list of zero or more elements of any non-array type. |

Elements in an array must share the same type.

Arrays of arrays aren't allowed. Queries that would produce an array of arrays return an error. Instead, a struct must be inserted between the arrays using the `SELECT AS STRUCT` construct.

To learn more about the literal representation of an array type, see [Array literals](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/lexical#array_literals) .

To learn more about using arrays in GoogleSQL, see [Work with arrays](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/arrays#constructing_arrays) .

### `NULL` s and the array type

An empty array and a `NULL` array are two distinct values. Arrays can contain `NULL` elements.

### Declare an array type

```googlesql
ARRAY<T>
```

Array types are declared using the angle brackets ( `<` and `>` ). The type of the elements of an array can be arbitrarily complex with the exception that an array can't directly contain another array.

To declare an array of protocol buffers, set `T` to the name of the [protocol buffer type](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#protocol_buffer_type) , the same name that you use for a single protocol buffer. For example, `ARRAY<googlesql.examples.music.Chart>` declares an array of `googlesql.examples.music.Chart` protocol buffers. Don't wrap the name in `PROTO<...>` . You refer to a protocol buffer type by its own name, so `ARRAY<PROTO<googlesql.examples.music.Chart>>` produces a syntax error.

**Examples**

| Type declaration                                               | Meaning                                                                                                                                      |
|----------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| `ARRAY<INT64>`                                                 | Simple array of 64-bit integers.                                                                                                             |
| `ARRAY<STRUCT<INT64, INT64>>`                                  | An array of structs, each of which contains two 64-bit integers.                                                                             |
| `ARRAY<googlesql.examples.music.Chart>`                        | An array of protocol buffers, each of type `googlesql.examples.music.Chart` .                                                                |
| `ARRAY<PROTO<googlesql.examples.music.Chart>>` (not supported) | Invalid. Use the protocol buffer name directly, without `PROTO<...>` . See the previous row.                                                 |
| `ARRAY<ARRAY<INT64>>` (not supported)                          | Invalid. Arrays can't contain arrays. See the next row.                                                                                      |
| `ARRAY<STRUCT<ARRAY<INT64>>>`                                  | An array of arrays of 64-bit integers. Notice that there is a struct between the two arrays because arrays can't hold other arrays directly. |

### Construct an array

You can construct an array using array literals or array functions.

#### Use array literals

You can build an array literal in GoogleSQL using brackets ( `[` and `]` ). Each element in an array is separated by a comma.

```googlesql
SELECT [1, 2, 3] AS numbers;

SELECT ["apple", "pear", "orange"] AS fruit;

SELECT [true, false, true] AS booleans;
```

You can also create arrays from any expressions that have compatible types. For example:

```googlesql
SELECT [a, b, c]
FROM
  (SELECT 5 AS a,
          37 AS b,
          406 AS c);

SELECT [a, b, c]
FROM
  (SELECT CAST(5 AS INT64) AS a,
          CAST(37 AS FLOAT64) AS b,
          406 AS c);
```

Notice that the second example contains three expressions: one that returns an `INT64` , one that returns a `FLOAT64` , and one that declares a literal. This expression works because all three expressions share `FLOAT64` as a supertype.

To declare a specific data type for an array, use angle brackets ( `<` and `>` ). For example:

```googlesql
SELECT ARRAY<FLOAT64>[1, 2, 3] AS floats;
```

Arrays of most data types, such as `INT64` or `STRING` , don't require that you declare them first.

```googlesql
SELECT [1, 2, 3] AS numbers;
```

You can write an empty array of a specific type using `ARRAY<type>[]` . You can also write an untyped empty array using `[]` , in which case GoogleSQL attempts to infer the array type from the surrounding context. If GoogleSQL can't infer a type, the default type `ARRAY<INT64>` is used.

#### Use generated values

You can also construct an `ARRAY` with generated values.

##### Generate arrays of integers

[`GENERATE_ARRAY`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/array_functions#generate_array) generates an array of values from a starting and ending value and a step value. For example, the following query generates an array that contains all of the odd integers from 11 to 33, inclusive:

```googlesql
SELECT GENERATE_ARRAY(11, 33, 2) AS odds;

/*--------------------------------------------------+
 | odds                                             |
 +--------------------------------------------------+
 | [11, 13, 15, 17, 19, 21, 23, 25, 27, 29, 31, 33] |
 +--------------------------------------------------*/
```

You can also generate an array of values in descending order by giving a negative step value:

```googlesql
SELECT GENERATE_ARRAY(21, 14, -1) AS countdown;

/*----------------------------------+
 | countdown                        |
 +----------------------------------+
 | [21, 20, 19, 18, 17, 16, 15, 14] |
 +----------------------------------*/
```

##### Generate arrays of dates

[`GENERATE_DATE_ARRAY`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/array_functions#generate_date_array) generates an array of `DATE` s from a starting and ending `DATE` and a step `INTERVAL` .

You can generate a set of `DATE` values using `GENERATE_DATE_ARRAY` . For example, this query returns the current `DATE` and the following `DATE` s at 1 `WEEK` intervals up to and including a later `DATE` :

```googlesql
SELECT
  GENERATE_DATE_ARRAY('2017-11-21', '2017-12-31', INTERVAL 1 WEEK)
    AS date_array;

/*--------------------------------------------------------------------------+
 | date_array                                                               |
 +--------------------------------------------------------------------------+
 | [2017-11-21, 2017-11-28, 2017-12-05, 2017-12-12, 2017-12-19, 2017-12-26] |
 +--------------------------------------------------------------------------*/
```

## Boolean type

| Name             | Description                                                                           |
|------------------|---------------------------------------------------------------------------------------|
| `BOOL` `BOOLEAN` | Boolean values are represented by the keywords `TRUE` and `FALSE` (case-insensitive). |

`BOOLEAN` is an alias for `BOOL` .

Boolean values are sorted in this order, from least to greatest:

1.  `NULL`
2.  `FALSE`
3.  `TRUE`

## Bytes type

| Name    | Description                  |
|---------|------------------------------|
| `BYTES` | Variable-length binary data. |

You can't use `STRING` and `BYTES` data types interchangeably. For more information about shared functions and casting between `STRING` and `BYTES` , see [String type](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#string_type) .

You can convert a base64-encoded `STRING` expression into the `BYTES` format using the [`FROM_BASE64` function](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/string_functions#from_base64) . You can also convert a sequence of `BYTES` into a base64-encoded `STRING` expression using the [`TO_BASE64` function](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/string_functions#to_base64) .

To learn more about the literal representation of a bytes type, see [Bytes literals](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/lexical#string_and_bytes_literals) .

## Date type

| Name   | Range                     |
|--------|---------------------------|
| `DATE` | 0001-01-01 to 9999-12-31. |

A date value represents a Gregorian calendar date, independent of time zone. A date value doesn't correspond to a specific 24-hour period. When you interpret a date value in different time zones, the value covers a different time span in each. During daylight saving time (DST) transitions, a day might also be shorter or longer than 24 hours. To represent an absolute point in time, use a [timestamp](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#timestamp_type) .

### Canonical format

```googlesql
YYYY-[M]M-[D]D
```

- `YYYY` : Four-digit year.
- `[M]M` : One or two digit month.
- `[D]D` : One or two digit day.

To learn more about the literal representation of a date type, see [Date literals](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/lexical#date_literals) .

## Enum type

| Name   | Description                                                 |
|--------|-------------------------------------------------------------|
| `ENUM` | Named type that maps string constants to integer constants. |

An enum is a named type that enumerates a list of possible values, each of which contains:

- An integer value: Integers are used for comparison and ordering enum values. There is no requirement that these integers start at zero or that they be contiguous.
- A string value for its name: Strings are case sensitive. In the case of protocol buffer open enums, this name is optional.
- Optional alias values: One or more additional string values that act as aliases.

Enum values are referenced using their integer value or their string value. You reference an enum type, such as when using CAST, by using its fully qualified name.

You must define the `ENUM` type in a protocol buffer file and declare it in the `CREATE PROTO BUNDLE` statement.

You can't create new enum types using GoogleSQL.

To learn more about the literal representation of an enum type, see [Enum literals](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/lexical#enum_literals) .

## Graph element type

| Name            | Description                     |
|-----------------|---------------------------------|
| `GRAPH_ELEMENT` | An element in a property graph. |

A variable with a `GRAPH_ELEMENT` type is produced by a graph query. The generated type has this format:

```googlesql
GRAPH_ELEMENT<T>
```

A graph element is either a node or an edge, representing data from a matching node or edge table based on its label. Each graph element holds a set of properties that can be accessed with a case-insensitive name, similar to fields of a struct.

Graph elements with dynamic properties enabled can store properties beyond those defined in the schema. A schema change isn't needed to manage dynamic properties because the property names and values are based on the input column's values. You can access dynamic properties with their names in the same way as defined properties. For information about how to model dynamic properties, see [dynamic properties definition](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/graph-schema-statements#dynamic_properties_definition) .

If a graph element has dynamic properties enabled, the [field access operator](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/operators#field_access_operator) returns `JSON` for any property that isn't defined in the schema. If no dynamic property with that name exists, the operator returns SQL `NULL` .

> **Note:** Names uniquely identify all properties in a graph element, case-insensitively. A defined property takes precedence over any dynamic property when their names conflict.

**Example**

In the following example, `n` represents a graph element in the [`FinGraph`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/graph-schema-statements#fin_graph) property graph:

```googlesql
GRAPH FinGraph
MATCH (n:Person)
RETURN n.name
```

## Graph path type

| Name         | Description                 |
|--------------|-----------------------------|
| `GRAPH_PATH` | A path in a property graph. |

The graph path data type represents a sequence of nodes interleaved with edges and has this format:

```googlesql
GRAPH_PATH<NODE_TYPE, EDGE_TYPE>
```

You can construct a graph path with the [`PATH`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/graph-gql-functions#path) function or when you create a [path variable](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/graph-patterns#graph_pattern_definition) in a graph pattern.

## Interval type

| Name       | Range                                                           |
|------------|-----------------------------------------------------------------|
| `INTERVAL` | -10000-0 -3660000 -87840000:0:0 to 10000-0 3660000 87840000:0:0 |

An `INTERVAL` object represents duration or amount of time, without referring to any specific point in time.

##### Canonical format

```googlesql
[sign]Y-M [sign]D [sign]H:M:S[.F]
```

- `sign` : `+` or `-`
- `Y` : Year
- `M` : Month
- `D` : Day
- `H` : Hour
- `M` : Minute
- `S` : Second
- `[.F]` : Up to nine fractional digits (nanosecond precision)

To learn more about the literal representation of an interval type, see [Interval literals](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/lexical#interval_literals) .

### Constructing an interval

You can construct an interval with an interval literal that supports a [single datetime part](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#single_datetime_part_interval) or a [datetime part range](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#range_datetime_part_interval) .

#### Construct an interval with a single datetime part

```googlesql
INTERVAL step_size step_unit
```

You can construct an `INTERVAL` object with an `INT64` expression and one [interval-supported datetime part](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#interval_datetime_parts) . For example:

```googlesql
-- 1 year, 0 months, 0 days, 0 hours, 0 minutes, and 0 seconds (1-0 0 0:0:0)
INTERVAL 1 YEAR
INTERVAL 4 QUARTER
INTERVAL 12 MONTH

-- 0 years, 3 months, 0 days, 0 hours, 0 minutes, and 0 seconds (0-3 0 0:0:0)
INTERVAL 1 QUARTER
INTERVAL 3 MONTH

-- 0 years, 0 months, 42 days, 0 hours, 0 minutes, and 0 seconds (0-0 42 0:0:0)
INTERVAL 6 WEEK
INTERVAL 42 DAY

-- 0 years, 0 months, 0 days, 25 hours, 0 minutes, and 0 seconds (0-0 0 25:0:0)
INTERVAL 25 HOUR
INTERVAL 1500 MINUTE
INTERVAL 90000 SECOND

-- 0 years, 0 months, 0 days, 1 hours, 30 minutes, and 0 seconds (0-0 0 1:30:0)
INTERVAL 90 MINUTE

-- 0 years, 0 months, 0 days, 0 hours, 1 minutes, and 30 seconds (0-0 0 0:1:30)
INTERVAL 90 SECOND

-- 0 years, 0 months, -5 days, 0 hours, 0 minutes, and 0 seconds (0-0 -5 0:0:0)
INTERVAL -5 DAY
```

For additional examples, see [Interval literals](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/lexical#interval_literal_single) .

#### Construct an interval with a datetime part range

```googlesql
INTERVAL datetime_parts_string starting_datetime_part TO ending_datetime_part
```

You can construct an `INTERVAL` object with a `STRING` that contains the datetime parts that you want to include, a starting datetime part, and an ending datetime part. The resulting `INTERVAL` object only includes datetime parts in the specified range.

You can use one of the following formats with the [interval-supported datetime parts](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#interval_datetime_parts) :

| Datetime part string | Datetime parts     | Example                                      |
|----------------------|--------------------|----------------------------------------------|
| `Y-M`                | `YEAR TO MONTH`    | `INTERVAL '2-11' YEAR TO MONTH`              |
| `Y-M D`              | `YEAR TO DAY`      | `INTERVAL '2-11 28' YEAR TO DAY`             |
| `Y-M D H`            | `YEAR TO HOUR`     | `INTERVAL '2-11 28 16' YEAR TO HOUR`         |
| `Y-M D H:M`          | `YEAR TO MINUTE`   | `INTERVAL '2-11 28 16:15' YEAR TO MINUTE`    |
| `Y-M D H:M:S`        | `YEAR TO SECOND`   | `INTERVAL '2-11 28 16:15:14' YEAR TO SECOND` |
| `M D`                | `MONTH TO DAY`     | `INTERVAL '11 28' MONTH TO DAY`              |
| `M D H`              | `MONTH TO HOUR`    | `INTERVAL '11 28 16' MONTH TO HOUR`          |
| `M D H:M`            | `MONTH TO MINUTE`  | `INTERVAL '11 28 16:15' MONTH TO MINUTE`     |
| `M D H:M:S`          | `MONTH TO SECOND`  | `INTERVAL '11 28 16:15:14' MONTH TO SECOND`  |
| `D H`                | `DAY TO HOUR`      | `INTERVAL '28 16' DAY TO HOUR`               |
| `D H:M`              | `DAY TO MINUTE`    | `INTERVAL '28 16:15' DAY TO MINUTE`          |
| `D H:M:S`            | `DAY TO SECOND`    | `INTERVAL '28 16:15:14' DAY TO SECOND`       |
| `H:M`                | `HOUR TO MINUTE`   | `INTERVAL '16:15' HOUR TO MINUTE`            |
| `H:M:S`              | `HOUR TO SECOND`   | `INTERVAL '16:15:14' HOUR TO SECOND`         |
| `M:S`                | `MINUTE TO SECOND` | `INTERVAL '15:14' MINUTE TO SECOND`          |

For example:

```googlesql
-- 0 years, 8 months, 20 days, 17 hours, 0 minutes, and 0 seconds (0-8 20 17:0:0)
INTERVAL '8 20 17' MONTH TO HOUR

-- 0 years, 8 months, -20 days, 17 hours, 0 minutes, and 0 seconds (0-8 -20 17:0:0)
INTERVAL '8 -20 17' MONTH TO HOUR
```

For additional examples, see [Interval literals](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/lexical#interval_literal_range) .

#### Interval-supported date and time parts

You can use the following date parts to construct an interval:

- `YEAR` : Number of years, `Y` .
- `QUARTER` : Number of quarters; each quarter is converted to `3` months, `M` .
- `MONTH` : Number of months, `M` . Each `12` months is converted to `1` year.
- `WEEK` : Number of weeks; Each week is converted to `7` days, `D` .
- `DAY` : Number of days, `D` .

You can use the following time parts to construct an interval:

- `HOUR` : Number of hours, `H` .
- `MINUTE` : Number of minutes, `M` . Each `60` minutes is converted to `1` hour.
- `SECOND` : Number of seconds, `S` . Each `60` seconds is converted to `1` minute. Can include up to nine fractional digits (nanosecond precision).
- `MILLISECOND` : Number of milliseconds.
- `MICROSECOND` : Number of microseconds.
- `NANOSECOND` : Number of nanoseconds.

## JSON type

| Name   | Description                                             |
|--------|---------------------------------------------------------|
| `JSON` | Represents JSON, a lightweight data-interchange format. |

Expect these canonicalization behaviors when creating a value of JSON type:

- Booleans, strings, and nulls are preserved exactly.
- Whitespace characters aren't preserved.
- A JSON value can store integers in the range of -9,223,372,036,854,775,808 (minimum signed 64-bit integer) to 18,446,744,073,709,551,615 (maximum unsigned 64-bit integer) and floating point numbers within a domain of `FLOAT64` .
- The order of elements in an array is preserved exactly.
- Object members are sorted lexicographically by key.
- If an object has duplicate keys, the first key that's found is preserved.
- Up to 80 levels can be nested.
- The original formatting of a JSON number might not be preserved.

JSON values can't contain comments. A query or transaction that includes a JSON value with comments fails.

To learn more about the literal representation of a JSON type, see [JSON literals](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/lexical#json_literals) .

### Comparison and sorting

You can compare JSON types for equality and ordering. You can also use JSON types in a `GROUP BY` and `ORDER BY` clause.

When comparing JSON values of different types, the following relations apply: `NULL` (JSON null) \< `STRING` \< `NUMBER` \< `BOOLEAN` \< `ARRAY` \< `OBJECT` .

When comparing JSON values of the same type, the following rules apply:

- **Objects:** Compared pairwise with lexicographical key string order. Key-value pairs are extracted from both objects, sorted internally by key, and then compared pairwise in key order. The comparison proceeds first by the key and then by its value. The first pair that differs determines the order. If one object's sorted pairs form a prefix of the other's, the object with more pairs is considered greater.
- **Arrays:** Compared element by element from the beginning. The first pair of elements that differ determines the order. If one array's elements form a prefix of the other's, the longer array is considered greater.
- **Booleans:** `true` is considered greater than `false` .
- **Numbers:** Compared using standard mathematical numeric comparison.
- **Strings:** Compared using standard lexicographical string comparison.
- **Nulls:** All JSON null values are considered equal to each other and less than any other non-null JSON value.

You can also compare `JSON` values with non- `JSON` values. When you do this, GoogleSQL implicitly coerces the non- `JSON` value to `JSON` (as if using `CAST` to `JSON` ) before performing the comparison.

#### Implicit coercion for equality comparison

GoogleSQL supports implicit coercion to `JSON` for the following equality operators:

- `=` (equal)
- `!=` (not equal)
- `IN` (list-based)

For the `IN` operator, GoogleSQL only supports the list-based syntax: `json_expression IN (expression1, expression2, ..., expressionN)` . The first operand must be a `JSON` expression. GoogleSQL coerces the subsequent expressions to `JSON` if they are supported types.

Supported non-JSON types for equality coercion include:

- Scalars: [`BOOL`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#boolean_type) , [numeric types](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#numeric_types) , `DATE` , `TIMESTAMP` , `UUID` , `STRING` , `ENUM` , and `BYTES` .
- Non-scalars: `ARRAY` (if their element types are supported).

#### Implicit coercion for ordering

GoogleSQL supports implicit coercion to `JSON` for the following ordering operators:

- `<` (less than)
- `<=` (less than or equal to)
- `>` (greater than)
- `>=` (greater than or equal to)
- `BETWEEN`

For the `BETWEEN` operator, the first operand must be a `JSON` expression, for example, `json_col BETWEEN 1 AND 10` .

Supported non-JSON types for ordering coercion include:

- Scalars: [`BOOL`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#boolean_type) , [numeric types](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#numeric_types) , `DATE` , `TIMESTAMP` , `UUID` , and `STRING` .
- Non-scalars: `ARRAY` (if its element type is supported).

`BYTES` and `ENUM` types aren't supported for ordering coercion because they don't preserve order when cast to JSON.

## Numeric types

Numeric types include the following types:

- `INT64`
- `NUMERIC`
- `FLOAT32`
- `FLOAT64`

### Integer type

Integers are numeric values that don't have fractional components.

| Name    | Range                                                   |
|---------|---------------------------------------------------------|
| `INT64` | -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 |

To learn more about the literal representation of an integer type, see [Integer literals](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/lexical#integer_literals) .

### Decimal type

Decimal type values are numeric values with fixed decimal precision and scale. Precision is the number of digits that the number contains. Scale is how many of these digits appear after the decimal point.

This type can represent decimal fractions exactly, and is suitable for financial calculations.

| Name      | Precision, scale, and range                                                                                                                                                      |
|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `NUMERIC` | Precision: 38 Scale: 9 Minimum value greater than 0 that can be handled: 1e-9 Min: -9.9999999999999999999999999999999999999E+28 Max: 9.9999999999999999999999999999999999999E+28 |

To learn more about the literal representation of a `NUMERIC` type, see [`NUMERIC` literals](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/lexical#numeric_literals) .

### Floating point types

Floating point values are approximate numeric values with fractional components.

| Name      | Description                                    |
|-----------|------------------------------------------------|
| `FLOAT32` | Single precision (approximate) numeric values. |
| `FLOAT64` | Double precision (approximate) numeric values. |

To learn more about the literal representation of a floating point type, see [Floating point literals](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/lexical#floating_point_literals) .

#### Floating point semantics

When you work with floating point numbers, you need to consider special non-numeric values: `NaN` and `+/-inf` .

> **Note:** Format the floating point special values as `Infinity` , `-Infinity` , and `NaN` when using the Spanner REST and RPC APIs, as documented in [TypeCode (REST)](https://docs.cloud.google.com/spanner/docs/reference/rest/v1/ResultSetMetadata#TypeCode) and [TypeCode (RPC)](https://docs.cloud.google.com/spanner/docs/reference/rpc/google.spanner.v1#google.spanner.v1.TypeCode) . The literals `+inf` , `-inf` , and `nan` aren't supported in the Spanner REST and RPC APIs.

Arithmetic operators provide standard IEEE-754 behavior for all finite input values that produce finite output and for all operations for which at least one input is non-finite.

Function calls and operators return an overflow error if the input is finite but the output would be non-finite. If the input contains non-finite values, the output can be non-finite. In general, functions don't introduce `NaN` or `+/-inf` values. However, specific functions such as `IEEE_DIVIDE` can return non-finite values on finite input. All such cases are noted explicitly in [Mathematical functions](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/mathematical_functions) .

Floating point values are approximations.

- The binary format used to represent floating point values can only represent a subset of the numbers between the most positive number and most negative number in the value range. This representation enables efficient handling of a much larger range than would be possible otherwise. Numbers that aren't exactly representable are approximated by using a close value instead. For example, `0.1` can't be represented as an integer scaled by a power of `2` . When this value is displayed as a string, it's rounded to a limited number of digits, and the value approximating `0.1` might appear as `"0.1"` , hiding the fact that the value isn't precise. In other situations, the approximation can be visible.
- Summation of floating point values might produce surprising results because of [limited precision](https://en.wikipedia.org/wiki/Floating-point_arithmetic#Accuracy_problems) . For example, `(1e30 + 1) - 1e30 = 0` , while `(1e30 - 1e30) + 1 = 1.0` . This is because the floating point value doesn't have enough precision to represent `(1e30 + 1)` , and the result is rounded to `1e30` . This example also shows that the result of the `SUM` aggregate function of floating point values depends on the order in which the values are accumulated. Because this order isn't deterministic, the `SUM` result might not be deterministic. Two executions of the same query on the same tables might produce different results.
- If this imprecision matters for your use case, use a [decimal type](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#decimal_types) instead.

##### Mathematical function examples

| Left term                                   | Operator | Right term              | Returns                |
|---------------------------------------------|----------|-------------------------|------------------------|
| Any non- `NULL` value                       | `+`      | `NaN`                   | `NaN`                  |
| 1.0                                         | `+`      | `+inf`                  | `+inf`                 |
| 1.0                                         | `+`      | `-inf`                  | `-inf`                 |
| `-inf`                                      | `+`      | `+inf`                  | `NaN`                  |
| Maximum `FLOAT64` value                     | `+`      | Maximum `FLOAT64` value | Overflow error         |
| Smallest positive subnormal `FLOAT64` value | `/`      | 2.0                     | 0.0                    |
| 1.0                                         | `/`      | `0.0`                   | "Divide by zero" error |

Comparison operators provide standard IEEE-754 behavior for floating point input.

##### Comparison operator examples

| Left term             | Operator | Right term            | Returns |
|-----------------------|----------|-----------------------|---------|
| `NaN`                 | `=`      | Any non- `NULL` value | `FALSE` |
| `NaN`                 | `<`      | Any non- `NULL` value | `FALSE` |
| Any non- `NULL` value | `<`      | `NaN`                 | `FALSE` |
| -0.0                  | `=`      | 0.0                   | `TRUE`  |
| -0.0                  | `<`      | 0.0                   | `FALSE` |

For more information about how these values are ordered and grouped, see [Ordering floating points](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#orderable_floating_points) and [Grouping with floating point types](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#grouping_with_floating_point_types) .

## Protocol buffer type

| Name    | Description                     |
|---------|---------------------------------|
| `PROTO` | An instance of protocol buffer. |

Protocol buffers provide structured data types with a defined serialization format and cross-language support libraries. Protocol buffer message types can contain optional, required, or repeated fields, including nested messages. For more information, see the [Protocol Buffers Developer Guide](https://protobuf.dev/overview/) .

Protocol buffer message types behave similarly to [struct types](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#struct_type) , and support similar operations like reading field values by name. Protocol buffer types are always named types, and can be referred to by their fully qualified protocol buffer name (that is, `package.ProtoName` ). Protocol buffers support some additional behavior beyond structs, like default field values, use as a column type, and presence checks for optional fields.

Protocol buffer [enum types](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#enum_type) are also available and can be referenced using the fully qualified enum type name.

To learn more about using protocol buffers in GoogleSQL, see [Work with protocol buffers](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/protocol-buffers) .

### Construct a protocol buffer

You can construct a protocol buffer using the [`NEW`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/operators#new_operator) operator or the [`SELECT AS typename`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#select_as_typename) statement. Regardless of the method that you choose, the resulting protocol buffer is the same.

#### `NEW protocol_buffer {...}`

You can create a protocol buffer using the [`NEW`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/operators#new_operator) operator with a map constructor:

```googlesql
NEW protocol_buffer {
  field_name: literal_or_expression
  field_name { ... }
  repeated_field_name: [literal_or_expression, ... ]
}
```

Where:

- `protocol_buffer` : The full protocol buffer name including the package name.
- `field_name` : The name of a field.
- `literal_or_expression` : The field value.

**Example**

```googlesql
NEW googlesql.examples.astronomy.Planet {
  planet_name: 'Jupiter'
  facts: {
    length_of_day: 9.93
    distance_to_sun: 5.2 * ASTRONOMICAL_UNIT
    has_rings: TRUE
  }
  major_moons: [
    { moon_name: 'Io' },
    { moon_name: 'Europa' },
    { moon_name: 'Ganymede' },
    { moon_name: 'Callisto'}
  ]
  minor_moons: (
    SELECT ARRAY_AGG(moon_name)
    FROM SolarSystemMoons
    WHERE
      planet_name = 'Jupiter'
      AND circumference < 3121
  )
  count_of_space_probe_photos: (
    GALILEO_PHOTOS
    + JUNO_PHOTOS
    + NEW_HORIZONS_PHOTOS
    + CASSINI_PHOTOS
    + ULYSSES_PHOTOS
    + VOYAGER_1_PHOTOS
    + VOYAGER_2_PHOTOS
    + PIONEER_10_PHOTOS
    + PIONEER_11_PHOTOS
  )
}
```

When using this syntax, the following rules apply:

- The field values must be expressions that are implicitly coercible or literal-coercible to the type of the corresponding protocol buffer field.
- Commas between fields are optional.
- A colon is required between field name and values unless the value is a map constructor.
- The `NEW protocol_buffer` prefix is optional if the protocol buffer type can be inferred from the context.
- The type of submessages inside the map constructor can be inferred.

**Examples**

Simple:

```googlesql
SELECT
  key,
  name,
  NEW googlesql.examples.music.Chart { rank: 1 chart_name: '2' }
```

Nested messages and arrays:

```googlesql
SELECT
  NEW googlesql.examples.music.Album {
    album_name: 'New Moon'
    singer {
      nationality: 'Canadian'
      residence: [ { city: 'Victoria' }, { city: 'Toronto' } ]
    }
    song: ['Sandstorm', 'Wait']
  }
```

Non-literal expressions as values:

```googlesql
SELECT
  NEW googlesql.examples.music.Chart {
    rank: (SELECT COUNT(*) FROM Singers WHERE SingerInfo.nationality = 'Canadian')
    chart_name: CONCAT('best', 'hits')
  }
```

The following examples infer the protocol buffer data type from context:

- From `ARRAY` constructor:

  ```googlesql
  SELECT
    ARRAY<googlesql.examples.music.Chart>[
      { rank: 1 chart_name: '2' },
      { rank: 2 chart_name: '3' }]
  ```

- From `STRUCT` constructor:

  ```googlesql
  SELECT
    STRUCT<STRING, chart googlesql.examples.music.Chart, INT64>(
      'New Moon', { rank: 1 chart_name: '2' }, 7).chart
  ```

- From column names through `SET` :

  - Simple column:

  ```googlesql
  UPDATE TableName SET proto_column = { rank: 1 chart_name: '2' }
  ```

  - Array column:

  ```googlesql
  UPDATE TableName
  SET proto_array_column = [
    { rank: 1 chart_name: '2' }, { rank: 2 chart_name: '3' }]
  ```

- From generated column names in `CREATE` :

  ```googlesql
  CREATE TABLE TableName (
    proto_column googlesql.examples.music.Chart  AS (
      { rank: 1 chart_name: '2' }))
  ```

- From column names in default values in `CREATE` :

  ```googlesql
  CREATE TABLE TableName(
    proto_column googlesql.examples.music.Chart DEFAULT (
      { rank: 1 chart_name: '2' }))
  ```

#### `NEW protocol_buffer (...)`

You can create a protocol buffer using the [`NEW`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/operators#new_operator) operator with a parenthesized list of arguments and aliases to specify field names:

```googlesql
NEW protocol_buffer(field [AS alias], ...)
```

**Example**

```googlesql
SELECT
  key,
  name,
  NEW googlesql.examples.music.Chart(key AS rank, name AS chart_name)
FROM
  (SELECT 1 AS key, "2" AS name);
```

When using this syntax, the following rules apply:

- All field expressions must have an [explicit alias](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#explicit_alias_syntax) or end with an identifier. For example, the expression `a.b.c` has the [implicit alias](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#implicit_aliases) `c` .
- `NEW` matches fields by alias to the field names of the protocol buffer. Aliases must be unique.
- The expressions must be implicitly coercible or literal-coercible to the type of the corresponding protocol buffer field.

#### `SELECT AS typename`

The [`SELECT AS typename`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#select_as_typename) statement can produce a value table where the row type is a specific named protocol buffer type.

### Limited comparisons for protocol buffer values

Direct comparison of protocol buffers isn't supported. There are a few alternative solutions:

- One way to compare protocol buffers is to do a pair-wise comparison between the fields of the protocol buffers. This can also be used to `GROUP BY` or `ORDER BY` protocol buffer fields.
- To get an approximate comparison, cast the protocol buffer to a string. This approach applies lexicographical ordering for numeric fields.

## String type

| Name     | Description                               |
|----------|-------------------------------------------|
| `STRING` | Variable-length character (Unicode) data. |

Input `STRING` values must be UTF-8 encoded, and output `STRING` values are UTF-8 encoded. Alternate encodings like CESU-8 and Modified UTF-8 aren't treated as valid UTF-8.

All functions and operators that act on string values operate on Unicode characters rather than bytes. For example, functions like `SUBSTR` and `LENGTH` applied to string input count the number of characters, not bytes.

Each Unicode character has a numeric value called a code point assigned to it. Lower code points are assigned to lower characters. When characters are compared, the code points determine which characters are less than or greater than other characters.

Most functions on `STRING` values are also defined on [`BYTES` values](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#bytes_type) . The `BYTES` versions of these functions operate on raw bytes rather than Unicode characters. The `STRING` and `BYTES` data types are separate and can't be used interchangeably. There's no implicit casting in either direction. When you explicitly cast a `STRING` value to `BYTES` , the characters are encoded as UTF-8. When you cast a `BYTES` value to `STRING` , the bytes are decoded as UTF-8, and the cast returns an error if the bytes aren't valid UTF-8.

To learn more about the literal representation of a string type, see [String literals](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/lexical#string_and_bytes_literals) .

## Struct type

| Name     | Description                                                                        |
|----------|------------------------------------------------------------------------------------|
| `STRUCT` | Container of ordered fields each with a type (required) and field name (optional). |

To learn more about the literal representation of a struct type, see [Struct literals](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/lexical#struct_literals) .

Spanner APIs have rules about where queries can return structs. For details, see [Using STRUCTs with SELECT](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax#using_structs_with_select) and [Subqueries](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/subqueries) .

### Struct type declaration

```googlesql
STRUCT<T>
```

Struct types are declared using the angle brackets ( `<` and `>` ). The type of each field in a struct can be arbitrarily complex.

**Examples**

| Type declaration                     | Meaning                                                                                                                            |
|--------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| `STRUCT<INT64>`                      | Simple struct with a single unnamed 64-bit integer field.                                                                          |
| `STRUCT<x STRUCT<y INT64, z INT64>>` | A struct with a nested struct named `x` inside it. The struct `x` has two fields, `y` and `z` , both of which are 64-bit integers. |
| `STRUCT<inner_array ARRAY<INT64>>`   | A struct containing an array named `inner_array` that holds 64-bit integer elements.                                               |

### Struct construction

You can construct a struct using tuple syntax, typeless struct syntax, or typed struct syntax.

#### Tuple syntax

```googlesql
(expr1, expr2 [, ... ])
```

The output type is an anonymous struct type with anonymous fields with types matching the types of the input expressions. There must be at least two expressions specified. Otherwise this syntax is indistinguishable from an expression wrapped with parentheses.

**Examples**

| Syntax     | Output type   | Notes                                                                                                                                                                                                                                                         |
|------------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `(x, x+y)` | `STRUCT<?,?>` | If column names are used (unquoted strings), the struct field data type is derived from the column data type. `x` and `y` are columns, so the data types of the struct fields are derived from the column types and the output type of the addition operator. |

You can also use tuple syntax to compare multipart keys, for example, in a `WHERE` clause:

```googlesql
WHERE (Key1,Key2) IN ( (12,34), (56,78) )
```

#### Typeless struct syntax

```googlesql
STRUCT( expr1 [AS field_name] [, ... ])
```

Duplicate field names are allowed. Fields without names are considered anonymous fields and can't be referenced by name. Struct values can be `NULL` or can have `NULL` field values.

**Examples**

| Syntax                       | Output type                     |
|------------------------------|---------------------------------|
| `STRUCT(1,2,3)`              | `STRUCT<int64,int64,int64>`     |
| `STRUCT()`                   | `STRUCT<>`                      |
| `STRUCT('abc')`              | `STRUCT<string>`                |
| `STRUCT(1, t.str_col)`       | `STRUCT<int64, str_col string>` |
| `STRUCT(1 AS a, 'abc' AS b)` | `STRUCT<a int64, b string>`     |
| `STRUCT(str_col AS abc)`     | `STRUCT<abc string>`            |

#### Typed struct syntax

```googlesql
STRUCT<[field_name] field_type, ...>( expr1 [, ... ])
```

Typed syntax lets you construct structs with an explicit struct data type. The output type is exactly the `field_type` provided. The input expression is coerced to `field_type` if the two types aren't the same, and an error is produced if the types aren't compatible. `AS alias` isn't allowed on the input expressions. The number of expressions must match the number of fields in the type, and the expression types must be coercible or literal-coercible to the field types.

**Examples**

| Syntax                                    | Output type                                     |
|-------------------------------------------|-------------------------------------------------|
| `STRUCT<int64>(5)`                        | `STRUCT<int64>`                                 |
| `STRUCT<date>("2011-05-05")`              | `STRUCT<date>`                                  |
| `STRUCT<x int64, y string>(1, t.str_col)` | `STRUCT<x int64, y string>`                     |
| `STRUCT<int64>(int_col)`                  | `STRUCT<int64>`                                 |
| `STRUCT<x int64>(5 AS x)`                 | Error: typed syntax doesn't allow `AS` aliases. |

### Limited comparisons for structs

Structs can be directly compared using equality operators:

- Equal ( `=` )
- Not equal ( `!=` or `<>` )
- \[ `NOT` \] `IN`

These operators compare the fields of two structs pairwise in ordinal order and ignore field names. To compare fields by name, compare the individual fields directly.

## Timestamp type

| Name        | Range                                                     |
|-------------|-----------------------------------------------------------|
| `TIMESTAMP` | 0001-01-01 00:00:00 to 9999-12-31 23:59:59.999999999 UTC. |

A timestamp value represents an absolute point in time, independent of any time zone or convention such as daylight saving time (DST), with nanosecond precision.

A timestamp is typically represented internally as the number of elapsed nanoseconds since a fixed initial point in time.

A timestamp itself doesn't have a time zone. It represents the same instant in time globally. However, the *display* of a timestamp for human readability usually includes a Gregorian date, a time, and a time zone, in an implementation-dependent format. For example, the displayed values "2020-01-01 00:00:00 UTC", "2019-12-31 19:00:00 America/New_York", and "2020-01-01 05:30:00 Asia/Kolkata" all represent the same instant in time and therefore represent the same timestamp value.

To represent a Gregorian date as it might appear on a calendar (a civil date), use a [date](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#date_type) value.

### Canonical format

#### For REST and RPC APIs

Follow the rules for encoding to and decoding from JSON values as described in [TypeCode (RPC)](https://docs.cloud.google.com/spanner/docs/reference/rest/v1/ResultSetMetadata#TypeCode) and [TypeCode (REST)](https://docs.cloud.google.com/spanner/docs/reference/rpc/google.spanner.v1#google.spanner.v1.TypeCode) . In particular, the timestamp value must end with an uppercase literal "Z" to specify Zulu time (UTC-0).

For example:

```googlesql
2014-09-27T12:30:00.45Z
```

Timestamp values must be expressed in Zulu time and can't include a UTC offset. For example, the following timestamp isn't supported:

```googlesql
-- NOT SUPPORTED! TIMESTAMPS CANNOT INCLUDE A UTC OFFSET WHEN USED WITH THE REST AND RPC APIS
2014-09-27 12:30:00.45-8:00
```

#### For client libraries

Use the language-specific timestamp format.

#### For SQL queries

The canonical format for a timestamp literal has the following parts:

```googlesql
{
  civil_date_part[time_part [time_zone]] |
  civil_date_part[time_part[time_zone_offset]] |
  civil_date_part[time_part[utc_time_zone]]
}

civil_date_part:
    YYYY-[M]M-[D]D

time_part:
    { |T|t}[H]H:[M]M:[S]S[.F]
```

- `YYYY` : Four-digit year.
- `[M]M` : One or two digit month.
- `[D]D` : One or two digit day.
- `{ |T|t}` : A space or a `T` or `t` separator. The `T` and `t` separators are flags for time.
- `[H]H` : One or two digit hour (valid values from 00 to 23).
- `[M]M` : One or two digit minutes (valid values from 00 to 59).
- `[S]S` : One or two digit seconds (valid values from 00 to 60).
- `[.F]` : Up to nine fractional digits (nanosecond precision).
- `[time_zone]` : String representing the time zone. When a time zone isn't explicitly specified, Spanner uses the database's default time zone ( `America/Los_Angeles` unless you [set a different default time zone](https://docs.cloud.google.com/spanner/docs/set-default-time-zone) ). For more information, see [time zones](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#time_zones) .
- `[time_zone_offset]` : String representing the offset from the Coordinated Universal Time (UTC) time zone. For details, see [time zones](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#time_zones) .
- `[utc_time_zone]` : String representing the Coordinated Universal Time (UTC), usually the letter `Z` or `z` . For details, see [time zones](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#time_zones) .

To learn more about the literal representation of a timestamp type, see [Timestamp literals](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/lexical#timestamp_literals) .

### Time zones

A time zone is used when converting from a civil date or time (as might appear on a calendar or clock) to a timestamp (an absolute time), or vice versa. This includes the operation of parsing a string containing a civil date and time like "2020-01-01 00:00:00" and converting it to a timestamp. The resulting timestamp value itself doesn't store a specific time zone, because it represents one instant in time globally.

Time zones are represented by strings in one of these canonical formats:

- Offset from Coordinated Universal Time (UTC), or the letter `Z` or `z` for UTC.
- Time zone name from the [tz database](https://www.iana.org/time-zones) .

The following timestamps are identical because the time zone offset for `America/Los_Angeles` is `-08` for the specified date and time.

```googlesql
SELECT UNIX_MILLIS(TIMESTAMP '2008-12-25 15:30:00 America/Los_Angeles') AS millis;
```

```googlesql
SELECT UNIX_MILLIS(TIMESTAMP '2008-12-25 15:30:00-08:00') AS millis;
```

#### Coordinated Universal Time (UTC)

You can specify UTC using the following suffix:

```googlesql
{Z|z}
```

You can also specify UTC using the following time zone name:

```googlesql
Etc/UTC
```

The `Z` suffix is a placeholder that implies UTC when converting an [RFC 3339-format](https://datatracker.ietf.org/doc/html/rfc3339#page-10) value to a `TIMESTAMP` value. The value `Z` isn't a valid time zone for functions that accept a time zone. If you're specifying a time zone, or you're unsure of the format to use to specify UTC, use the `Etc/UTC` time zone name.

In SQL timestamp literals, the `Z` suffix isn't case sensitive, unlike in the [REST and RPC APIs](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types#for_rest_and_rpc_apis) , which require an uppercase `Z` . When using the `Z` suffix, no space is allowed between the `Z` and the rest of the timestamp. The following are examples of using the `Z` suffix and the `Etc/UTC` time zone name:

```googlesql
SELECT TIMESTAMP '2014-09-27T12:30:00.45Z'
SELECT TIMESTAMP '2014-09-27 12:30:00.45z'
SELECT TIMESTAMP '2014-09-27T12:30:00.45 Etc/UTC'
```

#### Offset from Coordinated Universal Time (UTC)

You can specify the offset from UTC using the following format:

```googlesql
{+|-}H[H][:M[M]]
```

Examples:

```googlesql
-08:00
-8:15
+3:00
+07:30
-7
```

When using this format, no space is allowed between the time zone and the rest of the timestamp.

```googlesql
2014-09-27 12:30:00.45-8:00
```

#### Time zone name

Format:

```googlesql
tz_identifier
```

A time zone name is a tz identifier from the [tz database](https://www.iana.org/time-zones) . For a less comprehensive but simpler reference, see the [List of tz database time zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) on Wikipedia.

Examples:

```googlesql
America/Los_Angeles
America/Argentina/Buenos_Aires
Etc/UTC
Pacific/Auckland
```

When using a time zone name, a space is required between the name and the rest of the timestamp:

```googlesql
2014-09-27 12:30:00.45 America/Los_Angeles
```

Not all time zone names are interchangeable even if they happen to report the same time during a given part of the year. For example, `America/Los_Angeles` reports the same time as `UTC-7:00` during daylight saving time (DST), but reports the same time as `UTC-8:00` outside of DST.

If a time zone isn't specified, Spanner uses the database's default time zone. For details, see [Set the default time zone of a database](https://docs.cloud.google.com/spanner/docs/set-default-time-zone) .

#### Leap seconds

A timestamp is an offset from 1970-01-01 00:00:00 UTC, assuming there are exactly 60 seconds per minute. Leap seconds aren't represented as part of a stored timestamp.

If the input contains values that use ":60" in the seconds field to represent a leap second, that leap second isn't preserved when converting to a timestamp value. Instead that value is interpreted as a timestamp with ":00" in the seconds field of the following minute.

Leap seconds don't affect timestamp computations. All timestamp computations are done using Unix-style timestamps, which don't reflect leap seconds. Leap seconds are only observable through functions that measure real-world time. In these functions, it's possible for a timestamp second to be skipped or repeated when there is a leap second.

#### Daylight saving time

A timestamp is unaffected by daylight saving time (DST) because it represents a point in time. When you display a timestamp as a civil time, with a time zone that observes DST, the following rules apply:

- During the transition from standard time to DST, one hour is skipped. A civil time from the skipped hour is treated the same as if it were written an hour later. For example, in the `America/Los_Angeles` time zone, the hour between 2 AM and 3 AM on March 10, 2024 is skipped on a clock. The times 2:30 AM and 3:30 AM on that date are treated as the same point in time:

  ```googlesql
  SELECT
  FORMAT_TIMESTAMP("%c %Z", "2024-03-10 02:30:00 America/Los_Angeles", "UTC") AS two_thirty,
  FORMAT_TIMESTAMP("%c %Z", "2024-03-10 03:30:00 America/Los_Angeles", "UTC") AS three_thirty;

  /*------------------------------+------------------------------+
   | two_thirty                   | three_thirty                 |
   +------------------------------+------------------------------+
   | Sun Mar 10 10:30:00 2024 UTC | Sun Mar 10 10:30:00 2024 UTC |
   +------------------------------+------------------------------*/
  ```

- When there's ambiguity in how to represent a civil time in a particular time zone because of DST, the later time is chosen:

  ```googlesql
  SELECT
  FORMAT_TIMESTAMP("%c %Z", "2024-03-10 10:30:00 UTC", "America/Los_Angeles") as ten_thirty;

  /*--------------------------------+
   | ten_thirty                     |
   +--------------------------------+
   | Sun Mar 10 03:30:00 2024 UTC-7 |
   +--------------------------------*/
  ```

- During the transition from DST to standard time, one hour is repeated. A civil time that shows a time during that hour is treated as if it's the earlier instance of that time. For example, in the `America/Los_Angeles` time zone, the hour between 1 AM and 2 AM on November 3, 2024, is repeated on a clock. The time 1:30 AM on that date is treated as the earlier (DST) instance of that time.

  ```googlesql
  SELECT
  FORMAT_TIMESTAMP("%c %Z", "2024-11-03 01:30:00 America/Los_Angeles", "UTC") as one_thirty,
  FORMAT_TIMESTAMP("%c %Z", "2024-11-03 02:30:00 America/Los_Angeles", "UTC") as two_thirty;

  /*------------------------------+------------------------------+
   | one_thirty                   | two_thirty                   |
   +------------------------------+------------------------------+
   | Sun Nov 3 08:30:00 2024 UTC  | Sun Nov 3 10:30:00 2024 UTC  |
   +------------------------------+------------------------------*/
  ```

## Tokenlist type

| Name        | Description       |
|-------------|-------------------|
| `TOKENLIST` | A list of tokens. |

`TOKENLIST` is an opaque data type that represents a list of zero or more tokens used by search indexes.

In Spanner, `TOKENLIST` table columns must be generated columns and must include the `HIDDEN` attribute. You can't use `TOKENLIST` columns as key columns for primary keys, foreign keys, or secondary indexes. To index a `TOKENLIST` column, create a [search index](https://docs.cloud.google.com/spanner/docs/full-text-search/search-indexes) on it.

To inspect a human-readable representation of the tokens in a `TOKENLIST` value for debugging purposes, use the [`DEBUG_TOKENLIST`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/search_functions#debug_tokenlist) function.

### Construct a tokenlist

You can construct a `TOKENLIST` value by using tokenization functions. To learn more, see [Tokenization](https://docs.cloud.google.com/spanner/docs/full-text-search/tokenization) and [Search functions](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/search_functions) .

## UUID type

| Name   | Description                                                             |
|--------|-------------------------------------------------------------------------|
| `UUID` | A universally unique identifier (UUID) represented as a 128-bit number. |

The following ASCII string format of lowercase hexadecimal digits is used to represent a UUID:

`[8 digits]-[4 digits]-[4 digits]-[4 digits]-[12 digits]`

**Example**

`f81d4fae-7dec-11d0-a765-00a0c91e6bf6`

### Cast a UUID to a string

You can cast a UUID to a string by using the following syntax:

```googlesql
SELECT CAST(NEW_UUID() AS STRING) AS uuid_str;
```

You can also cast a string to a UUID, either explicitly or by using an implicit coercion of a literal or parameter.

**Examples**

```googlesql
SELECT uuid_col >= CAST("00000000-0000-0000-0000-000000000000" AS UUID) FROM Items;
```

```googlesql
SELECT uuid_col >= "00000000-0000-0000-0000-000000000000" FROM Items;
```

### Cast a UUID to bytes

You can cast a UUID to bytes by using the following syntax:

```googlesql
SELECT CAST(NEW_UUID() AS BYTES) AS uuid_bytes;
```

You can also explicitly cast bytes to a UUID. Unlike strings, bytes can't be implicitly coerced to a UUID.

### Compare UUIDs

The comparison operator compares UUIDs using their internal representation. However, the result is presented as if the comparison were performed on the 36-character lowercase ASCII string representation of the UUIDs, using lexicographical order.

| Left term                            | Operator | Right term                           | Returns |
|--------------------------------------|----------|--------------------------------------|---------|
| Any value                            | `=`      | `NULL`                               | `NULL`  |
| `NULL`                               | `<`      | Any value                            | `NULL`  |
| 00000000-0000-0000-0000-000000000000 | `<`      | ffffffff-ffff-ffff-ffff-ffffffffffff | `TRUE`  |
| 00000000-0000-0000-0000-000000000000 | `=`      | 00000000-0000-0000-0000-000000000000 | `TRUE`  |
| 00000000-0000-0000-0000-000000000000 | `>`      | ffffffff-ffff-ffff-ffff-ffffffffffff | `FALSE` |

**Example**

```googlesql
SELECT NEW_UUID() >= "00000000-0000-0000-0000-000000000000" AS is_ge;

/*-------+
 | is_ge |
 +-------+
 | true  |
 +-------*/
```
