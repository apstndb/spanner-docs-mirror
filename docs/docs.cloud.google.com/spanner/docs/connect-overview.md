---
name: documents/docs.cloud.google.com/spanner/docs/connect-overview
uri: https://docs.cloud.google.com/spanner/docs/connect-overview
title: Connection options overview
description: Learn how to authenticate and connect to Spanner by using the {{dynamic_data.site_values.cloud_name_short}} console, the gcloud CLI, client libraries, drivers, or adapters.
data_source: docs.cloud.google.com
---

You can connect to Spanner through the Google Cloud console, command-line tools, client libraries, drivers, or adapters. The right option depends on your workflow and on whether your database uses the GoogleSQL or PostgreSQL dialect.

Applications and SQL tools connect to a specific database inside a Spanner instance rather than to the instance itself, so each connection identifies the project, instance, and database.

Before connecting from a command-line tool or application, prepare your Google Cloud project, enable the Cloud Spanner API, and configure credentials. For setup instructions, see [Set up your environment](https://docs.cloud.google.com/spanner/docs/getting-started/set-up) .

## Authentication

To connect to Spanner, your user account or service account must authenticate and have the required Identity and Access Management (IAM) roles on the project, instance, or database. For a list of roles, see [Predefined roles](https://docs.cloud.google.com/spanner/docs/iam#roles) .

The Google Cloud console uses the Google Account that you're signed in with. The gcloud CLI uses the credentials that you provide when you run `gcloud init` or `gcloud auth login` .

For application code, drivers, and adapters, we recommend [Application Default Credentials (ADC)](https://docs.cloud.google.com/docs/authentication/application-default-credentials) so that client libraries and drivers find credentials automatically in local development and Google Cloud environments. The Spanner CLI also uses ADC, not the credentials from `gcloud auth login` . For authentication methods and setup instructions, see [Authenticate to Spanner](https://docs.cloud.google.com/spanner/docs/authentication) .

## Google Cloud console and Spanner Studio

To define schemas, manage data, and run SQL queries in your browser without installing local client tools, use Spanner Studio in the Google Cloud console. Spanner Studio supports both GoogleSQL-dialect databases and PostgreSQL-dialect databases.

To get started in the Google Cloud console, see the following guides:

- [Create and query a database in the Google Cloud console](https://docs.cloud.google.com/spanner/docs/create-query-database-console)
- [Manage your data using the Google Cloud console](https://docs.cloud.google.com/spanner/docs/manage-data-using-console)

## Command-line tools

You can connect to Spanner from a terminal by using one of the following command-line tools:

- **Google Cloud CLI** : manage instances and databases and run SQL queries for both GoogleSQL-dialect databases and PostgreSQL-dialect databases by using `gcloud spanner` commands. See [Create and query a database using the gcloud CLI](https://docs.cloud.google.com/spanner/docs/getting-started/gcloud) and the [`gcloud spanner` command reference](https://docs.cloud.google.com/sdk/gcloud/reference/spanner) .
- **Spanner CLI** : run interactive or scripted SQL statements against GoogleSQL-dialect databases from the gcloud CLI, including meta-commands for tasks such as running SQL from a file. See [Spanner CLI quickstart](https://docs.cloud.google.com/spanner/docs/spanner-cli) .
- **`psql` for PostgreSQL-dialect databases** : connect the `psql` command-line tool to a PostgreSQL-dialect database through Spanner PG Connector ( `spgc` ), a wrapper that starts PGAdapter for you, or through a PGAdapter proxy that you run yourself. See [Connect `psql` to a PostgreSQL-dialect database](https://docs.cloud.google.com/spanner/docs/psql-connect) .

## Application connections

To connect an application to a Spanner database, choose one of the following options:

- **Client libraries** : available for C++, C#, Go, Java, Node.js, PHP, Python, Ruby, and Rust. The libraries connect over gRPC on a TLS-encrypted HTTP/2 connection, so you don't need to configure SSL or TLS. See [Spanner client libraries](https://docs.cloud.google.com/spanner/docs/reference/libraries) .
- **Open-source drivers and object-relational mappers (ORMs)** : connect GoogleSQL-dialect databases through standard database APIs and frameworks such as JDBC, the Go `database/sql` package, ADO.NET, Hibernate, Spring Data, SQLAlchemy, GORM, Entity Framework, and Active Record. The Go `database/sql` , Spanner JDBC, and ADO.NET drivers also support PostgreSQL-dialect databases, as does Hibernate through the Spanner JDBC driver. See [Overview of drivers](https://docs.cloud.google.com/spanner/docs/drivers-overview) .
- **PGAdapter and PostgreSQL drivers** : PGAdapter is a proxy that translates the PostgreSQL wire protocol to the Spanner gRPC protocol. It lets standard PostgreSQL drivers, such as the PostgreSQL JDBC driver, `pgx` , `psycopg2` , `psycopg3` , and `node-postgres` , connect to PostgreSQL-dialect databases. See [PGAdapter overview](https://docs.cloud.google.com/spanner/docs/pgadapter) .
- **Cassandra Adapter** : a local proxy that translates the Cassandra Query Language (CQL) wire protocol to the Spanner gRPC protocol so Cassandra clients can connect to Spanner databases. See [Connect to Spanner using the Cassandra Adapter](https://docs.cloud.google.com/spanner/docs/non-relational/connect-cassandra-adapter) .
- **REST and RPC APIs** : call the Cloud Spanner API directly when a client library isn't available for your runtime environment. See the [REST API reference](https://docs.cloud.google.com/spanner/docs/reference/rest) and the [RPC API reference](https://docs.cloud.google.com/spanner/docs/reference/rpc) .

## Connections from Google Cloud services

Most applications that run on Google Cloud authenticate as a service account and connect by using the Spanner client libraries. On Google Kubernetes Engine (GKE), applications authenticate by using Workload Identity Federation for GKE. Data and analytics services, such as Dataflow and Looker, provide their own Spanner connectors. For service-specific connection guides, see the following pages:

- **Compute Engine** : [Using Spanner in a virtual machine instance](https://docs.cloud.google.com/spanner/docs/configure-virtual-machine-instance)
- **GKE** : [Connect Spanner with a GKE cluster](https://docs.cloud.google.com/spanner/docs/connect-gke-cluster)
- **Other Google Cloud services** (such as Cloud Run, App Engine, Dataflow, and Looker): [Connect to Spanner from other Google Cloud services](https://docs.cloud.google.com/spanner/docs/integrate-google-cloud-platform)

## What's next

- [Set up your environment](https://docs.cloud.google.com/spanner/docs/getting-started/set-up) to configure your Google Cloud project, enable the Cloud Spanner API, and set up authentication.
- [Create and query a database in the Google Cloud console](https://docs.cloud.google.com/spanner/docs/create-query-database-console) to try Spanner in your browser.
- [Install a client library](https://docs.cloud.google.com/spanner/docs/reference/libraries) for your programming language.
- [Compare supported drivers and ORMs](https://docs.cloud.google.com/spanner/docs/drivers-overview) by SQL dialect.
