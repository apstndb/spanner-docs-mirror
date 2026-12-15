---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/spanner/databases/set-iam-policy
uri: https://docs.cloud.google.com/sdk/gcloud/reference/spanner/databases/set-iam-policy
title: gcloud spanner databases set-iam-policy
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud spanner databases set-iam-policy - set the IAM policy for a Cloud Spanner database

SYNOPSIS

`gcloud spanner databases set-iam-policy` ( [`DATABASE`](https://docs.cloud.google.com/sdk/gcloud/reference/spanner/databases/set-iam-policy#DATABASE) : [`--instance`](https://docs.cloud.google.com/sdk/gcloud/reference/spanner/databases/set-iam-policy#--instance) = `INSTANCE` ) [`POLICY_FILE`](https://docs.cloud.google.com/sdk/gcloud/reference/spanner/databases/set-iam-policy#POLICY_FILE) \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/spanner/databases/set-iam-policy#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

Set the IAM policy for a Cloud Spanner database.

EXAMPLES

The following command reads an IAM policy defined in a JSON file `policy.json` and sets it for a spanner database with the ID `my-database-id` :

```bash
gcloud spanner databases set-iam-policy my-database-id --instance=my-instance-id policy.json
```

See <https://cloud.google.com/iam/docs/managing-policies> for details of the policy file format and contents.

POSITIONAL ARGUMENTS

Database resource - The Cloud Spanner database to set IAM policy binding for. The arguments in this group can be used to specify the attributes of this resource. (NOTE) Some attributes are not given arguments in this group but can be set in other ways.

To set the `project` attribute:

- provide the argument `database` on the command line with a fully specified name;
- provide the argument `--project` on the command line;
- set the property `core/project` .

This must be specified.

`DATABASE`  
ID of the database or fully qualified identifier for the database.

To set the `database` attribute:

- provide the argument `database` on the command line.

This positional argument must be specified if any of the other arguments in this group are specified.

`--instance` = `INSTANCE`  
The Cloud Spanner instance for the database.

To set the `instance` attribute:

- provide the argument `database` on the command line with a fully specified name;
- provide the argument `--instance` on the command line;
- set the property `spanner/instance` .

`POLICY_FILE`

Name of JSON or YAML file with the IAM policy.

GCLOUD WIDE FLAGS

These flags are available to all commands: [`--access-token-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--access-token-file) , [`--account`](https://docs.cloud.google.com/sdk/gcloud/reference#--account) , [`--billing-project`](https://docs.cloud.google.com/sdk/gcloud/reference#--billing-project) , [`--configuration`](https://docs.cloud.google.com/sdk/gcloud/reference#--configuration) , [`--flags-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--flags-file) , [`--flatten`](https://docs.cloud.google.com/sdk/gcloud/reference#--flatten) , [`--format`](https://docs.cloud.google.com/sdk/gcloud/reference#--format) , [`--help`](https://docs.cloud.google.com/sdk/gcloud/reference#--help) , [`--impersonate-service-account`](https://docs.cloud.google.com/sdk/gcloud/reference#--impersonate-service-account) , [`--log-http`](https://docs.cloud.google.com/sdk/gcloud/reference#--log-http) , [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference#--project) , [`--quiet`](https://docs.cloud.google.com/sdk/gcloud/reference#--quiet) , [`--trace-token`](https://docs.cloud.google.com/sdk/gcloud/reference#--trace-token) , [`--user-output-enabled`](https://docs.cloud.google.com/sdk/gcloud/reference#--user-output-enabled) , [`--verbosity`](https://docs.cloud.google.com/sdk/gcloud/reference#--verbosity) .

Run `$ `[`gcloud help`](https://docs.cloud.google.com/sdk/gcloud/reference) for details.

NOTES

These variants are also available:

```bash
gcloud alpha spanner databases set-iam-policy
```

```bash
gcloud beta spanner databases set-iam-policy
```
