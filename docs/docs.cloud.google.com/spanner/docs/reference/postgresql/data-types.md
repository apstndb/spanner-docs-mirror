---
name: documents/docs.cloud.google.com/spanner/docs/reference/postgresql/data-types
uri: https://docs.cloud.google.com/spanner/docs/reference/postgresql/data-types
title: PostgreSQL data types
description: Learn about the supported PostgreSQL data types in Spanner, including arrays, booleans, numerics, and timestamps, along with their limitations.
data_source: docs.cloud.google.com
---

This document defines the data types supported for PostgreSQL-dialect databases.

## Supported PostgreSQL data types

All types except `NUMERIC` , `FLOAT4` , and `JSONB` are valid as primary keys, foreign keys, and secondary indexes. `FLOAT8` columns used as a key column cannot store `NaN` values.

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Supported PostgreSQL data types</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>array</code></td>
<td>Ordered list of zero or more elements of any non-array type. The PostgreSQL interface doesn't support multi-dimensional arrays. For user-defined indexes, the lower bound must be one and the upper bound must be the length of the array. For more information, see <a href="https://docs.cloud.google.com/spanner/docs/reference/postgresql/data-types#array">Array type</a> .</td>
</tr>
<tr class="even">
<td><code>bool</code> / <code>boolean</code></td>
<td>Logical boolean (true/false).</td>
</tr>
<tr class="odd">
<td><code>bytea</code></td>
<td>Binary data ("byte array").</td>
</tr>
<tr class="even">
<td><code>date</code></td>
<td>Dates ranging from 0001-01-01 to 9999-12-31. The <code>DATE</code> type represents a logical calendar date, independent of time zone. A <code>DATE</code> value doesn't represent a specific 24-hour time period. Rather, a given <code>DATE</code> value represents a different 24-hour period when interpreted in different time zones, and might represent a shorter or longer day during daylight savings time transitions. To represent an absolute point in time, use the <code>timestamptz</code> data type.</td>
</tr>
<tr class="odd">
<td><code>float4</code> / <code>real</code></td>
<td>IEEE-754 single-precision binary floating-point format number (4 bytes) ( <a href="https://en.wikipedia.org/wiki/Single-precision_floating-point_format#IEEE_754_standard:_binary32">Wikipedia link</a> ). <code>float4</code> type follows PostgreSQL semantics:
<ul>
<li>NaNs are greater than all non-null values.</li>
<li>NaNs are considered equal.</li>
</ul></td>
</tr>
<tr class="even">
<td><code>float8</code> / <code>double precision</code></td>
<td>IEEE-754 double-precision binary floating-point format number (8 bytes) ( <a href="https://en.wikipedia.org/wiki/Double-precision_floating-point_format#IEEE_754_double-precision_binary_floating-point_format:_binary64">Wikipedia link</a> ). <code>float8</code> type follows PostgreSQL semantics:
<ul>
<li>NaNs are greater than all non-null values.</li>
<li>NaNs are considered equal.</li>
</ul></td>
</tr>
<tr class="odd">
<td><code>int</code></td>
<td>An alias for <code>int8</code> . In open source PostgreSQL, <code>int</code> is a four-byte integer, but in the PostgreSQL interface for Spanner, <code>int</code> maps to <code>int8</code> , a signed eight-byte integer.</td>
</tr>
<tr class="even">
<td><code>int8</code> / <code>bigint</code></td>
<td>Signed eight-byte (64-bit) integer.</td>
</tr>
<tr class="odd">
<td><code>interval</code></td>
<td>Data type used to represent duration or amount of time, without referring to any specific point in time.</td>
</tr>
<tr class="even">
<td><code>jsonb</code></td>
<td>Data type used for holding JSON data. It maps to the <a href="https://www.postgresql.org/docs/current/datatype-json.html">PostgreSQL JSONB</a> data type. For more information, see <a href="https://docs.cloud.google.com/spanner/docs/working-with-jsonb">Work with JSONB data</a> .</td>
</tr>
<tr class="odd">
<td><code>numeric</code> / <code>decimal</code></td>
<td>Arbitrary length numeric data. Optional precision and scale type modifiers (for example, <code>numeric(18,4)</code> ) are supported in DQL/DML statements (for example, <code>SELECT</code> or <code>INSERT</code> ), but not in DDL statements (for example, <code>CREATE</code> or <code>ALTER</code> ). For more information, see <a href="https://docs.cloud.google.com/spanner/docs/working-with-numerics">Work with NUMERIC data</a> . <code>NUMERIC</code> follows PostgreSQL semantics:
<ul>
<li>NaNs are greater than all non-null values.</li>
<li>NaNs are considered equal.</li>
</ul></td>
</tr>
<tr class="even">
<td><code>timestamptz</code> / <code>timestamp with time zone</code></td>
<td>Date and time, including time zone. <code>timestamp with time zone</code> can be expressed with a UTC offset. The following timestamp literal specifies America/Los_Angeles Pacific Standard Time <code>2016-06-22 19:10:25-08</code> .</td>
</tr>
<tr class="odd">
<td><code>varchar</code> / <code>text</code> / <code>character varying</code></td>
<td>Variable-length character string. Optional type modifier (not applicable to the <code>text</code> type) specifies a column size limit in characters (for example, <code>varchar(64)</code> ). Maximum column size limit for these types is 2621440 characters.</td>
</tr>
<tr class="even">
<td><code>smallserial</code> / <code>serial</code> / <code>bigserial</code> / <code>serial2</code> / <code>serial4</code> / <code>serial8</code></td>
<td>Aliases that map to identity columns with the data type <code>bigint</code> . The database option <code>default_sequence_kind</code> must be set before using serial types.</td>
</tr>
<tr class="odd">
<td><code>spanner.commit_timestamp</code></td>
<td>An alias that maps to the data type <code>timestamptz</code> . You can use this data type in combination with the <a href="https://docs.cloud.google.com/spanner/docs/reference/postgresql/functions#spanner-date-time-functions"><code>spanner.pending_commit_timestamp()</code></a> function to write <a href="https://docs.cloud.google.com/spanner/docs/commit-timestamp">commit timestamps</a> .</td>
</tr>
<tr class="even">
<td><code>uuid</code></td>
<td>Data type used for universally unique identifier (UUID) values. UUIDs are represented as a 128-bit number.</td>
</tr>
</tbody>
</table>

### Supported formats for `date` data type

The following table shows the supported input formats for the `date` data type. Note that the date interpretation is month-day-year similar to the case when the `DateStyle` parameter is set to `MDY` in open source PostgreSQL.

| Example         | Description                              |
|-----------------|------------------------------------------|
| 1999-01-08      | ISO 8601; January 8 (recommended format) |
| January 8, 1999 | Unambiguous                              |
| 1/8/1999        | January 8                                |
| 1/18/1999       | January 18                               |
| 01/02/03        | January 2, 2003                          |
| 1999-Jan-08     | January 8                                |
| Jan-08-1999     | January 8                                |
| 08-Jan-1999     | January 8                                |
| 99-Jan-08       | Returns error                            |
| 08-Jan-99       | January 8                                |
| Jan-08-99       | January 8                                |
| 19990108        | ISO 8601; January 8, 1999                |
| 990108          | ISO 8601; January 8, 1999                |
| 1999.008        | Year and day of year                     |
| J2451187        | Julian date                              |

### Supported formats for `timestamptz` data type

See the following tables for the supported input formats for the `timestamptz` data type.

Time input:

| Example                              | Description                                               |
|--------------------------------------|-----------------------------------------------------------|
| 04:05:06.789                         | ISO 8601                                                  |
| 04:05:06                             | ISO 8601                                                  |
| 04:05                                | ISO 8601                                                  |
| 040506                               | ISO 8601                                                  |
| 04:05 AM                             | Same as 04:05; AM does not affect value                   |
| 04:05 PM                             | Same as 16:05; input hour must be \<= 12                  |
| 04:05:06.789-8                       | ISO 8601, with time zone as UTC offset                    |
| 04:05:06-08:00                       | ISO 8601, with time zone as UTC offset                    |
| 04:05-08:00                          | ISO 8601, with time zone as UTC offset                    |
| 040506-08                            | ISO 8601, with time zone as UTC offset                    |
| 040506+0730                          | ISO 8601, with fractional-hour time zone as UTC offset    |
| 040506+07:30:00                      | UTC offset specified to seconds (not allowed in ISO 8601) |
| 2003-04-12 04:05:06 America/New_York | Time zone specified by full name                          |
| 2003-04-12 04:05:06-8                | Time zone specified with -8, UTC offset for PST           |

Time zone input:

| Example          | Description                                   |
|------------------|-----------------------------------------------|
| America/New_York | Full time zone name                           |
| -8:00:00         | UTC offset for PST                            |
| -8:00            | UTC offset for PST (ISO 8601 extended format) |
| -800             | UTC offset for PST (ISO 8601 basic format)    |
| -8               | UTC offset for PST (ISO 8601 basic format)    |
| zulu             | Military abbreviation for UTC                 |
| z                | Abbreviation for zulu                         |

Only a limited set of timezone abbreviations is supported. The supported abbreviations are based on the IANA Time Zone Database, but not all are supported. Use full timezone names (for example, `America/Los_Angeles` ). For a comprehensive list of valid timezone names, see the TZ identifier column in the [List of tz database time zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) .

Supported abbreviations include:

- `GMT` , `UTC` , `Z` , `CET` , `EET` , `WET`

**Unsupported formats for `date` and `timestamptz` data types**

The following special literal values are unsupported: `now` , `yesterday` , `today` , `tomorrow` , `epoch` , `-infinity` , and `infinity` .

For example, the following query returns an error:

`SELECT 'today'::timestamptz;`

Unsupported timezone abbreviations include:

- `BST` , `IST` , `PST` , `CEST` , `EEST` , `MSK` , `FET` , `WEST`

For a comprehensive list of valid timezone names, see the TZ identifier column in the [List of tz database time zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) .

### Supported formats for `interval` type

The following table shows the supported input formats for the `interval` data type.

| Example                                               | Description                                                                                                          |
|-------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| `P1Y2M3DT4H5M6.5S`                                    | ISO 8601, format with designators (recommended format). Represents interval (months: 14, days: 3, seconds: 14706.5). |
| `P0001-02-03T04:05:06.5`                              | ISO 8601, alternative format. Represents interval (months: 14, days: 3, seconds: 14706.5).                           |
| `1 year 2 months 3 days 4 hours 5 minutes 6 seconds`  | Open source PostgreSQL format. Represents interval (months: 14, days: 3, seconds: 14706).                            |
| `-1 year -2 months 3 days 04:05:06.5`                 | PostgreSQL format. Represents interval (months: -14, days: 3, seconds: 14706.5).                                     |
| `@ 1 year 2 months -3 days 4 hours 5 mins 6 secs ago` | PostgreSQL verbose format. Represents interval (months: -14, days: 3, seconds: -14706).                              |
| `1-2`                                                 | SQL standard; year-month interval. Represents interval (months: 14, days: 0, seconds: 0).                            |
| `3 4:05:06`                                           | SQL standard; day-time interval. Represents interval (months:0, days: 3, seconds: 14706)                             |
| `1-2 3 4:05:06`                                       | Mixed interval (both year-month and day-time). Represents interval (months:14, days: 3, seconds: 14706)              |

## Unsupported PostgreSQL data types

All other open source PostgreSQL data types are not supported. The following common types are not supported:

- `TIMESTAMP WITHOUT TIME ZONE`
- `CHAR`

## Array type

Arrays in the PostgreSQL interface use the behavior and syntax described in the [PostgreSQL Declaration of Array types](https://www.postgresql.org/docs/current/arrays.html) , except for the specified [Array type limitations](https://docs.cloud.google.com/spanner/docs/reference/postgresql/data-types#array-limitations) and [Spanner extension to open source PostgreSQL](https://docs.cloud.google.com/spanner/docs/reference/postgresql/data-types#array-extensions) .

For the PostgreSQL interface, an array is an ordered list of zero or more elements of non-array values. Elements in an array must share the same type.

Arrays of arrays are not allowed. Queries that would produce an array of arrays return an error. An empty array and a NULL array are two distinct values. Arrays can contain NULL elements.

### Declare an array type

The following example shows how to create a table that declares an array:

```
CREATE TABLE students_info (
    name             text PRIMARY KEY,
    phone_numbers    varchar[]
);
```

Array declaration includes a name and square brackets ( `[]` ) with the chosen array data type. In the previous example, the name is "phone_numbers", and `varchar[]` denotes a varchar array for the phone contacts for students. The previous example also adds a `text` type column for student names.

#### Examples

| Type declarations                  | Description                                                                                                                                                                          |
|------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `bigint[]`                         | Simple array of 64-bit integers.                                                                                                                                                     |
| `float4[] float8[]`                | Array of floats, either 4 bytes or 8 bytes.                                                                                                                                          |
| `integer[3]`                       | DDL syntax allows the exact size of arrays to be specified. Note, however, that declaring an array size does not enforce a size limit. Array size can be modified after declaration. |
| `integer ARRAY[4]` `integer ARRAY` | An alternative syntax which is more similar to the SQL standard by using the keyword ARRAY. As before, the size restriction is not enforced in any case.                             |

#### Construct an array

You can construct an array using array literals or array functions. To learn how, see [Working with arrays in PostgreSQL-dialect databases](https://docs.cloud.google.com/spanner/docs/reference/postgresql/arrays) .

### Array limitations for PostgreSQL-dialect databases

This section lists limitations for the array data type for PostgreSQL-dialect databases, as opposed to open source PostgreSQL.

#### Multidimensional arrays

The PostgreSQL interface does not support multi-dimensional arrays. For example, you cannot create the following array:

```
CREATE TABLE rectangle_grid (
    id          integer PRIMARY KEY,
    rectangle   integer[4][3]
);
```

#### Array slices

The PostgreSQL interface supports using the array slice syntax, as shown in the following:

```sql
SELECT (array[10, 20, 30, 40])[2:3] → {20, 30}
```

#### Array indexes

The PostgreSQL interface does not support arrays with indexes that are different from the default values. For user-defined indexes, the lower bound must be `1` and the upper bound must be the length of the array.

### Spanner extension to open source PostgreSQL

Spanner extends the array data type with the `VECTOR LENGTH` parameter. This optional parameter sets an array to a fixed size for use in a vector search. The length must be a non-negative number and zero is allowed. You can only apply this parameter on an array that uses the `float8` or `double precision` data types. The following example shows how to use `VECTOR LENGTH` in a DDL statement for `CREATE TABLE` :

```sql
CREATE TABLE Singers (
  id int8 NOT NULL PRIMARY KEY,
  singer_vector float[] NOT NULL VECTOR LENGTH 4
)
```

## Serial types

Spanner maps serial types to identity columns with the data type `bigint` . Serial types are aliases but not true types so you won't see them when you serialize your schema. The following example shows how to use `serial` in a DDL statement for `CREATE TABLE` :

```sql
ALTER DATABASE db SET spanner.default_sequence_kind = 'bit_reversed_positive';

CREATE TABLE Singers (
  id serial PRIMARY KEY,
  name text
);
```

The sample output of the `GetDatabaseDDL` command for this schema looks like the following:

```sql
ALTER DATABASE db SET "spanner.default_sequence_kind" = 'bit_reversed_positive';

CREATE TABLE singers (
  id bigint GENERATED BY DEFAULT AS IDENTITY NOT NULL,
  name character varying,
  PRIMARY KEY(id)
);
```

## Commit timestamp type

Spanner maps the `spanner.commit_timestamp` type to the data type `timestamptz` with commit timestamp functionality enabled. The following example shows how to use `spanner.commit_timestamp` in a DDL statement for `CREATE TABLE` :

```sql
CREATE TABLE Singers (
  "id" uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  name varchar(50) NOT NULL,
  created_at spanner.commit_timestamp
    DEFAULT spanner.pending_commit_timestamp(),
  updated_at spanner.commit_timestamp
    DEFAULT spanner.pending_commit_timestamp()
    ON UPDATE spanner.pending_commit_timestamp()
);
```

## Interval type

Interval is a query-only type, and can't be stored in a table. A database schema can't have interval columns. However, the database schema can have column expressions and views with an interval type.

Unlike open source PostgreSQL, Spanner always uses ISO 8601 date and time format for interval output.

The interval type supports the following range:

- Min: `interval(months: -120000, days: -3660000, microseconds: -316224000000000000)`
- Max: `interval(months: 120000, days: 3660000, microseconds: 316224000000000000)`
