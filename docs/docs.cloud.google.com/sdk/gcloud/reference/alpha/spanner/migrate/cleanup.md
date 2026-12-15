---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/cleanup
uri: https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/cleanup
title: gcloud alpha spanner migrate cleanup
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud alpha spanner migrate cleanup - cleanup migration resources given a data migration job id

SYNOPSIS

`gcloud alpha spanner migrate cleanup` [`--job-id`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/cleanup#--job-id) = `JOB_ID` [`--target-profile`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/cleanup#--target-profile) = `TARGET_PROFILE` \[ [`--data-shard-ids`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/cleanup#--data-shard-ids) = `DATA_SHARD_IDS` \] \[ [`--dataflow`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/cleanup#--dataflow) \] \[ [`--datastream`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/cleanup#--datastream) \] \[ [`--log-level`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/cleanup#--log-level) = `LOG_LEVEL` \] \[ [`--monitoring`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/cleanup#--monitoring) \] \[ [`--pub-sub`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/cleanup#--pub-sub) \] \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/spanner/migrate/cleanup#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

`(ALPHA)` Cleanup migration resources given a data migration job id.

EXAMPLES

To cleanup resources for a data migration job, specify the jobId and the boolean flags for the resources that need to be cleaned up. For sharded migrations, specific data shard Ids can also be provided.

```bash
For a all shards of a sharded migration, or a non-sharded migration:
gcloud alpha spanner migrate cleanup --job-id="XXX" --target-profile="XXX" --datastream --dataflow --pub-sub --monitoring
```

```bash
For a subset of shards of a sharded migration:
gcloud alpha spanner migrate cleanup --job-id="XXX" --data-shard-ids="lorem,epsum" --target-profile="XXX" --datastream --dataflow --pub-sub --monitoring
```

REQUIRED FLAGS

`--job-id` = `JOB_ID`  
The job Id of an existing migration job.

`--target-profile` = `TARGET_PROFILE`  
Flag for specifying connection profile for target database (e.g., "dialect=postgresql)".

OPTIONAL FLAGS

`--data-shard-ids` = `DATA_SHARD_IDS`  
Relevant to sharded migrations. Optional comma separated list of data shard Ids, if nothing is specified, all shards are cleaned up.

`--dataflow`  
Cleanup dataflow resource(s).

`--datastream`  
Cleanup datastream resource(s).

`--log-level` = `LOG_LEVEL`  
To configure the log level for the execution (INFO, VERBOSE).

`--monitoring`  
Cleanup monitoring dashboard(s).

`--pub-sub`  
Cleanup pubsub resource(s).

GCLOUD WIDE FLAGS

These flags are available to all commands: [`--access-token-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--access-token-file) , [`--account`](https://docs.cloud.google.com/sdk/gcloud/reference#--account) , [`--billing-project`](https://docs.cloud.google.com/sdk/gcloud/reference#--billing-project) , [`--configuration`](https://docs.cloud.google.com/sdk/gcloud/reference#--configuration) , [`--flags-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--flags-file) , [`--flatten`](https://docs.cloud.google.com/sdk/gcloud/reference#--flatten) , [`--format`](https://docs.cloud.google.com/sdk/gcloud/reference#--format) , [`--help`](https://docs.cloud.google.com/sdk/gcloud/reference#--help) , [`--impersonate-service-account`](https://docs.cloud.google.com/sdk/gcloud/reference#--impersonate-service-account) , [`--log-http`](https://docs.cloud.google.com/sdk/gcloud/reference#--log-http) , [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference#--project) , [`--quiet`](https://docs.cloud.google.com/sdk/gcloud/reference#--quiet) , [`--trace-token`](https://docs.cloud.google.com/sdk/gcloud/reference#--trace-token) , [`--user-output-enabled`](https://docs.cloud.google.com/sdk/gcloud/reference#--user-output-enabled) , [`--verbosity`](https://docs.cloud.google.com/sdk/gcloud/reference#--verbosity) .

Run `$ `[`gcloud help`](https://docs.cloud.google.com/sdk/gcloud/reference) for details.

NOTES

This command is currently in alpha and might change without notice. If this command fails with API permission errors despite specifying the correct project, you might be trying to access an API with an invitation-only early access allowlist.
