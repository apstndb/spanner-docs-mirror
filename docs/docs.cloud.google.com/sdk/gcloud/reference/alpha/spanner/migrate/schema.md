---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema
uri: https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema
title: gcloud alpha spanner migrate schema
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud alpha spanner migrate schema - migrate schema from a source database to Cloud Spanner

SYNOPSIS

`gcloud alpha spanner migrate schema` [`--source`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema#--source) = `SOURCE` [`--target-profile`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema#--target-profile) = `TARGET_PROFILE` \[ [`--dry-run`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema#--dry-run) \] \[ [`--log-level`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema#--log-level) = `LOG_LEVEL` \] \[ [`--prefix`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema#--prefix) = `PREFIX` \] \[ [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema#--project) = `PROJECT` \] \[ [`--source-profile`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema#--source-profile) = `SOURCE_PROFILE` \] \[ [`--target`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema#--target) = `TARGET` \] \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/schema#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

`(ALPHA)` Migrate schema from a source database to Cloud Spanner.

EXAMPLES

To generate schema file from the source database:

```bash
gcloud alpha spanner migrate schema --source=postgresql < ~/cart.pg_dump
```

REQUIRED FLAGS

`--source` = `SOURCE`  
Flag for specifying source database (e.g., PostgreSQL, MySQL, DynamoDB).

`--target-profile` = `TARGET_PROFILE`  
Flag for specifying connection profile for target database (e.g., "dialect=postgresql)".

OPTIONAL FLAGS

`--dry-run`  
Flag for generating DDL and schema conversion report without creating a Cloud Spanner database.

`--log-level` = `LOG_LEVEL`  
To configure the log level for the execution (INFO, VERBOSE).

`--prefix` = `PREFIX`  
File prefix for generated files.

`--project` = `PROJECT`  
The project in which the migration job and its resources will be created.

`--source-profile` = `SOURCE_PROFILE`  
Flag for specifying connection profile for source database (e.g., "file=\<path\>,format=dump").

`--target` = `TARGET`  
Specifies the target database, defaults to Spanner (accepted values: Spanner) (default "Spanner").

GCLOUD WIDE FLAGS

These flags are available to all commands: [`--access-token-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--access-token-file) , [`--account`](https://docs.cloud.google.com/sdk/gcloud/reference#--account) , [`--billing-project`](https://docs.cloud.google.com/sdk/gcloud/reference#--billing-project) , [`--configuration`](https://docs.cloud.google.com/sdk/gcloud/reference#--configuration) , [`--flags-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--flags-file) , [`--flatten`](https://docs.cloud.google.com/sdk/gcloud/reference#--flatten) , [`--format`](https://docs.cloud.google.com/sdk/gcloud/reference#--format) , [`--help`](https://docs.cloud.google.com/sdk/gcloud/reference#--help) , [`--impersonate-service-account`](https://docs.cloud.google.com/sdk/gcloud/reference#--impersonate-service-account) , [`--log-http`](https://docs.cloud.google.com/sdk/gcloud/reference#--log-http) , [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference#--project) , [`--quiet`](https://docs.cloud.google.com/sdk/gcloud/reference#--quiet) , [`--trace-token`](https://docs.cloud.google.com/sdk/gcloud/reference#--trace-token) , [`--user-output-enabled`](https://docs.cloud.google.com/sdk/gcloud/reference#--user-output-enabled) , [`--verbosity`](https://docs.cloud.google.com/sdk/gcloud/reference#--verbosity) .

Run `$ `[`gcloud help`](https://docs.cloud.google.com/sdk/gcloud/reference) for details.

NOTES

This command is currently in alpha and might change without notice. If this command fails with API permission errors despite specifying the correct project, you might be trying to access an API with an invitation-only early access allowlist.
