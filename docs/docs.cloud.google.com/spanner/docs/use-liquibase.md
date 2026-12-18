---
name: documents/docs.cloud.google.com/spanner/docs/use-liquibase
uri: https://docs.cloud.google.com/spanner/docs/use-liquibase
title: Integrate Spanner with Liquibase
description: Manage and version your Spanner database schema changes using Liquibase, an open-source database-independent library.
data_source: docs.cloud.google.com
---

This page describes how to manage Spanner database schema changes with [Liquibase](https://www.liquibase.org/) for GoogleSQL-dialect databases and PostgreSQL-dialect databases.

Liquibase is an open-source database-independent library for tracking, managing, and applying database schema changes. It supports SQL as well as declarative formats such as XML, YAML, and JSON.

Liquibase can target Spanner databases. It supports all Spanner features, with some [limitations](https://github.com/cloudspannerecosystem/liquibase-spanner/blob/master/limitations.md) .

## Install Liquibase

To use Liquibase with GoogleSQL-dialect databases or PostgreSQL-dialect databases, install the Spanner Liquibase extension ( `v4.33.0.2` or later for PostgreSQL-dialect databases):

1.  Follow the instructions in the [Liquibase documentation](https://www.liquibase.org/get-started/quickstart) to install and configure Liquibase, and to take a snapshot of your database.

2.  Navigate to the Spanner Liquibase Extension releases page on GitHub and select the [latest release](https://github.com/cloudspannerecosystem/liquibase-spanner/releases/latest) ( `v4.33.0.2` or later for PostgreSQL-dialect databases).

3.  Select and download the JAR file with the name `liquibase-spanner- `` VERSION `` -all.jar` , where `VERSION` represents the extension version number. For example, `liquibase-spanner-4.33.0.4-all.jar` .

4.  Place the downloaded JAR file in the Liquibase lib directory. The JAR file includes the extension, the Spanner SDK, and the Spanner JDBC driver.

In the `liquibase.properties` configuration file, set the `url` property as follows:

```
jdbc:cloudspanner:/projects/PROJECT/instances/INSTANCE/databases/DATABASE
```

Your `liquibase.properties` configuration file can contain only this property. Other properties are optional.

## Review the Liquibase samples

### GoogleSQL

The sample change log file [changelog.yaml](https://github.com/cloudspannerecosystem/liquibase-spanner/blob/master/example/changelog.yaml) included with the Spanner Liquibase extension demonstrates many of the features of Liquibase and how to use them with Spanner.

### PostgreSQL

For examples of using Liquibase with PostgreSQL-dialect databases, see the [Spanner Liquibase extension repository](https://github.com/cloudspannerecosystem/liquibase-spanner) .

## Liquibase quickstart

This quickstart shows you how to use Liquibase to add a `Singers` table to a database.

### Before you begin

- Make sure that you have completed the preceding steps to [install](https://docs.cloud.google.com/spanner/docs/use-liquibase#install-liq) Liquibase.

- Create a Spanner instance.

- Create a GoogleSQL-dialect database or PostgreSQL-dialect database.

- Give the Spanner Liquibase extension temporary use of your Spanner user credentials for API access by running the following `gcloud` command:

  ```
  gcloud auth application-default login
  ```

### Create a changelog.yaml

1.  Enter the following YAML into your favorite editor.

    ```yaml
    databaseChangeLog:
      - preConditions:
         onFail: HALT
         onError: HALT

      - changeSet:
         id: create-singers-table
         author: spanner-examples
         changes:
           - createTable:
              tableName: Singers
              columns:
                -  column:
                    name:    SingerId
                    type:    BIGINT
                    constraints:
                      primaryKey: true
                      primaryKeyName: pk_Singers
                -  column:
                    name:    Name
                    type:    VARCHAR(255)
    ```

    This YAML defines a table called `Singers` with a primary key `SingerId` and a column called `Name` to store the singer's name.

    For PostgreSQL-dialect databases, we recommend using all lower case for table and column names. For more information, see [PostgreSQL case sensitivity](https://docs.cloud.google.com/spanner/docs/reference/postgresql/lexical#case-sensitivity) .

    Note that the `createTable` change set must include a primary key constraint, and the name of the primary key constraint must be pk\_ ` table_name ` .

2.  Save your changes as `changelog.yaml` .

### Run Liquibase

Apply the changeset in `changelog.yaml` by executing the following command:

```
liquibase --changeLogFile changelog.yaml update
```

Liquibase uses the URL that you defined in the `liquibase.properties` file. You can override the value in the file by adding the following argument to the preceding command:

```
--url URL
```

### Verify your changes

The updates in the preceding step caused the `Singer` table to be added to your database. Also, the `DATABASECHANGELOG` and `DATABASECHANGELOGLOCK` tables were added.

You can verify the existence of these tables through the Google Cloud console or Google Cloud CLI. For example, running the SQL query `SELECT * FROM INFORMATION_SCHEMA.TABLES` returns a list of all tables in your database.

```
gcloud spanner databases execute-sql DATABASE_NAME --instance=INSTANCE \
    --sql='SELECT * FROM INFORMATION_SCHEMA.TABLES'
```

You can see a record of the changes that were applied by querying the contents of `DATABASECHANGELOG` .

## What's next

- For more documentation, visit the [Spanner Liquibase Extension](https://github.com/cloudspannerecosystem/liquibase-spanner) GitHub repository.

- To learn more about Liquibase, see [Getting Started with Liquibase](https://www.liquibase.org/get-started) .
