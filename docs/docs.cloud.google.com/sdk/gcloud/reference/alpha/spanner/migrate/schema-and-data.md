---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema-and-data
uri: https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema-and-data
title: gcloud alpha spanner migrate schema-and-data
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud alpha spanner migrate schema-and-data - migrate data from a source database to Cloud Spanner given a schema

SYNOPSIS

`gcloud alpha spanner migrate schema-and-data` [`--source`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema-and-data#--source) = `SOURCE` [`--target-profile`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema-and-data#--target-profile) = `TARGET_PROFILE` \[ [`--dataflow-template`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema-and-data#--dataflow-template) = `DATAFLOW_TEMPLATE` \] \[ [`--dry-run`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema-and-data#--dry-run) \] \[ [`--log-level`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema-and-data#--log-level) = `LOG_LEVEL` \] \[ [`--prefix`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema-and-data#--prefix) = `PREFIX` \] \[ [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema-and-data#--project) = `PROJECT` \] \[ [`--skip-foreign-keys`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema-and-data#--skip-foreign-keys) \] \[ [`--source-profile`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema-and-data#--source-profile) = `SOURCE_PROFILE` \] \[ [`--target`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema-and-data#--target) = `TARGET` \] \[ [`--write-limit`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema-and-data#--write-limit) = `WRITE_LIMIT` \] \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema-and-data#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

`(ALPHA)` Migrate data from a source database to Cloud Spanner given a schema.

EXAMPLES

To generate schema and copy data to Cloud Spanner from a source database:

```bash
gcloud alpha spanner migrate schema-and-data --source=postgresql < ~/cart.pg_dump --target-profile='instance=spanner-instance'
```

REQUIRED FLAGS

`--source` = `SOURCE`  
Flag for specifying source database (e.g., PostgreSQL, MySQL, DynamoDB).

`--target-profile` = `TARGET_PROFILE`  
Flag for specifying connection profile for target database (e.g., "dialect=postgresql)".

OPTIONAL FLAGS

`--dataflow-template` = `DATAFLOW_TEMPLATE`  
The google cloud storage path of the minimal downtime migration template to use to run the migration job.

`--dry-run`  
Flag for generating DDL and schema conversion report without creating a Cloud Spanner database.

`--log-level` = `LOG_LEVEL`  
To configure the log level for the execution (INFO, VERBOSE).

`--prefix` = `PREFIX`  
File prefix for generated files.

`--project` = `PROJECT`  
The project in which the migration job and its resources will be created.

`--skip-foreign-keys`  
Skip creating foreign keys after data migration is complete.

`--source-profile` = `SOURCE_PROFILE`  
Flag for specifying connection profile for source database (e.g., "file=\<path\>,format=dump").

`--target` = `TARGET`  
Specifies the target database, defaults to Spanner (accepted values: Spanner) (default "Spanner").

`--write-limit` = `WRITE_LIMIT`  
Number of parallel writers to Cloud Spanner during bulk data migrations (default 40).

GCLOUD WIDE FLAGS

These flags are available to all commands: [`--access-token-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--access-token-file) , [`--account`](https://docs.cloud.google.com/sdk/gcloud/reference#--account) , [`--billing-project`](https://docs.cloud.google.com/sdk/gcloud/reference#--billing-project) , [`--configuration`](https://docs.cloud.google.com/sdk/gcloud/reference#--configuration) , [`--flags-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--flags-file) , [`--flatten`](https://docs.cloud.google.com/sdk/gcloud/reference#--flatten) , [`--format`](https://docs.cloud.google.com/sdk/gcloud/reference#--format) , [`--help`](https://docs.cloud.google.com/sdk/gcloud/reference#--help) , [`--impersonate-service-account`](https://docs.cloud.google.com/sdk/gcloud/reference#--impersonate-service-account) , [`--log-http`](https://docs.cloud.google.com/sdk/gcloud/reference#--log-http) , [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference#--project) , [`--quiet`](https://docs.cloud.google.com/sdk/gcloud/reference#--quiet) , [`--trace-token`](https://docs.cloud.google.com/sdk/gcloud/reference#--trace-token) , [`--user-output-enabled`](https://docs.cloud.google.com/sdk/gcloud/reference#--user-output-enabled) , [`--verbosity`](https://docs.cloud.google.com/sdk/gcloud/reference#--verbosity) .

Run `$ `[`gcloud help`](https://docs.cloud.google.com/sdk/gcloud/reference) for details.

NOTES

This command is currently in alpha and might change without notice. If this command fails with API permission errors despite specifying the correct project, you might be trying to access an API with an invitation-only early access allowlist.
