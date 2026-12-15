---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/databases/import
uri: https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/databases/import
title: gcloud alpha spanner databases import
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud alpha spanner databases import - import data from various source files to Cloud Spanner

SYNOPSIS

`gcloud alpha spanner databases import` [`--database`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/databases/import#--database) = `DATABASE` [`--instance`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/databases/import#--instance) = `INSTANCE` [`--source-format`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/databases/import#--source-format) = `SOURCE_FORMAT` [`--source-uri`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/databases/import#--source-uri) = `SOURCE_URI` \[ [`--csv-field-delimiter`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/databases/import#--csv-field-delimiter) = `CSV_FIELD_DELIMITER` \] \[ [`--csv-line-delimiter`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/databases/import#--csv-line-delimiter) = `CSV_LINE_DELIMITER` \] \[ [`--database-dialect`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/databases/import#--database-dialect) = `DATABASE_DIALECT` \] \[ [`--schema-uri`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/databases/import#--schema-uri) = `SCHEMA_URI` \] \[ [`--table-name`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/databases/import#--table-name) = `TABLE_NAME` \] \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/databases/import#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

`(ALPHA)` Import data from various source files to Cloud Spanner.

EXAMPLES

To import data from a source file to Cloud Spanner:

```bash
gcloud alpha spanner databases import --instance=instanceA --database=databaseA --table-name=tableA --source-uri=gs://bucket/data.csv --source-format=csv --schema-uri=gs://bucket/schema.json
```

```bash
gcloud alpha spanner databases import --instance=instanceA --database=databaseA --source-uri=gs://bucket/dump.sql --source-format=mysqldump
```

REQUIRED FLAGS

`--database` = `DATABASE`  
Cloud Spanner database ID.

`--instance` = `INSTANCE`  
Cloud Spanner instance ID.

`--source-format` = `SOURCE_FORMAT`  
Format of the file with data to import.Supported formats: csv or mysqldump or pgdump

`--source-uri` = `SOURCE_URI`  
URI of the file with data to import

OPTIONAL FLAGS

`--csv-field-delimiter` = `CSV_FIELD_DELIMITER`  
Field delimiter for CSV files.

`--csv-line-delimiter` = `CSV_LINE_DELIMITER`  
Line delimiter for CSV files.

`--database-dialect` = `DATABASE_DIALECT`  
Dialect for the spanner database. `DATABASE_DIALECT` must be one of: `POSTGRESQL` , `GOOGLE_STANDARD_SQL` .

`--schema-uri` = `SCHEMA_URI`  
URI of the file with schema of the data to import

`--table-name` = `TABLE_NAME`  
Cloud Spanner table name

GCLOUD WIDE FLAGS

These flags are available to all commands: [`--access-token-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--access-token-file) , [`--account`](https://docs.cloud.google.com/sdk/gcloud/reference#--account) , [`--billing-project`](https://docs.cloud.google.com/sdk/gcloud/reference#--billing-project) , [`--configuration`](https://docs.cloud.google.com/sdk/gcloud/reference#--configuration) , [`--flags-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--flags-file) , [`--flatten`](https://docs.cloud.google.com/sdk/gcloud/reference#--flatten) , [`--format`](https://docs.cloud.google.com/sdk/gcloud/reference#--format) , [`--help`](https://docs.cloud.google.com/sdk/gcloud/reference#--help) , [`--impersonate-service-account`](https://docs.cloud.google.com/sdk/gcloud/reference#--impersonate-service-account) , [`--log-http`](https://docs.cloud.google.com/sdk/gcloud/reference#--log-http) , [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference#--project) , [`--quiet`](https://docs.cloud.google.com/sdk/gcloud/reference#--quiet) , [`--trace-token`](https://docs.cloud.google.com/sdk/gcloud/reference#--trace-token) , [`--user-output-enabled`](https://docs.cloud.google.com/sdk/gcloud/reference#--user-output-enabled) , [`--verbosity`](https://docs.cloud.google.com/sdk/gcloud/reference#--verbosity) .

Run `$ `[`gcloud help`](https://docs.cloud.google.com/sdk/gcloud/reference) for details.

NOTES

This command is currently in alpha and might change without notice. If this command fails with API permission errors despite specifying the correct project, you might be trying to access an API with an invitation-only early access allowlist.
