---
name: documents/docs.cloud.google.com/spanner/docs/pg-node-postgres-connect
uri: https://docs.cloud.google.com/spanner/docs/pg-node-postgres-connect
title: Connect node-postgres to a PostgreSQL-dialect database
description: Connect the node-postgres Node.js driver to a PostgreSQL-dialect database in Spanner using PGAdapter for seamless integration.
data_source: docs.cloud.google.com
---

To query and manage data in Spanner from your Node.js applications, you can connect the PostgreSQL node-postgres driver to a PostgreSQL-dialect database. PGAdapter routes connections by using standard TCP or Unix domain sockets for lower latency.

## Connect to a PostgreSQL-dialect database

To connect the PostgreSQL node-postgres driver to a PostgreSQL-dialect database, follow these steps:

1.  Verify that PGAdapter is running on the same machine as the application that connects by using the PostgreSQL node-postgres driver.

    For more information, see [Start PGAdapter](https://docs.cloud.google.com/spanner/docs/pgadapter-start) .

2.  Specify the database server host and port in the node-postgres connection properties:

    ```typescript
    const { Client } = require('pg');
    const client = new Client({
      host: 'APPLICATION_HOST',
      port: PORT,
      database: 'DATABASE_NAME',
    });
    await client.connect();
    const res = await client.query("select 'Hello world!' as hello");
    console.log(res.rows[0].hello);
    await client.end();
    ```

    Replace the following:

    - ` APPLICATION_HOST ` : the hostname or IP address of the machine where PGAdapter is running. If PGAdapter runs on the same machine as your application, you can use `localhost` . By default, PGAdapter accepts connections only from `localhost` (use `-x` only in trusted container environments such as Docker; see [Start PGAdapter](https://docs.cloud.google.com/spanner/docs/pgadapter-start) ).
    - ` PORT ` : the port number where PGAdapter is running. The default port is `5432` .

## Unix domain sockets

This section explains how to use Unix domain sockets to connect the PostgreSQL node-postgres driver to a PostgreSQL-dialect database. Use Unix domain socket connections when you need to have the lowest possible latency.

To use Unix domain sockets, PGAdapter must be running on the same host as the client application.

The following example connects to PGAdapter by using a Unix domain socket and runs a query:

```typescript
const client = new Client({
  host: '/tmp',
  port: PORT,
  database: 'DATABASE_NAME',
});
await client.connect();
const res = await client.query("select 'Hello world!' as hello");
console.log(res.rows[0].hello);
await client.end();
```

Replace the following:

- ` /tmp ` : the Unix domain socket directory for PGAdapter. The default is `/tmp` . If you start PGAdapter with the `-dir` command-line option, use that directory.
- ` PORT ` : the port number where PGAdapter is running. The default port is `5432` .

## What's next

- Learn more about [PGAdapter](https://docs.cloud.google.com/spanner/docs/pgadapter) .
- For more information about PostgreSQL node-postgres driver connection options, see [node-postgres Connection Options](https://github.com/GoogleCloudPlatform/pgadapter/blob/-/docs/node-postgres.md) in the PGAdapter GitHub repository.
- See an [overview of drivers and ORMs](https://docs.cloud.google.com/spanner/docs/drivers-overview) supported for Spanner.
