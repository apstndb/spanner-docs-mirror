---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/spanner/backup-schedules/describe
uri: https://docs.cloud.google.com/sdk/gcloud/reference/spanner/backup-schedules/describe
title: gcloud spanner backup-schedules describe
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud spanner backup-schedules describe - describe a Cloud Spanner backup schedule

SYNOPSIS

`gcloud spanner backup-schedules describe` ( [`BACKUP_SCHEDULE`](https://docs.cloud.google.com/sdk/gcloud/reference/spanner/backup-schedules/describe#BACKUP_SCHEDULE) : [`--database`](https://docs.cloud.google.com/sdk/gcloud/reference/spanner/backup-schedules/describe#--database) = `DATABASE` [`--instance`](https://docs.cloud.google.com/sdk/gcloud/reference/spanner/backup-schedules/describe#--instance) = `INSTANCE` ) \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/spanner/backup-schedules/describe#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

Describe a Cloud Spanner backup schedule.

EXAMPLES

To describe a Cloud Spanner backup schedule, run:

```bash
gcloud spanner backup-schedules describe backup-schedule-id --instance=instance-id --database=database-id
```

POSITIONAL ARGUMENTS

Backup schedule resource - The Cloud Spanner backup schedule to describe. The arguments in this group can be used to specify the attributes of this resource. (NOTE) Some attributes are not given arguments in this group but can be set in other ways.

To set the `project` attribute:

- provide the argument `backup_schedule` on the command line with a fully specified name;
- provide the argument `--project` on the command line;
- set the property `core/project` .

This must be specified.

`BACKUP_SCHEDULE`  
ID of the backup-schedule or fully qualified identifier for the backup-schedule.

To set the `backup-schedule` attribute:

- provide the argument `backup_schedule` on the command line.

This positional argument must be specified if any of the other arguments in this group are specified.

`--database` = `DATABASE`  
The Cloud Spanner database for the backup-schedule.

To set the `database` attribute:

- provide the argument `backup_schedule` on the command line with a fully specified name;
- provide the argument `--database` on the command line.

`--instance` = `INSTANCE`  
The Cloud Spanner instance for the backup-schedule.

To set the `instance` attribute:

- provide the argument `backup_schedule` on the command line with a fully specified name;
- provide the argument `--instance` on the command line;
- set the property `spanner/instance` .

GCLOUD WIDE FLAGS

These flags are available to all commands: [`--access-token-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--access-token-file) , [`--account`](https://docs.cloud.google.com/sdk/gcloud/reference#--account) , [`--billing-project`](https://docs.cloud.google.com/sdk/gcloud/reference#--billing-project) , [`--configuration`](https://docs.cloud.google.com/sdk/gcloud/reference#--configuration) , [`--flags-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--flags-file) , [`--flatten`](https://docs.cloud.google.com/sdk/gcloud/reference#--flatten) , [`--format`](https://docs.cloud.google.com/sdk/gcloud/reference#--format) , [`--help`](https://docs.cloud.google.com/sdk/gcloud/reference#--help) , [`--impersonate-service-account`](https://docs.cloud.google.com/sdk/gcloud/reference#--impersonate-service-account) , [`--log-http`](https://docs.cloud.google.com/sdk/gcloud/reference#--log-http) , [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference#--project) , [`--quiet`](https://docs.cloud.google.com/sdk/gcloud/reference#--quiet) , [`--trace-token`](https://docs.cloud.google.com/sdk/gcloud/reference#--trace-token) , [`--user-output-enabled`](https://docs.cloud.google.com/sdk/gcloud/reference#--user-output-enabled) , [`--verbosity`](https://docs.cloud.google.com/sdk/gcloud/reference#--verbosity) .

Run `$ `[`gcloud help`](https://docs.cloud.google.com/sdk/gcloud/reference) for details.

NOTES

These variants are also available:

```bash
gcloud alpha spanner backup-schedules describe
```

```bash
gcloud beta spanner backup-schedules describe
```
