---
name: documents/docs.cloud.google.com/spanner/docs/getting-started/rust
uri: https://docs.cloud.google.com/spanner/docs/getting-started/rust
title: Getting started with Spanner in Rust
description: 'Get started with Spanner in Rust: install the client library, connect to a database, and perform data operations.'
data_source: docs.cloud.google.com
---

## Objectives

In this tutorial, you perform the following tasks by using the Spanner client library for Rust:

- Create a Spanner instance and database.
- Write, read, and run SQL queries on data in the database.
- Update the database schema.
- Update data by using a read-write transaction.
- Add a secondary index to the database.
- Use the index to read and run SQL queries on data.
- Retrieve data by using a read-only transaction.

## Costs

This tutorial uses Spanner, which is a billable component of the Google Cloud. For more information about the cost of using Spanner, see [Pricing](https://cloud.google.com/spanner/pricing) .

## Before you begin

Complete the steps described in [Set up](https://docs.cloud.google.com/spanner/docs/getting-started/set-up#set_up_a_project) . The setup steps cover the following tasks:

- Creating and setting a default Google Cloud project.
- Enabling billing.
- Enabling the Cloud Spanner API.
- Setting up OAuth 2.0 to get authentication credentials to use the Cloud Spanner API.

In particular, make sure that you run [`gcloud auth application-default login`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/application-default/login) to set up your local development environment with authentication credentials.

> **Note:** If you don't plan to keep the resources that you create in this tutorial, consider creating a new Google Cloud project instead of selecting an existing project. After you finish the tutorial, you can delete the project to remove all associated resources.

## Prepare your local Rust environment

1.  If Rust isn't already installed on your development machine, [install Rust](https://www.rust-lang.org/tools/install) .

2.  Clone the sample app repository to your local machine:

    ```rust
    git clone https://github.com/googleapis/google-cloud-rust.git
    ```

3.  Change to the directory that contains the Spanner sample code:

    ```rust
    cd google-cloud-rust/src/spanner/examples
    ```

4.  Build the sample applications:

    ```rust
    cargo build
    ```

## Create a Spanner instance

When you first use Spanner, you must create an instance. An instance is an allocation of resources that Spanner databases use. When you create an instance, you choose the following:

- An *instance configuration* , which determines where your data is stored.
- The number of nodes to use, which determines the amount of serving and storage resources in your instance.

You can name your instance `test-instance` to match the examples in the rest of this tutorial.

To learn how to create a Spanner instance, see [Create an instance](https://docs.cloud.google.com/spanner/docs/create-manage-instances#create-instance) . You can create an instance by using any of the following methods:

- The Google Cloud CLI
- The Google Cloud console
- A client library (C++, C#, Go, Java, Node.js, PHP, Python, Ruby, or Rust)

## Look through the Spanner sample files

The samples repository contains a sample that shows how to use Spanner with Rust.

Take a look through the `src/spanner/examples/src/lib.rs` file, which shows how to use Spanner. The code shows how to create and use a new database. The data uses the example schema shown in the [Schema and data model](https://docs.cloud.google.com/spanner/docs/schema-and-data-model#create-interleaved-tables) page.

## Create a Spanner database

### GoogleSQL

```googlesql
cargo run --bin spanner_sample -- \
    createdatabase test-instance example-db
```

### PostgreSQL

```
cargo run --bin pg_spanner_sample -- \
    createpgdatabase test-instance example-db
```

The output is similar to the following:

```rust
Created database [projects/PROJECT_ID/instances/test-instance/databases/example-db] successfully.
```

For PostgreSQL, the output line starts with `Created PostgreSQL dialect database` .

The following code creates a database and two tables in the database.

> **Note:** The code samples in the rest of this tutorial use these two tables. If you don't run this code, create the tables by using the Google Cloud console or the gcloud CLI. For more information, see the [example schema](https://docs.cloud.google.com/spanner/docs/schema-and-data-model#create-interleaved-tables) .

### GoogleSQL

```rust
use google_cloud_lro::Poller;
use google_cloud_spanner_admin_database_v1::client::DatabaseAdmin;

pub async fn sample(
    admin_client: &DatabaseAdmin,
    instance_name: &str,
    database_id: &str,
) -> anyhow::Result<()> {
    let create_statement = format!("CREATE DATABASE `{database_id}`");
    let extra_statements = vec![
        r#"CREATE TABLE Singers (
            SingerId INT64 NOT NULL,
            FirstName STRING(1024),
            LastName STRING(1024),
            SingerInfo BYTES(MAX),
            FullName STRING(2048) AS (ARRAY_TO_STRING([FirstName, LastName], " ")) STORED
         ) PRIMARY KEY (SingerId)"#
            .to_string(),
        r#"CREATE TABLE Albums (
            SingerId INT64 NOT NULL,
            AlbumId INT64 NOT NULL,
            AlbumTitle STRING(MAX)
         ) PRIMARY KEY (SingerId, AlbumId),
         INTERLEAVE IN PARENT Singers ON DELETE CASCADE"#
            .to_string(),
    ];

    println!("Creating database {database_id}...");
    let database = admin_client
        .create_database()
        .set_parent(instance_name.to_string())
        .set_create_statement(create_statement)
        .set_extra_statements(extra_statements)
        .poller()
        .until_done()
        .await?;

    println!("Created database [{}] successfully.", database.name);
    Ok(())
}
```

### PostgreSQL

```rust
use google_cloud_lro::Poller;
use google_cloud_spanner_admin_database_v1::client::DatabaseAdmin;
use google_cloud_spanner_admin_database_v1::model::DatabaseDialect;

pub async fn sample(
    admin_client: &DatabaseAdmin,
    instance_name: &str,
    database_id: &str,
) -> anyhow::Result<()> {
    let create_statement = format!("CREATE DATABASE \"{database_id}\"");

    println!("Creating PostgreSQL dialect database {database_id}...");
    let database = admin_client
        .create_database()
        .set_parent(instance_name.to_string())
        .set_create_statement(create_statement)
        .set_database_dialect(DatabaseDialect::Postgresql)
        .poller()
        .until_done()
        .await?;

    println!(
        "Created PostgreSQL dialect database [{}] successfully.",
        database.name
    );

    // Note: PostgreSQL dialect databases do not support adding extra statements
    // in the CreateDatabase operations. We must create the database first,
    // and then apply any schema DDL updates.
    let ddl_statements = vec![
        r#"CREATE TABLE Singers (
            SingerId   bigint NOT NULL,
            FirstName  character varying(1024),
            LastName   character varying(1024),
            SingerInfo bytea,
            FullName character varying(2048) GENERATED ALWAYS AS (FirstName || ' ' || LastName) STORED,
            PRIMARY KEY (SingerId)
         )"#
        .to_string(),
        r#"CREATE TABLE Albums (
            SingerId     bigint NOT NULL,
            AlbumId      bigint NOT NULL,
            AlbumTitle   character varying(1024),
            PRIMARY KEY (SingerId, AlbumId)
         ) INTERLEAVE IN PARENT Singers ON DELETE CASCADE"#
        .to_string(),
    ];

    println!(
        "Creating Singers and Albums tables in PostgreSQL database {}...",
        database.name
    );
    admin_client
        .update_database_ddl()
        .set_database(database.name.clone())
        .set_statements(ddl_statements)
        .poller()
        .until_done()
        .await?;

    println!("Created tables successfully.");
    Ok(())
}
```

The next step is to write data to your database.

## Create a database client

Before you can read or write data, you must create a `DatabaseClient` instance:

```rust
use google_cloud_spanner::client::{DatabaseClient, Spanner};
use google_cloud_spanner_admin_database_v1::client::DatabaseAdmin;

pub async fn sample(database_name: &str) -> anyhow::Result<(DatabaseClient, DatabaseAdmin)> {
    // The builder automatically handles SPANNER_EMULATOR_HOST if set in the environment.
    let client = Spanner::builder().build().await?;

    // Creates a client that can be used to execute queries and transactions on a specific database.
    let database_client = client.database_client(database_name).build().await?;

    // Creates a client that can be used to execute DDL and other administrative operations on databases.
    let admin_client = client.database_admin_builder().build().await?;

    Ok((database_client, admin_client))
}
```

A `DatabaseClient` instance works like a long-lived connection pool. All of your interactions with Spanner must go through the client. Typically, you create a `DatabaseClient` instance when your application starts, and then reuse it to read, write, and run transactions. The client manages a long-lived multiplexed session internally.

For more information, see the [`DatabaseClient` reference](https://docs.rs/google-cloud-spanner/latest/google_cloud_spanner/client/struct.DatabaseClient.html) on Docs.rs.

## Write data with DML

You can insert data by using data manipulation language (DML) in a read-write transaction.

You can run DML statements by using the `DatabaseClient` and `Statement` structs.

### GoogleSQL

```rust
use google_cloud_spanner::client::DatabaseClient;
use google_cloud_spanner::statement::Statement;

pub async fn sample(client: &DatabaseClient) -> anyhow::Result<()> {
    let runner = client.read_write_transaction().build();

    runner
        .run(async |transaction| {
            let sql = r#"INSERT INTO Singers (SingerId, FirstName, LastName) VALUES
                       (12, 'Melissa', 'Garcia'),
                       (13, 'Russell', 'Morales'),
                       (14, 'Jacqueline', 'Long'),
                       (15, 'Dylan', 'Shaw')"#;
            let statement = Statement::builder(sql).build();
            let row_count = transaction.execute_update(statement).await?;
            println!("{row_count} records inserted.");
            Ok(())
        })
        .await?;

    Ok(())
}
```

### PostgreSQL

```rust
use google_cloud_spanner::client::DatabaseClient;
use google_cloud_spanner::statement::Statement;

pub async fn sample(client: &DatabaseClient) -> anyhow::Result<()> {
    let runner = client.read_write_transaction().build();

    runner
        .run(async |transaction| {
            let sql = r#"INSERT INTO Singers (SingerId, FirstName, LastName) VALUES
                       (12, 'Melissa', 'Garcia'),
                       (13, 'Russell', 'Morales'),
                       (14, 'Jacqueline', 'Long'),
                       (15, 'Dylan', 'Shaw')"#;
            let statement = Statement::builder(sql).build();
            let row_count = transaction.execute_update(statement).await?;
            println!("{row_count} records inserted.");
            Ok(())
        })
        .await?;

    Ok(())
}
```

Run the sample by using the `writeusingdml` argument:

### GoogleSQL

```googlesql
cargo run --bin spanner_sample -- \
    writeusingdml test-instance example-db
```

### PostgreSQL

```
cargo run --bin pg_spanner_sample -- \
    writeusingdml test-instance example-db
```

> **Note:** Spanner limits the size of a single commit. For more information, see [CRUD limit](https://docs.cloud.google.com/spanner/quotas#limits-for) .

## Write data with mutations

You can also insert data by using [mutations](https://docs.cloud.google.com/spanner/docs/modify-mutation-api) .

> **Note:** Spanner limits the size of a single commit. For more information, see [CRUD limit](https://docs.cloud.google.com/spanner/quotas#limits-for) .

## Query data with SQL

Spanner supports a SQL interface for reading data. You can access the SQL interface on the command line by using the gcloud CLI or programmatically by using the Spanner client library for Rust.

### Query data with the gcloud CLI

Run the following SQL statement to read the values of all columns from the `Albums` table:

### GoogleSQL

```googlesql
gcloud spanner databases execute-sql example-db --instance=test-instance \
    --sql='SELECT SingerId, AlbumId, AlbumTitle FROM Albums'
```

### GoogleSQL Pipe syntax

```sql
gcloud spanner databases execute-sql example-db --instance=test-instance \
    --sql='FROM Albums |> SELECT SingerId, AlbumId, AlbumTitle'
```

> **Note:** For the GoogleSQL reference, see [Standard SQL syntax in GoogleSQL](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/query-syntax) or [Pipe syntax in GoogleSQL](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/pipe-syntax) . For the PostgreSQL reference, see [PostgreSQL lexical structure and syntax](https://docs.cloud.google.com/spanner/docs/reference/postgresql/lexical) .

The output is similar to the following:

```rust
SingerId AlbumId AlbumTitle
1        1       Total Junk
1        2       Go, Go, Go
2        1       Green
2        2       Forever Hold Your Peace
2        3       Terrified
```

### Use the Spanner client library for Rust

In addition to executing a SQL statement on the command line, you can issue the same SQL statement programmatically using the Spanner client library for Rust.

You can run SQL queries by using the `DatabaseClient::single_use()` method and a `Statement` struct. The GoogleSQL sample queries the `Albums` table. The PostgreSQL sample queries the `Singers` table.

### GoogleSQL

```rust
use google_cloud_spanner::client::DatabaseClient;
use google_cloud_spanner::statement::Statement;

pub async fn sample(client: &DatabaseClient) -> anyhow::Result<()> {
    let statement = Statement::builder("SELECT SingerId, AlbumId, AlbumTitle FROM Albums").build();
    let transaction = client.single_use().build();
    let mut result_set = transaction.execute_query(statement).await?;

    println!("Listing albums:");
    while let Some(row) = result_set.next().await.transpose()? {
        let singer_id: i64 = row.get("SingerId")?;
        let album_id: i64 = row.get("AlbumId")?;
        let album_title: String = row.get("AlbumTitle")?;
        println!("SingerId: {singer_id}, AlbumId: {album_id}, AlbumTitle: {album_title}");
    }
    println!("Done listing albums.");
    Ok(())
}
```

### PostgreSQL

```rust
use google_cloud_spanner::client::DatabaseClient;
use google_cloud_spanner::statement::Statement;

pub async fn sample(client: &DatabaseClient) -> anyhow::Result<()> {
    let statement = Statement::builder(
        r#"SELECT singerid AS "SingerId", firstname as "FirstName", lastname as "LastName"
         FROM Singers"#,
    )
    .build();

    let transaction = client.single_use().build();
    let mut result_set = transaction.execute_query(statement).await?;

    while let Some(row) = result_set.next().await.transpose()? {
        let singer_id: i64 = row.get("SingerId")?;
        let first_name: String = row.get("FirstName")?;
        let last_name: String = row.get("LastName")?;
        println!("{singer_id} {first_name} {last_name}");
    }
    Ok(())
}
```

Run the sample by using the `query` argument:

### GoogleSQL

```googlesql
cargo run --bin spanner_sample -- \
    query test-instance example-db
```

### PostgreSQL

```
cargo run --bin pg_spanner_sample -- \
    query test-instance example-db
```

### Query data with a SQL parameter

If your application runs a query frequently, you can parameterize the query to improve its performance. The resulting parametric query can be cached and reused, which reduces compilation costs. For more information, see [Use query parameters to speed up frequently executed queries](https://docs.cloud.google.com/spanner/docs/sql-best-practices#query-parameters) .

The following example uses a parameter in the `WHERE` clause to query records that contain a specific value for the `LastName` column.

### GoogleSQL

```rust
use google_cloud_spanner::client::DatabaseClient;
use google_cloud_spanner::statement::Statement;

pub async fn sample(client: &DatabaseClient) -> anyhow::Result<()> {
    let statement = Statement::builder(
        "SELECT SingerId, FirstName, LastName \
         FROM Singers \
         WHERE LastName = @lastName",
    )
    .add_param("lastName", "Garcia")
    .build();

    let transaction = client.single_use().build();
    let mut result_set = transaction.execute_query(statement).await?;

    while let Some(row) = result_set.next().await.transpose()? {
        let singer_id: i64 = row.get("SingerId")?;
        let first_name: String = row.get("FirstName")?;
        let last_name: String = row.get("LastName")?;
        println!("{singer_id} {first_name} {last_name}");
    }
    Ok(())
}
```

### PostgreSQL

```rust
use google_cloud_spanner::client::DatabaseClient;
use google_cloud_spanner::statement::Statement;

pub async fn sample(client: &DatabaseClient) -> anyhow::Result<()> {
    let statement = Statement::builder(
        r#"SELECT singerid AS "SingerId", firstname as "FirstName", lastname as "LastName"
         FROM Singers
         WHERE LastName = $1"#,
    )
    .add_param("p1", "Garcia")
    .build();

    let transaction = client.single_use().build();
    let mut result_set = transaction.execute_query(statement).await?;

    while let Some(row) = result_set.next().await.transpose()? {
        let singer_id: i64 = row.get("SingerId")?;
        let first_name: String = row.get("FirstName")?;
        let last_name: String = row.get("LastName")?;
        println!("{singer_id} {first_name} {last_name}");
    }
    Ok(())
}
```

Run the sample by using the `querywithparameter` argument:

### GoogleSQL

```googlesql
cargo run --bin spanner_sample -- \
    querywithparameter test-instance example-db
```

### PostgreSQL

```
cargo run --bin pg_spanner_sample -- \
    querywithparameter test-instance example-db
```

## Read data using the read API

In addition to Spanner's SQL interface, Spanner also supports a read interface.

Use the `DatabaseClient::single_use()` method with a `ReadRequest` struct to read rows from the database. Use a `KeySet` struct to define a collection of keys and key ranges to read.

The following code shows how to read the data:

```rust
use google_cloud_spanner::client::DatabaseClient;
use google_cloud_spanner::key::KeySet;
use google_cloud_spanner::read::ReadRequest;

pub async fn sample(client: &DatabaseClient) -> anyhow::Result<()> {
    // Build a read request to read all rows in the Albums table
    let read_request = ReadRequest::builder("Albums", ["SingerId", "AlbumId", "AlbumTitle"])
        .with_keys(KeySet::all())
        .build();

    let transaction = client.single_use().build();
    let mut result_set = transaction.execute_read(read_request).await?;

    println!("Reading albums data:");
    while let Some(row) = result_set.next().await.transpose()? {
        let singer_id: i64 = row.get("SingerId")?;
        let album_id: i64 = row.get("AlbumId")?;
        let album_title: String = row.get("AlbumTitle")?;
        println!("SingerId: {singer_id}, AlbumId: {album_id}, AlbumTitle: {album_title}");
    }
    println!("Done reading albums.");

    Ok(())
}
```

Run the sample by using the `read` argument:

```rust
cargo run --bin spanner_sample -- \
    read test-instance example-db
```

## Update the database schema

This section shows how to add a new column called `MarketingBudget` to the `Albums` table. Adding a new column to an existing table requires an update to your database schema. Spanner supports updating a database schema while the database continues to serve traffic:

- You don't need to take the database offline.
- Spanner doesn't lock entire tables or columns.
- You can continue writing data to the database during the schema update.

For more information about supported schema updates and schema change performance, see [Make schema updates](https://docs.cloud.google.com/spanner/docs/schema-updates) .

### Add a column to a table

You can add a column on the command line by using the gcloud CLI or programmatically by using the Spanner client library for Rust.

#### Add a column with the gcloud CLI

Use the following [`ALTER TABLE`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-definition-language#alter_table) command to add the new column to the table:

### GoogleSQL

```googlesql
gcloud spanner databases ddl update example-db --instance=test-instance \
    --ddl='ALTER TABLE Albums ADD COLUMN MarketingBudget INT64'
```

### PostgreSQL

```
gcloud spanner databases ddl update example-db --instance=test-instance \
    --ddl='ALTER TABLE Albums ADD COLUMN MarketingBudget BIGINT'
```

The output is similar to the following:

```rust
Schema updating...done.
```

#### Use the Spanner client library for Rust

### GoogleSQL

```rust
use google_cloud_lro::Poller;
use google_cloud_spanner_admin_database_v1::client::DatabaseAdmin;

pub async fn sample(admin_client: &DatabaseAdmin, database_name: &str) -> anyhow::Result<()> {
    let statements = vec!["ALTER TABLE Albums ADD COLUMN MarketingBudget INT64"];

    admin_client
        .update_database_ddl()
        .set_database(database_name)
        .set_statements(statements)
        .poller()
        .until_done()
        .await?;

    println!("Added MarketingBudget column");
    Ok(())
}
```

### PostgreSQL

```rust
use google_cloud_lro::Poller;
use google_cloud_spanner_admin_database_v1::client::DatabaseAdmin;

pub async fn sample(admin_client: &DatabaseAdmin, database_name: &str) -> anyhow::Result<()> {
    let statements = vec!["ALTER TABLE Albums ADD COLUMN MarketingBudget bigint"];

    admin_client
        .update_database_ddl()
        .set_database(database_name)
        .set_statements(statements)
        .poller()
        .until_done()
        .await?;

    println!("Added MarketingBudget column");
    Ok(())
}
```

Run the sample by using the `addmarketingbudget` argument:

### GoogleSQL

```googlesql
cargo run --bin spanner_sample -- \
    addmarketingbudget test-instance example-db
```

### PostgreSQL

```
cargo run --bin pg_spanner_sample -- \
    addmarketingbudget test-instance example-db
```

The output is similar to the following:

```rust
Added MarketingBudget column
```

### Write data to the new column

The following code writes data to the new `MarketingBudget` column, setting the column to `100000` for the row keyed by `Albums(1, 1)` and to `500000` for the row keyed by `Albums(2, 2)` .

```rust
use google_cloud_spanner::client::DatabaseClient;
use google_cloud_spanner::mutation::Mutation;

pub async fn sample(client: &DatabaseClient) -> anyhow::Result<()> {
    let mutations = vec![
        Mutation::new_update_builder("Albums")
            .set("SingerId")
            .to(1)
            .set("AlbumId")
            .to(1)
            .set("MarketingBudget")
            .to(100000)
            .build(),
        Mutation::new_update_builder("Albums")
            .set("SingerId")
            .to(2)
            .set("AlbumId")
            .to(2)
            .set("MarketingBudget")
            .to(500000)
            .build(),
    ];

    println!("Updating MarketingBudget on Albums...");
    let write_transaction = client.write_only_transaction().build();
    write_transaction.write(mutations).await?;
    println!("Updated budget successfully.");

    Ok(())
}
```

Run the sample by using the `update` argument:

### GoogleSQL

```googlesql
cargo run --bin spanner_sample -- \
    update test-instance example-db
```

### PostgreSQL

```
cargo run --bin pg_spanner_sample -- \
    update test-instance example-db
```

You can also run a SQL query or a read call to fetch the values that you wrote.

The following code runs the query:

### GoogleSQL

```rust
use google_cloud_spanner::client::DatabaseClient;
use google_cloud_spanner::statement::Statement;

pub async fn sample(client: &DatabaseClient) -> anyhow::Result<()> {
    let statement =
        Statement::builder("SELECT SingerId, AlbumId, MarketingBudget FROM Albums").build();
    let transaction = client.single_use().build();
    let mut result_set = transaction.execute_query(statement).await?;

    while let Some(row) = result_set.next().await.transpose()? {
        let singer_id: i64 = row.get("SingerId")?;
        let album_id: i64 = row.get("AlbumId")?;
        let marketing_budget: Option<i64> = row.get("MarketingBudget")?;

        match marketing_budget {
            Some(budget) => println!("{singer_id} {album_id} {budget}"),
            None => println!("{singer_id} {album_id} NULL"),
        }
    }
    Ok(())
}
```

### PostgreSQL

```rust
use google_cloud_spanner::client::DatabaseClient;
use google_cloud_spanner::statement::Statement;

pub async fn sample(client: &DatabaseClient) -> anyhow::Result<()> {
    let statement = Statement::builder(
        r#"SELECT singerid as "SingerId", albumid as "AlbumId", marketingbudget as "MarketingBudget"
         FROM Albums"#,
    )
    .build();
    let transaction = client.single_use().build();
    let mut result_set = transaction.execute_query(statement).await?;

    while let Some(row) = result_set.next().await.transpose()? {
        let singer_id: i64 = row.get("SingerId")?;
        let album_id: i64 = row.get("AlbumId")?;
        let marketing_budget: Option<i64> = row.get("MarketingBudget")?;

        match marketing_budget {
            Some(budget) => println!("{singer_id} {album_id} {budget}"),
            None => println!("{singer_id} {album_id} NULL"),
        }
    }
    Ok(())
}
```

To query the updated values, run the sample by using the `querymarketingbudget` argument:

### GoogleSQL

```googlesql
cargo run --bin spanner_sample -- \
    querymarketingbudget test-instance example-db
```

### PostgreSQL

```
cargo run --bin pg_spanner_sample -- \
    querymarketingbudget test-instance example-db
```

## Update data with DML

You can update data by using DML in a read-write transaction.

### GoogleSQL

```rust
use google_cloud_spanner::client::DatabaseClient;
use google_cloud_spanner::statement::Statement;

pub async fn sample(client: &DatabaseClient) -> anyhow::Result<()> {
    let runner = client.read_write_transaction().build();

    runner
        .run(async |transaction| {
            // Transfer marketing budget from one album to another. We do it in a transaction to
            // ensure that the transfer is atomic.
            let select_statement1 = Statement::builder(
                r#"SELECT MarketingBudget
                 FROM Albums
                 WHERE SingerId = 2 AND AlbumId = 2"#,
            )
            .build();
            let mut result_set1 = transaction.execute_query(select_statement1).await?;
            let mut album2_budget = 0i64;
            if let Some(row) = result_set1.next().await.transpose()? {
                album2_budget = row.get("MarketingBudget")?;
            }

            let transfer = 200000i64;
            if album2_budget < transfer {
                return Ok(());
            }

            let select_statement2 = Statement::builder(
                r#"SELECT MarketingBudget
                 FROM Albums
                 WHERE SingerId = 1 AND AlbumId = 1"#,
            )
            .build();
            let mut result_set2 = transaction.execute_query(select_statement2).await?;
            let mut album1_budget = 0i64;
            if let Some(row) = result_set2.next().await.transpose()? {
                album1_budget = row.get("MarketingBudget")?;
            }

            album1_budget += transfer;
            album2_budget -= transfer;

            let update_statement1 = Statement::builder(
                r#"UPDATE Albums
                 SET MarketingBudget = @AlbumBudget
                 WHERE SingerId = 1 AND AlbumId = 1"#,
            )
            .add_param("AlbumBudget", album1_budget)
            .build();
            transaction.execute_update(update_statement1).await?;

            let update_statement2 = Statement::builder(
                r#"UPDATE Albums
                 SET MarketingBudget = @AlbumBudget
                 WHERE SingerId = 2 AND AlbumId = 2"#,
            )
            .add_param("AlbumBudget", album2_budget)
            .build();
            transaction.execute_update(update_statement2).await?;

            Ok(())
        })
        .await?;

    Ok(())
}
```

### PostgreSQL

```rust
use google_cloud_spanner::client::DatabaseClient;
use google_cloud_spanner::statement::Statement;

pub async fn sample(client: &DatabaseClient) -> anyhow::Result<()> {
    let runner = client.read_write_transaction().build();

    runner
        .run(async |transaction| {
            // Transfer marketing budget from one album to another. We do it in a transaction to
            // ensure that the transfer is atomic.
            let select_statement1 = Statement::builder(
                r#"SELECT MarketingBudget as "MarketingBudget"
                 FROM Albums
                 WHERE SingerId = 2 AND AlbumId = 2"#,
            )
            .build();
            let mut result_set1 = transaction.execute_query(select_statement1).await?;
            let mut album2_budget = 0i64;
            if let Some(row) = result_set1.next().await.transpose()? {
                album2_budget = row.get("MarketingBudget")?;
            }

            let transfer = 200000i64;
            if album2_budget < transfer {
                return Ok(());
            }

            let select_statement2 = Statement::builder(
                r#"SELECT MarketingBudget as "MarketingBudget"
                 FROM Albums
                 WHERE SingerId = 1 AND AlbumId = 1"#,
            )
            .build();
            let mut result_set2 = transaction.execute_query(select_statement2).await?;
            let mut album1_budget = 0i64;
            if let Some(row) = result_set2.next().await.transpose()? {
                album1_budget = row.get("MarketingBudget")?;
            }

            album1_budget += transfer;
            album2_budget -= transfer;

            let update_statement1 = Statement::builder(
                r#"UPDATE Albums
                 SET MarketingBudget = $1
                 WHERE SingerId = 1 AND AlbumId = 1"#,
            )
            .add_param("p1", album1_budget)
            .build();
            transaction.execute_update(update_statement1).await?;

            let update_statement2 = Statement::builder(
                r#"UPDATE Albums
                 SET MarketingBudget = $1
                 WHERE SingerId = 2 AND AlbumId = 2"#,
            )
            .add_param("p1", album2_budget)
            .build();
            transaction.execute_update(update_statement2).await?;

            Ok(())
        })
        .await?;

    Ok(())
}
```

Run the sample by using the `updateusingdml` argument:

### GoogleSQL

```googlesql
cargo run --bin spanner_sample -- \
    updateusingdml test-instance example-db
```

### PostgreSQL

```
cargo run --bin pg_spanner_sample -- \
    updateusingdml test-instance example-db
```

> **Note:** You can also [update data using mutations](https://docs.cloud.google.com/spanner/docs/modify-mutation-api#updating_rows_in_a_table) .

## Use a secondary index

Suppose you wanted to fetch all rows of `Albums` that have `AlbumTitle` values in a certain range. You could read all values from the `AlbumTitle` column using a SQL statement or a read call, and then discard the rows that don't meet the criteria, but doing this full table scan is expensive, especially for tables with a lot of rows. Instead you can speed up the retrieval of rows when searching by non-primary key columns by creating a [secondary index](https://docs.cloud.google.com/spanner/docs/secondary-indexes) on the table.

Adding a secondary index to an existing table requires a schema update. Like other schema updates, Spanner supports adding an index while the database continues to serve traffic. Spanner automatically backfills the index with your existing data. Backfills might take a few minutes to complete, but you don't need to take the database offline or avoid writing to the indexed table during this process. For more details, see [Add a secondary index](https://docs.cloud.google.com/spanner/docs/secondary-indexes#adding_an_index) .

After you add a secondary index, Spanner automatically uses it for SQL queries that are likely to run faster with the index. If you use the read interface, you must specify the index that you want to use.

### Add a secondary index

You can add an index on the command line by using the gcloud CLI or programmatically by using the Spanner client library for Rust.

#### Add a secondary index with the gcloud CLI

Use the following [`CREATE INDEX`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-definition-language#create_index) command to add an index to the database:

```bash
gcloud spanner databases ddl update example-db --instance=test-instance \
    --ddl='CREATE INDEX AlbumsByAlbumTitle ON Albums(AlbumTitle)'
```

You should see:

```rust
Schema updating...done.
```

#### Using the Spanner client library for Rust

### GoogleSQL

```rust
use google_cloud_lro::Poller;
use google_cloud_spanner_admin_database_v1::client::DatabaseAdmin;

pub async fn sample(admin_client: &DatabaseAdmin, database_name: &str) -> anyhow::Result<()> {
    let statements = vec!["CREATE INDEX AlbumsByAlbumTitle ON Albums(AlbumTitle)"];

    admin_client
        .update_database_ddl()
        .set_database(database_name)
        .set_statements(statements)
        .poller()
        .until_done()
        .await?;

    println!("Added AlbumsByAlbumTitle index");
    Ok(())
}
```

### PostgreSQL

```rust
use google_cloud_lro::Poller;
use google_cloud_spanner_admin_database_v1::client::DatabaseAdmin;

pub async fn sample(admin_client: &DatabaseAdmin, database_name: &str) -> anyhow::Result<()> {
    let statements = vec!["CREATE INDEX AlbumsByAlbumTitle ON Albums(AlbumTitle)"];

    admin_client
        .update_database_ddl()
        .set_database(database_name)
        .set_statements(statements)
        .poller()
        .until_done()
        .await?;

    println!("Added AlbumsByAlbumTitle index");
    Ok(())
}
```

Run the sample by using the `addindex` argument:

### GoogleSQL

```googlesql
cargo run --bin spanner_sample -- \
    addindex test-instance example-db
```

### PostgreSQL

```
cargo run --bin pg_spanner_sample -- \
    addindex test-instance example-db
```

Adding an index can take a few minutes. After Spanner adds the index, the output is similar to the following:

```rust
Added AlbumsByAlbumTitle index
```

### Read using the index

For SQL queries, Spanner automatically uses an appropriate index. In the read interface, you must specify the index in your request.

### GoogleSQL

```rust
use google_cloud_spanner::client::DatabaseClient;
use google_cloud_spanner::key::KeySet;
use google_cloud_spanner::read::ReadRequest;

pub async fn sample(client: &DatabaseClient) -> anyhow::Result<()> {
    let read_request = ReadRequest::builder("Albums", ["AlbumId", "AlbumTitle"])
        .with_index("AlbumsByAlbumTitle", KeySet::all())
        .build();

    let transaction = client.single_use().build();
    let mut result_set = transaction.execute_read(read_request).await?;

    while let Some(row) = result_set.next().await.transpose()? {
        let album_id: i64 = row.get(0)?;
        let album_title: String = row.get(1)?;
        println!("{album_id} {album_title}");
    }

    Ok(())
}
```

### PostgreSQL

```rust
use google_cloud_spanner::client::DatabaseClient;
use google_cloud_spanner::key::KeySet;
use google_cloud_spanner::read::ReadRequest;

pub async fn sample(client: &DatabaseClient) -> anyhow::Result<()> {
    let read_request = ReadRequest::builder("Albums", ["AlbumId", "AlbumTitle"])
        .with_index("AlbumsByAlbumTitle", KeySet::all())
        .build();

    let transaction = client.single_use().build();
    let mut result_set = transaction.execute_read(read_request).await?;

    while let Some(row) = result_set.next().await.transpose()? {
        let album_id: i64 = row.get(0)?;
        let album_title: String = row.get(1)?;
        println!("{album_id} {album_title}");
    }

    Ok(())
}
```

Run the sample by using the `readindex` argument:

### GoogleSQL

```googlesql
cargo run --bin spanner_sample -- \
    readindex test-instance example-db
```

### PostgreSQL

```
cargo run --bin pg_spanner_sample -- \
    readindex test-instance example-db
```

### Add an index for index-only reads

You might have noticed that the previous read example doesn't include reading the `MarketingBudget` column. This is because Spanner's read interface doesn't support the ability to join an index with a data table to look up values that are not stored in the index.

Create an alternate definition of `AlbumsByAlbumTitle` that stores a copy of `MarketingBudget` in the index.

#### Add a storing index with the gcloud CLI

### GoogleSQL

```googlesql
gcloud spanner databases ddl update example-db --instance=test-instance \
    --ddl='CREATE INDEX AlbumsByAlbumTitle2 ON Albums(AlbumTitle) STORING (MarketingBudget)
```

### PostgreSQL

```
gcloud spanner databases ddl update example-db --instance=test-instance \
    --ddl='CREATE INDEX AlbumsByAlbumTitle2 ON Albums(AlbumTitle) INCLUDE (MarketingBudget)
```

Adding an index can take a few minutes. After the index is added, you should see:

```rust
Schema updating...done.
```

#### Using the Spanner client library for Rust

### GoogleSQL

```rust
use google_cloud_lro::Poller;
use google_cloud_spanner_admin_database_v1::client::DatabaseAdmin;

pub async fn sample(admin_client: &DatabaseAdmin, database_name: &str) -> anyhow::Result<()> {
    let statements =
        vec!["CREATE INDEX AlbumsByAlbumTitle2 ON Albums(AlbumTitle) STORING (MarketingBudget)"];

    admin_client
        .update_database_ddl()
        .set_database(database_name)
        .set_statements(statements)
        .poller()
        .until_done()
        .await?;

    println!("Added AlbumsByAlbumTitle2 index");
    Ok(())
}
```

### PostgreSQL

```rust
use google_cloud_lro::Poller;
use google_cloud_spanner_admin_database_v1::client::DatabaseAdmin;

pub async fn sample(admin_client: &DatabaseAdmin, database_name: &str) -> anyhow::Result<()> {
    let statements =
        vec!["CREATE INDEX AlbumsByAlbumTitle2 ON Albums(AlbumTitle) INCLUDE (MarketingBudget)"];

    admin_client
        .update_database_ddl()
        .set_database(database_name)
        .set_statements(statements)
        .poller()
        .until_done()
        .await?;

    println!("Added AlbumsByAlbumTitle2 index");
    Ok(())
}
```

Run the sample by using the `addstoringindex` argument:

### GoogleSQL

```googlesql
cargo run --bin spanner_sample -- \
    addstoringindex test-instance example-db
```

### PostgreSQL

```
cargo run --bin pg_spanner_sample -- \
    addstoringindex test-instance example-db
```

Adding an index can take a few minutes.

Now you can execute a read that fetches all `AlbumId` , `AlbumTitle` , and `MarketingBudget` columns from the `AlbumsByAlbumTitle2` index:

### GoogleSQL

```rust
use google_cloud_spanner::client::DatabaseClient;
use google_cloud_spanner::key::KeySet;
use google_cloud_spanner::read::ReadRequest;

pub async fn sample(client: &DatabaseClient) -> anyhow::Result<()> {
    let read_request = ReadRequest::builder("Albums", ["AlbumId", "AlbumTitle", "MarketingBudget"])
        .with_index("AlbumsByAlbumTitle2", KeySet::all())
        .build();

    let transaction = client.single_use().build();
    let mut result_set = transaction.execute_read(read_request).await?;

    while let Some(row) = result_set.next().await.transpose()? {
        let album_id: i64 = row.get(0)?;
        let album_title: String = row.get(1)?;
        let marketing_budget: Option<i64> = row.get(2)?;

        match marketing_budget {
            Some(budget) => println!("{album_id} {album_title} {budget}"),
            None => println!("{album_id} {album_title} NULL"),
        }
    }

    Ok(())
}
```

### PostgreSQL

```rust
use google_cloud_spanner::client::DatabaseClient;
use google_cloud_spanner::key::KeySet;
use google_cloud_spanner::read::ReadRequest;

pub async fn sample(client: &DatabaseClient) -> anyhow::Result<()> {
    let read_request = ReadRequest::builder("Albums", ["AlbumId", "AlbumTitle", "MarketingBudget"])
        .with_index("AlbumsByAlbumTitle2", KeySet::all())
        .build();

    let transaction = client.single_use().build();
    let mut result_set = transaction.execute_read(read_request).await?;

    while let Some(row) = result_set.next().await.transpose()? {
        let album_id: i64 = row.get(0)?;
        let album_title: String = row.get(1)?;
        let marketing_budget: Option<i64> = row.get(2)?;

        match marketing_budget {
            Some(budget) => println!("{album_id} {album_title} {budget}"),
            None => println!("{album_id} {album_title} NULL"),
        }
    }

    Ok(())
}
```

Run the sample by using the `readstoringindex` argument:

### GoogleSQL

```googlesql
cargo run --bin spanner_sample -- \
    readstoringindex test-instance example-db
```

### PostgreSQL

```
cargo run --bin pg_spanner_sample -- \
    readstoringindex test-instance example-db
```

## Retrieve data with read-only transactions

To run more than one read at the same timestamp, use a read-only transaction. [Read-only transactions](https://docs.cloud.google.com/spanner/docs/transactions#read-only_transactions) observe a consistent prefix of the transaction commit history, so your application always gets consistent data.

The following example shows how to run a query and perform a read in the same read-only transaction:

### GoogleSQL

```rust
use google_cloud_spanner::client::DatabaseClient;
use google_cloud_spanner::key::KeySet;
use google_cloud_spanner::read::ReadRequest;
use google_cloud_spanner::statement::Statement;

pub async fn sample(client: &DatabaseClient) -> anyhow::Result<()> {
    let transaction = client.read_only_transaction().build().await?;

    // 1. Execute a query using the read-only transaction
    let statement = Statement::builder("SELECT SingerId, AlbumId, AlbumTitle FROM Albums").build();
    let mut result_set = transaction.execute_query(statement).await?;
    println!("Results from query:");
    while let Some(row) = result_set.next().await.transpose()? {
        let singer_id: i64 = row.get(0)?;
        let album_id: i64 = row.get(1)?;
        let album_title: String = row.get(2)?;
        println!("{singer_id} {album_id} {album_title}");
    }

    // 2. Execute a read using the same read-only transaction
    let read_request = ReadRequest::builder("Albums", ["SingerId", "AlbumId", "AlbumTitle"])
        .with_keys(KeySet::all())
        .build();
    let mut result_set = transaction.execute_read(read_request).await?;
    println!("Results from read:");
    while let Some(row) = result_set.next().await.transpose()? {
        let singer_id: i64 = row.get(0)?;
        let album_id: i64 = row.get(1)?;
        let album_title: String = row.get(2)?;
        println!("{singer_id} {album_id} {album_title}");
    }

    Ok(())
}
```

### PostgreSQL

```rust
use google_cloud_spanner::client::DatabaseClient;
use google_cloud_spanner::key::KeySet;
use google_cloud_spanner::read::ReadRequest;
use google_cloud_spanner::statement::Statement;

pub async fn sample(client: &DatabaseClient) -> anyhow::Result<()> {
    let transaction = client.read_only_transaction().build().await?;

    // 1. Execute a query using the read-only transaction
    let statement = Statement::builder("SELECT SingerId, AlbumId, AlbumTitle FROM Albums").build();
    let mut result_set = transaction.execute_query(statement).await?;
    println!("Results from query:");
    while let Some(row) = result_set.next().await.transpose()? {
        let singer_id: i64 = row.get(0)?;
        let album_id: i64 = row.get(1)?;
        let album_title: String = row.get(2)?;
        println!("{singer_id} {album_id} {album_title}");
    }

    // 2. Execute a read using the same read-only transaction
    let read_request = ReadRequest::builder("Albums", ["SingerId", "AlbumId", "AlbumTitle"])
        .with_keys(KeySet::all())
        .build();
    let mut result_set = transaction.execute_read(read_request).await?;
    println!("Results from read:");
    while let Some(row) = result_set.next().await.transpose()? {
        let singer_id: i64 = row.get(0)?;
        let album_id: i64 = row.get(1)?;
        let album_title: String = row.get(2)?;
        println!("{singer_id} {album_id} {album_title}");
    }

    Ok(())
}
```

Run the sample by using the `readonlytransaction` argument:

### GoogleSQL

```googlesql
cargo run --bin spanner_sample -- \
    readonlytransaction test-instance example-db
```

### PostgreSQL

```
cargo run --bin pg_spanner_sample -- \
    readonlytransaction test-instance example-db
```

## Clean up

To avoid incurring additional charges to your Cloud Billing account for the resources used in this tutorial, delete the database and the instance that you created.

### Delete the Spanner database

If you delete an instance, Spanner automatically deletes all databases within that instance. This step shows how to delete a database without deleting an instance. If you keep the instance, you continue to incur charges for it.

#### Delete the database with the gcloud CLI

Delete the `example-db` database:

```rust
gcloud spanner databases delete example-db --instance=test-instance
```

#### Delete the database in the Google Cloud console

1.  Go to the **Spanner Instances** page in the Google Cloud console.

2.  Click the instance.

3.  Click the database that you want to delete.

4.  In the **Database details** page, click **Delete** .

5.  Confirm that you want to delete the database and click **Delete** .

### Delete the Spanner instance

Deleting an instance automatically deletes all databases in that instance.

#### Delete the instance with the gcloud CLI

Delete the `test-instance` instance:

```rust
gcloud spanner instances delete test-instance
```

#### Delete the instance in the Google Cloud console

1.  Go to the **Spanner Instances** page in the Google Cloud console.

2.  Click your instance.

3.  Click **Delete** .

4.  Confirm that you want to delete the instance and click **Delete** .

## What's next

- Learn how to [access Spanner with a virtual machine instance](https://docs.cloud.google.com/spanner/docs/configure-virtual-machine-instance) .

- Learn about authorization and authentication credentials in [Authenticate to Cloud services using client libraries](https://docs.cloud.google.com/docs/authentication/getting-started) .

- Learn more about Spanner [Schema design best practices](https://docs.cloud.google.com/spanner/docs/schema-design) .
