---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/web
uri: https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/web
title: gcloud alpha spanner migrate web
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud alpha spanner migrate web - run the web UI assistant for schema migrations

SYNOPSIS

`gcloud alpha spanner migrate web` \[ [`--dataflow-template`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/web#--dataflow-template) = `DATAFLOW_TEMPLATE` \] \[ [`--log-level`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/web#--log-level) = `LOG_LEVEL` \] \[ [`--open`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/web#--open) \] \[ [`--port`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/web#--port) = `PORT` \] \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/web#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

`(ALPHA)` Run the web UI assistant for schema migrations.

EXAMPLES

To run the web UI assistant:

```bash
gcloud alpha spanner migrate web
```

FLAGS

`--dataflow-template` = `DATAFLOW_TEMPLATE`  
The google cloud storage path of the minimal downtime migration template to use to run the migration job.

`--log-level` = `LOG_LEVEL`  
To configure the log level for the execution (INFO, VERBOSE).

`--open`  
Open the Spanner migration tool web interface in the default browser.

`--port` = `PORT`  
The port in which Spanner migration tool will run, defaults to 8080

GCLOUD WIDE FLAGS

These flags are available to all commands: [`--access-token-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--access-token-file) , [`--account`](https://docs.cloud.google.com/sdk/gcloud/reference#--account) , [`--billing-project`](https://docs.cloud.google.com/sdk/gcloud/reference#--billing-project) , [`--configuration`](https://docs.cloud.google.com/sdk/gcloud/reference#--configuration) , [`--flags-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--flags-file) , [`--flatten`](https://docs.cloud.google.com/sdk/gcloud/reference#--flatten) , [`--format`](https://docs.cloud.google.com/sdk/gcloud/reference#--format) , [`--help`](https://docs.cloud.google.com/sdk/gcloud/reference#--help) , [`--impersonate-service-account`](https://docs.cloud.google.com/sdk/gcloud/reference#--impersonate-service-account) , [`--log-http`](https://docs.cloud.google.com/sdk/gcloud/reference#--log-http) , [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference#--project) , [`--quiet`](https://docs.cloud.google.com/sdk/gcloud/reference#--quiet) , [`--trace-token`](https://docs.cloud.google.com/sdk/gcloud/reference#--trace-token) , [`--user-output-enabled`](https://docs.cloud.google.com/sdk/gcloud/reference#--user-output-enabled) , [`--verbosity`](https://docs.cloud.google.com/sdk/gcloud/reference#--verbosity) .

Run `$ `[`gcloud help`](https://docs.cloud.google.com/sdk/gcloud/reference) for details.

NOTES

This command is currently in alpha and might change without notice. If this command fails with API permission errors despite specifying the correct project, you might be trying to access an API with an invitation-only early access allowlist.
