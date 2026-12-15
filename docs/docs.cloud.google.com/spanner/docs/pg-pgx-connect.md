---
name: documents/docs.cloud.google.com/spanner/docs/pg-pgx-connect
uri: https://docs.cloud.google.com/spanner/docs/pg-pgx-connect
title: Connect pgx to a PostgreSQL-dialect database
description: Connect to Spanner PostgreSQL-dialect databases from Go applications using the pgx driver and PGAdapter.
data_source: docs.cloud.google.com
---

This page explains how to connect the PostgreSQL pgx driver to a PostgreSQL-dialect database in Spanner. `pgx` is a Go driver for PostgreSQL.

Verify that PGAdapter is running on the same machine as the application that connects by using the PostgreSQL pgx driver.

For more information, see [Start PGAdapter](https://docs.cloud.google.com/spanner/docs/pgadapter-start) .

- `pgx` doesn't require a username or password in the connection string (when omitted, it defaults to the current OS user and an empty password; a placeholder username is only needed in environments where the OS user can't be resolved). PGAdapter ignores the username and password.
- By default, PGAdapter disables SSL. `pgx` by default first tries to connect with SSL enabled. Disabling SSL in the connection request speeds up the connection process because the connection then requires one fewer round trip.

The following example connects to the database with a placeholder username and password and with SSL disabled, and then runs a query:

```go
connString := "postgres://uid:pwd@APPLICATION_HOST:PORT/DATABASE_NAME?sslmode=disable"
ctx := context.Background()
conn, err := pgx.Connect(ctx, connString)
if err != nil {
  return err
}
defer conn.Close(ctx)

var greeting string
err = conn.QueryRow(ctx, "select 'Hello world!' as hello").Scan(&greeting)
if err != nil {
  return err
}
fmt.Printf("Greeting from Cloud Spanner PostgreSQL: %v\n", greeting)
```

Replace the following:

- ` APPLICATION_HOST ` : the hostname or IP address of the machine where PGAdapter is running. If PGAdapter runs on the same machine as your application, you can use `localhost` . By default, PGAdapter accepts connections only from `localhost` (use `-x` only in trusted container environments, never over untrusted networks; see [Start PGAdapter](https://docs.cloud.google.com/spanner/docs/pgadapter-start) ).
- ` PORT ` : the port number where PGAdapter is running. The default port is `5432` .

### Unix domain sockets

This section explains how to use Unix domain sockets to connect the PostgreSQL pgx driver to a PostgreSQL-dialect database. Use Unix domain sockets for the lowest possible latency.

To use Unix domain sockets, PGAdapter must be running on the same host as the client application.

The following example connects to PGAdapter by using a Unix domain socket and runs a query:

```go
connString := "host=/tmp port=PORT database=DATABASE_NAME"
ctx := context.Background()
conn, err := pgx.Connect(ctx, connString)
if err != nil {
    return err
}
defer conn.Close(ctx)

var greeting string
err = conn.QueryRow(ctx, "select 'Hello world!' as hello").Scan(&greeting)
if err != nil {
    return err
}
fmt.Printf("Greeting from Cloud Spanner PostgreSQL: %v\n", greeting)
```

Replace the following:

- ` /tmp ` : the directory where PGAdapter creates its Unix domain socket. The default is `/tmp` . If you start PGAdapter with the `-dir` command-line argument, use that directory instead.
- ` PORT ` : the port number where PGAdapter is running. The default port is `5432` .

## What's next

- Learn more about [PGAdapter](https://docs.cloud.google.com/spanner/docs/pgadapter) .
- Learn more about [pgx Connection Options](https://github.com/GoogleCloudPlatform/pgadapter/blob/-/docs/pgx.md) in the PGAdapter GitHub repository.
- See an [overview of drivers and ORMs](https://docs.cloud.google.com/spanner/docs/drivers-overview) supported for Spanner.
