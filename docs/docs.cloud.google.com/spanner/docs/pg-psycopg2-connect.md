---
name: documents/docs.cloud.google.com/spanner/docs/pg-psycopg2-connect
uri: https://docs.cloud.google.com/spanner/docs/pg-psycopg2-connect
title: Connect psycopg2 to a PostgreSQL-dialect database
description: Connect the psycopg2 Python driver to a PostgreSQL-dialect database in Spanner using PGAdapter for seamless integration.
data_source: docs.cloud.google.com
---

This page explains how to connect the PostgreSQL psycopg2 driver to a PostgreSQL-dialect database in Spanner. psycopg2 is a Python driver for PostgreSQL.

Verify that PGAdapter is running on the same machine as the application that uses the PostgreSQL psycopg2 driver.

For more information, see [Start PGAdapter](https://docs.cloud.google.com/spanner/docs/pgadapter-start) .

The following example connects to PGAdapter by using TCP and runs a query:

```python
connection = psycopg2.connect(database="DATABASE_NAME",
                              host="APPLICATION_HOST",
                              port=PORT)

cursor = connection.cursor()
cursor.execute('select \'Hello World\'')
for row in cursor:
  print(row)

cursor.close()
connection.close()
```

Replace the following:

- ` APPLICATION_HOST ` : the hostname or IP address of the machine where PGAdapter is running. If PGAdapter runs on the same machine as your application, then use `localhost` . By default, PGAdapter accepts connections only from `localhost` (use `-x` only in trusted container environments, never over untrusted networks; see [Start PGAdapter](https://docs.cloud.google.com/spanner/docs/pgadapter-start) ).
- ` PORT ` : the port number where PGAdapter is running. The default port is `5432` .

### Unix domain sockets

This section explains how to use Unix domain sockets to connect to a PostgreSQL-dialect database database. Use Unix domain socket connections when you need to have the lowest possible latency.

To use Unix domain sockets, PGAdapter must be running on the same host as the client application.

The following example connects to PGAdapter by using a Unix domain socket and runs a query:

```python
connection = psycopg2.connect(database="DATABASE_NAME",
                              host="/tmp",
                              port=PORT)

cursor = connection.cursor()
cursor.execute('select \'Hello World\'')
for row in cursor:
  print(row)

cursor.close()
connection.close()
```

Replace the following:

- ` /tmp ` : the default domain socket directory for PGAdapter. If you start PGAdapter with the `-dir` command-line argument, then specify that directory instead.
- ` PORT ` : the port number where PGAdapter is running. The default port is `5432` .

## What's next

- Learn more about [PGAdapter](https://docs.cloud.google.com/spanner/docs/pgadapter) .
- For more information about PostgreSQL psycopg2 driver connection options, see [psycopg2 Connection Options](https://github.com/GoogleCloudPlatform/pgadapter/blob/-/docs/psycopg2.md) in the PGAdapter GitHub repository.
- See an [overview of drivers and ORMs](https://docs.cloud.google.com/spanner/docs/drivers-overview) supported for Spanner.
