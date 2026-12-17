---
name: documents/docs.cloud.google.com/spanner/docs/load-sample-data
uri: https://docs.cloud.google.com/spanner/docs/load-sample-data
title: Load sample data
description: Load sample datasets into your Spanner database to explore features and test application integrations.
data_source: docs.cloud.google.com
---

To test schemas, queries, and applications before a production migration, you can load sample CSV data into Spanner. This document shows you how to batch load your CSV files into BigQuery and then export the data to Spanner by using [BigQuery reverse ETL](https://docs.cloud.google.com/bigquery/docs/export-to-spanner) .

## Before you begin

1.  [Install the Google Cloud CLI](https://docs.cloud.google.com/sdk/docs/install) or use [Cloud Shell](https://docs.cloud.google.com/shell/docs/launching-cloud-shell) , which has all the necessary tools pre-installed.

2.  To get the permissions that you need to export BigQuery data to Spanner, ask your administrator to grant you the following IAM roles on your project:

    - Export data from a BigQuery table: BigQuery Data Viewer ( `roles/bigquery.dataViewer` )
    - Run an export job: BigQuery User ( `roles/bigquery.user` )
    - Write data to a Spanner table: Spanner Database User ( `roles/spanner.databaseUser` )

    For more information about granting roles, see [Manage access to projects, folders, and organizations](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

    You might also be able to get the required permissions through [custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles) or other [predefined roles](https://docs.cloud.google.com/iam/docs/roles-overview#predefined) .

## Load sample data to Spanner

The following instructions are performed using the [BigQuery reverse ETL](https://docs.cloud.google.com/bigquery/docs/export-to-spanner) workflow and the [gcloud CLI](https://docs.cloud.google.com/sdk) .

1.  Set a default project on the gcloud CLI using the following command:

    ```bash
    gcloud config set project PROJECT_ID
    ```

2.  Export the source data in the CSV file format. Consider using [`pg_dump`](https://www.postgresql.org/docs/current/app-pgdump.html) for PostgreSQL databases or [`mysqldump`](https://dev.mysql.com/doc/refman/8.4/en/mysqldump.html) for MySQL databases tools to convert your sample data into the CSV file format.

    > **Note:** If you are working with sample data that's not available in the CSV file format, then consider [batch loading](https://docs.cloud.google.com/bigquery/docs/batch-loading-data) the sample data to BigQuery.

3.  Load the data into BigQuery by using the following `bq` commands:

    1.  Create a BigQuery dataset.

        ```bash
        bq mk BQ_DATASET
        ```

    2.  Batch load the data into a new BigQuery table.

        ```bash
        bq load \
        --source_format=CSV \
        --autodetect \
        --allow_quoted_newlines \
        BQ_DATASET.BQ_TABLE /path/to/file
        ```

        Alternatively, you can batch load the data from a Cloud Storage file.

        ```bash
        bq load \
        --source_format=CSV \
        --autodetect \
        --allow_quoted_newlines \
        BQ_DATASET.BQ_TABLE gs://BUCKET/FILE
        ```

4.  Create a Spanner schema that matches the imported ` BQ_TABLE ` by using the following command:

    ```bash
    gcloud spanner databases ddl update SPANNER_DATABASE \
     --instance=SPANNER_INSTANCE \
     --ddl="CREATE TABLE SPANNER_TABLE ..."
    ```

    For more information, see [Update Spanner schema](https://docs.cloud.google.com/spanner/docs/getting-started/gcloud#create-database) .

5.  Export data from BigQuery to Spanner by using the following command:

    ```bash
    bq --use_legacy_sql=false 'EXPORT DATA OPTIONS(
         uri="https://spanner.googleapis.com/projects/PROJECT_ID/instances/SPANNER_INSTANCE/databases/SPANNER_DATABASE"
         format='CLOUD_SPANNER'
         spanner_options="""{ "table": "SPANNER_TABLE" }"""
         ) AS
         SELECT *
         FROM BQ_DATASET.BQ_TABLE;'
    ```

## What's next

- [Migration overview](https://docs.cloud.google.com/spanner/docs/migration-overview)
