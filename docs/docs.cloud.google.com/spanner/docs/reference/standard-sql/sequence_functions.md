---
name: documents/docs.cloud.google.com/spanner/docs/reference/standard-sql/sequence_functions
uri: https://docs.cloud.google.com/spanner/docs/reference/standard-sql/sequence_functions
title: Sequence functions in GoogleSQL
description: See the Sequence functions reference for GoogleSQL in Spanner.
data_source: docs.cloud.google.com
---

GoogleSQL for Spanner supports the following sequence functions.

## Function list

| Name                                                                                                                                              | Summary                                                                                                              |
|---------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| [`GET_INTERNAL_SEQUENCE_STATE`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/sequence_functions#get_internal_sequence_state) | Gets the current sequence internal counter before bit reversal.                                                      |
| [`GET_NEXT_SEQUENCE_VALUE`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/sequence_functions#get_next_sequence_value)         | Takes in a sequence identifier and returns the next value. This function is only allowed in read-write transactions. |

## `GET_INTERNAL_SEQUENCE_STATE`

```googlesql
GET_INTERNAL_SEQUENCE_STATE(SEQUENCE sequence_identifier)
```

**Description**

Gets the current sequence internal counter before bit reversal. This function is useful for import or export, and migrations. If `GET_NEXT_SEQUENCE_VALUE` is never called on the sequence, then this function returns `NULL` .

**Arguments**

- `sequence_identifier` : The ID for the sequence.

**Return Data Type**

`INT64`

**Example**

```googlesql
SELECT GET_NEXT_SEQUENCE_VALUE(SEQUENCE MySequence) AS next_value;

/*---------------------+
 | next_value          |
 +---------------------+
 | 5980780305148018688 |
 +---------------------*/
```

```googlesql
SELECT GET_INTERNAL_SEQUENCE_STATE(SEQUENCE MySequence) AS sequence_state;

/*----------------+
 | sequence_state |
 +----------------+
 | 399            |
 +----------------*/
```

## `GET_NEXT_SEQUENCE_VALUE`

```googlesql
GET_NEXT_SEQUENCE_VALUE(SEQUENCE sequence_identifier)
```

**Description**

Gets the next integer in a sequence.

**Arguments**

- `sequence_identifier` : The ID for the sequence.

**Return Data Type**

`INT64`

**Example**

Create a table where its key column uses the sequence as a default value.

```googlesql
CREATE TABLE Singers (
  SingerId INT64 DEFAULT (GET_NEXT_SEQUENCE_VALUE(SEQUENCE MySequence)),
  a STRING(MAX),
) PRIMARY KEY (SingerId);
```

Obtain a sequence value in a read-write transaction and use it in an INSERT statement.

```googlesql
SELECT GET_NEXT_SEQUENCE_VALUE(SEQUENCE MySequence) as next_id;
INSERT INTO Singers(SingerId, a) VALUES (next_id, 1);
```

Use the sequence functions independently in the GoogleSQL DML.

```googlesql
INSERT INTO Singers (SingerId) VALUES (GET_NEXT_SEQUENCE_VALUE(SEQUENCE MySequence);
```
