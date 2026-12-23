---
name: documents/docs.cloud.google.com/spanner/docs/pg-psycopg3-connect
uri: https://docs.cloud.google.com/spanner/docs/pg-psycopg3-connect
title: Connect psycopg3 to a PostgreSQL-dialect database
description: Connect the psycopg3 Python driver to a PostgreSQL-dialect database in Spanner using PGAdapter for seamless integration.
data_source: docs.cloud.google.com
---

This page explains how to connect the [PostgreSQL psycopg3 driver](https://www.psycopg.org/psycopg3/) to a PostgreSQL-dialect database in Spanner. `psycopg3` is a Python driver for PostgreSQL.

1.  Verify that PGAdapter is running on the same machine as the application that uses the PostgreSQL psycopg3 driver.

    ```
    export GOOGLE_APPLICATION_CREDENTIALS=/CREDENTIALS_FILE_PATH/credentials.json
    docker pull gcr.io/cloud-spanner-pg-adapter/pgadapter
    docker run \
      -d -p 5432:5432 \
      -v ${GOOGLE_APPLICATION_CREDENTIALS}:${GOOGLE_APPLICATION_CREDENTIALS}:ro \
      -e GOOGLE_APPLICATION_CREDENTIALS \
      gcr.io/cloud-spanner-pg-adapter/pgadapter \
      -p PROJECT_NAME -i INSTANCE_NAME \
      -x
    ```

    For more information, see [Start PGAdapter](https://docs.cloud.google.com/spanner/docs/pgadapter-start) .

2.  Connect to PGAdapter by using TCP:

    ```python
    import psycopg

    with psycopg.connect("host=APPLICATION_HOST port=PORT dbname=DATABASE_NAME sslmode=disable") as conn:
      conn.autocommit = True
      with conn.cursor() as cur:
        cur.execute("select 'Hello world!' as hello")
        print("Greeting from Cloud Spanner PostgreSQL:", cur.fetchone()[0])
    ```

    Replace the following:

    - ` APPLICATION_HOST ` : the hostname or IP address of the machine where PGAdapter is running. If PGAdapter runs on the same machine as your application, then use `localhost` . By default, PGAdapter accepts connections only from `localhost` (use `-x` only in trusted container environments such as Docker, never over untrusted networks; see [Start PGAdapter](https://docs.cloud.google.com/spanner/docs/pgadapter-start) ).
    - ` PORT ` : the port number where PGAdapter is running. The default port is `5432` .

### Unix domain sockets

This section explains how to use Unix domain sockets to connect to a PostgreSQL-dialect database. Use Unix domain sockets for the lowest possible latency.

To use Unix domain sockets, PGAdapter must be running on the same host as the client application.

Verify the PostgreSQL JDBC driver is loaded.

```python
import psycopg

with psycopg.connect("host=/tmp
                      port=PORT
                      dbname=DATABASE_NAME") as conn:
conn.autocommit = True
with conn.cursor() as cur:
  cur.execute("select 'Hello world!' as hello")
  print("Greetings from Cloud Spanner PostgreSQL:", cur.fetchone()[0])
```

Replace the following:

- ` /tmp ` : the default domain socket directory for PGAdapter. If you start PGAdapter with the `-dir` command-line argument, then specify that directory instead.
- ` PORT ` : the port number where PGAdapter is running. The default port is `5432` .

## What's next

- Learn more about [PGAdapter](https://docs.cloud.google.com/spanner/docs/pgadapter) .
- For more information about PostgreSQL psycopg3 driver connection options, see [psycopg3 Connection Options](https://github.com/GoogleCloudPlatform/pgadapter/blob/-/docs/psycopg3.md) in the PGAdapter GitHub repository.
- See an [overview of drivers and ORMs](https://docs.cloud.google.com/spanner/docs/drivers-overview) supported for Spanner.
