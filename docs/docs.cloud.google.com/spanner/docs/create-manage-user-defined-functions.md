---
name: documents/docs.cloud.google.com/spanner/docs/create-manage-user-defined-functions
uri: https://docs.cloud.google.com/spanner/docs/create-manage-user-defined-functions
title: Create and manage user-defined SQL functions
description: Create and drop user-defined SQL scalar functions (SQL UDFs) in Spanner.
data_source: docs.cloud.google.com
---

This page describes how to create and manage Spanner user-defined SQL scalar functions (SQL UDFs) for GoogleSQL-dialect databases and PostgreSQL-dialect databases. For more information about SQL UDFs, see [User-defined SQL functions overview](https://docs.cloud.google.com/spanner/docs/user-defined-functions) .

## Create a SQL UDF

Use the `CREATE FUNCTION` statement to define a SQL scalar function with the following syntax:

### GoogleSQL

```googlesql
CREATE [OR REPLACE] FUNCTION function_name ( [ function_parameter [, ...] ] )
  [ RETURNS data_type ]
  [ SQL SECURITY INVOKER ]
  AS ( function_body )

function_parameter:
  parameter_name data_type [ DEFAULT default_value ]
```

This syntax consists of the following components:

- `CREATE ... FUNCTION` : creates a new function. A function can have zero or more function parameters.
- `OR REPLACE` : replaces any function with the same name if it exists.
- `function_name` : specifies the name of the function.
- `function_parameter` : defines a parameter for the function.
  - `parameter_name` : specifies the name of the function parameter.
  - `data_type` : specifies a valid GoogleSQL data type.
  - `[ DEFAULT default_value ]` : sets a default value if the user doesn't provide an argument. `default_value` must be a literal or `NULL` value. All function parameters following this one must also have default values.
- `[ RETURNS data_type ]` : specifies the data type that the function returns. GoogleSQL infers the result type of the function from the SQL function body when the `RETURN` clause is omitted. \*. `[ SQL SECURITY INVOKER ]` : specifies the security context. Spanner supports only `SECURITY INVOKER` (this is the default).
- `function_body` : defines the SQL expression that defines the function body.

### PostgreSQL

Spanner integrates SQL UDFs using the PostgreSQL dialect. While Spanner is more limited in what it accepts compared to standard PostgreSQL, the supported syntax behaves identically. For more information on the limitations, see [User-defined SQL functions overview](https://docs.cloud.google.com/spanner/docs/user-defined-functions#limitations)

```
CREATE [OR REPLACE] FUNCTION function_name ( [ function_parameter [, ...] ] )
  RETURNS data_type
  [ { IMMUTABLE | STABLE | VOLATILE } ]
  [ SECURITY INVOKER ]
  RETURN function_body

function_parameter:
  [parameter_name] data_type [ DEFAULT default_value ]
```

This syntax consists of the following components:

- `CREATE [OR REPLACE] FUNCTION` : defines a new SQL scalar function or replaces an existing one.
- `function_name` : specifies the name of the new function. You must access the function using a fully qualified name (for example, `my_schema.function_name` ) because you can't create UDFs in the default schema and must create them within a named schema.
- `function_parameter` : lists the input arguments to the function, consisting of the `parameter_name` , `data_type` , and an optional `DEFAULT` clause with a constant expression.
  - `parameter_name` : specifies the name of the input argument. Spanner requires this parameter for consistency with GoogleSQL, unlike standard PostgreSQL, which allows positional arguments for unnamed parameters.
  - `data_type` : specifies the SQL data type of the function parameter.
  - `[ DEFAULT default_value ]` : sets a default value if the user doesn't provide an argument. `default_value` must be a constant expression. All function parameters following this one must also have default values.
- `RETURNS data_type` : specifies the data type of the function's return value. PostgreSQL requires the return type, unlike GoogleSQL.
- `[{ IMMUTABLE | STABLE | VOLATILE }]` : specifies the determinism of the function. Spanner supports all three volatility keywords to maximize PostgreSQL compatibility, although it validates only `IMMUTABLE` to ensure that you can't use non-deterministic functions in `STORED` generated columns. If you don't specify this value, Spanner determines it internally.
- `[SECURITY INVOKER]` : specifies the security context. Spanner supports only `SECURITY INVOKER` (this is the default).
- `RETURN ( function_body )` : defines the body of the function, which must be a single expression or a select statement.

Additionally, Spanner uses strict name resolution when parsing the `CREATE FUNCTION` statement, meaning that all schema object names used in the function body must be qualified such that they unambiguously identify a single schema object.

The following example creates UDFs in the schema `hr` to calculate an employee's bonus. For PostgreSQL, you must create UDFs in a named schema and call them using a schema-qualified name.

### GoogleSQL

```googlesql
CREATE FUNCTION hr.calculate_bonus(salary INT64, bonus_percent FLOAT64) RETURNS INT64 AS (
  CAST(salary * bonus_percent / 100 AS INT64)
);
```

### PostgreSQL

```
CREATE FUNCTION hr.calculate_bonus(salary BIGINT, bonus_percent DECIMAL) RETURNS BIGINT AS RETURN (
  SELECT (salary * bonus_percent / 100::BIGINT)::BIGINT
);
```

You can invoke the UDF in the following way:

### GoogleSQL

```googlesql
SELECT hr.calculate_bonus(base_salary, 10.0) FROM Employees WHERE department = 'Sales';
```

### PostgreSQL

```
SELECT hr.calculate_bonus(e.base_salary, 10.0) FROM Employees e WHERE e.department = 'Sales';
```

## Drop a SQL UDF

Use the `DROP FUNCTION` statement to delete a UDF in either dialect.

### GoogleSQL

```googlesql
DROP FUNCTION [IF EXISTS] function_name
```

### PostgreSQL

```
DROP FUNCTION [IF EXISTS] function_name;
```

Spanner returns an error if you attempt to drop a function that is depended upon by other schema objects.

- `IF EXISTS` : if a function of the given name doesn't exist, the statement takes no action and doesn't return an error.
