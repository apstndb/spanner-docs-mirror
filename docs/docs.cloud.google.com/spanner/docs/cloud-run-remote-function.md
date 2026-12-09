---
name: documents/docs.cloud.google.com/spanner/docs/cloud-run-remote-function
uri: https://docs.cloud.google.com/spanner/docs/cloud-run-remote-function
title: Spanner Remote Functions
description: A managed, mission-critical, globally consistent and scalable relational database service.
data_source: docs.cloud.google.com
---

> **— Remote Functions in Spanner**
>
> This feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

A Spanner remote function lets you implement your function in languages other than SQL. Functions must be hosted in [Cloud Run functions](https://docs.cloud.google.com/functions) or [Cloud Run](https://docs.cloud.google.com/run) . Hosting functions in this manner allows complex business logic to be split out into separate remote functions.

A typical remote function deployment has the following steps:

1.  [Create an HTTPS endpoint](https://docs.cloud.google.com/spanner/docs/cloud-run-remote-function#create-endpoint) in Cloud Run functions or Cloud Run.

    - If you are new to remote functions, we recommend using Cloud Run functions.

2.  [Create a remote function](https://docs.cloud.google.com/spanner/docs/cloud-run-remote-function#create-a-remote-function) in Spanner pointing to that HTTPS endpoint.

3.  [Use the remote function](https://docs.cloud.google.com/spanner/docs/cloud-run-remote-function#use-remote-function) in a query.

## Required roles

To ensure that your Spanner agent service account (service- ` PROJECT_NUMBER ` @gcp-sa-spanner.iam.gserviceaccount.com) has the necessary permissions to use Spanner remote functions, ask your administrator to grant the [Spanner API Service Agent](https://docs.cloud.google.com/iam/docs/roles-permissions/spanner#spanner.serviceAgent) ( `roles/spanner.serviceAgent` ) IAM role to your Spanner agent service account (service- ` PROJECT_NUMBER ` @gcp-sa-spanner.iam.gserviceaccount.com) on the project.

> **Important:** You must grant this role to your Spanner agent service account (service- ` PROJECT_NUMBER ` @gcp-sa-spanner.iam.gserviceaccount.com), *not* to your user account. Failure to grant the role to the correct principal might result in permission errors.

For more information about granting roles, see [Manage access to projects, folders, and organizations](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

Your administrator might also be able to give your Spanner agent service account (service- ` PROJECT_NUMBER ` @gcp-sa-spanner.iam.gserviceaccount.com) the required permissions through [custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles) or other [predefined roles](https://docs.cloud.google.com/iam/docs/roles-overview#predefined) .

## Supported types

Remote functions support the following data types as argument or return types:

### GoogleSQL

- `BOOLEAN`
- `BYTES`
- `DATE`
- `FLOAT32`
- `FLOAT64`
- `ENUM`
- `INT64`
- `INTERVAL`
- `JSON`
- `NUMERIC`
- `PROTO`
- `STRING`
- `TIMESTAMP`
- `UUID`
- `ARRAY` (of any of the supported types)
- `STRUCT` (of any of the supported types)

### PostgreSQL

- `bool / boolean`
- `bytea`
- `date`
- `float4 / real`
- `float8 / double precision`
- `int`
- `int8 / bigint`
- `interval`
- `jsonb`
- `numeric / decimal`
- `timestamptz`
- `varchar / text / character varying`
- `uuid`
- `array` (of any of the supported types)

## Limitations

- You cannot create table-valued remote functions.

- Remote functions are not supported in generated column expressions.

- You might see repeated requests with the same data to your endpoint, sometimes even after successful responses, due to transient network errors or Spanner internal restarts.

- Remote functions are not supported for Cloud Run functions behind custom domains.

## Create an endpoint

The business logic must be implemented as a Cloud Run function or Cloud Run. The endpoint must be able to process a batch of rows in a single HTTPS POST request and return the result for the batch as an HTTPS response.

If you have created remote functions for [BigQuery](https://docs.cloud.google.com/bigquery/docs/remote-functions) , you can reuse them for Spanner.

See the [Cloud Run functions tutorial](https://docs.cloud.google.com/functions/docs/tutorials/http) and other [Cloud Run functions documentation](https://docs.cloud.google.com/functions/docs/writing/http) on how to write, deploy, test and maintain a Cloud Run function.

See the [Cloud Run quick start](https://docs.cloud.google.com/run/docs/quickstarts#build-and-deploy-a-web-service) and other [Cloud Run documentation](https://docs.cloud.google.com/run/docs/how-to) on how to write, deploy, test and maintain a Cloud Run service.

We recommend maintaining the default authentication for your Cloud Run function or Cloud Run service. Avoid configuring the service to allow unauthenticated invocation.

### Input format

Spanner sends HTTPS POST requests with JSON bodies in the following format:

| Field name  | Description                                                                          | Field type                                                                                                                                  |
|-------------|--------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| `requestId` | Request identifier. Unique over multiple requests sent to the endpoint by the query. | Always provided. String.                                                                                                                    |
| `calls`     | A batch of input data.                                                               | Always provided. A JSON array. Each element is a JSON array that represents a JSON-encoded argument list for a single remote function call. |

An example of a request:

```
// Sample request to a Cloud Run functions to calculate sum of two numbers. This request
// has two calls batched together into a single request.
{
 "requestId": "124ab1c",
 "calls": [
  [1, 2],
  [3, 4]
 ]
}
```

### Output format

Spanner expects the endpoint to return an HTTPS response in the following format; otherwise, Spanner can't consume the response and the query fails calling the remote function.

| Field name     | Description                                                                                                                                                                                         | Value Range                                                                                                                                                                                                                                                                                                                            |
|----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `replies`      | A batch of return values.                                                                                                                                                                           | JSON array. Each element corresponds to a JSON encoded return value of the external function. Size of the array must match the size of the JSON array of `calls` in the HTTPS request. For example, if the JSON array in `calls` has 4 elements, this JSON array needs to have 4 elements as well. Required for a successful response. |
| `errorMessage` | Error message when HTTP response code other than 200 is returned. For non-retryable errors, Spanner returns this error message to the user. Required in failed responses. Typically less than 1 KB. | String.                                                                                                                                                                                                                                                                                                                                |

An example of a successful response:

```
// Sample response from the Cloud Run functions which has the sum of the two numbers.
// Note that the order of the values within the `replies` field matches the `calls`
// field from the request.
{
  "replies": [
    3,  // 1 + 2 = 3
    7   // 3 + 4 = 7
  ]
}
```

An example of a failed response:

```
{
  // The error message returned by your Cloud Run functions to indicate an error.
  // In this sample, the error message states that an overflow occurred when summing two numbers.
  "errorMessage": "Overflow detected when calculating sum of two numbers."
}
```

#### HTTPS response code

Your endpoint returns an HTTP 200 code for a successful response. When Spanner receives any other value, it considers the response a failure, and retries the request until either the retry attempts are exhausted or the query deadline is reached. Queries that hold locks will retry 3 times and fail the query with aborted code, allowing the whole transaction to be retried. Read-only queries that don't hold locks will retry up to 20 times.

### Sample code

### Cloud Run function

The following sample Python code implements adding all the integer arguments of the remote function. It handles a request with the arguments for batched invocations and returns all the results in a response.

```
"""
Python script which uses Flask framework to spin up an HTTP server to take
integers and return their sum. In case of overflow, it returns the error
as part of the response.
"""
import functions_framework

from flask import jsonify

@functions_framework.http
def remote_add(request):
  try:
    request_json = request.get_json()
    replies = []
    for call in request_json['calls']:
      replies.append(sum([int(x) if isinstance(x, str) else x for x in call if x is not None]))
    return jsonify( { "replies":  replies } )
  except Exception as e:
    return jsonify( { "errorMessage": str(e) } ), 400
```

Assuming that the function is deployed in the project ` PROJECT_ID ` in region `us-east1` as the function name `remote_add` , it can be accessed using the endpoint https://us-east1- ` PROJECT_ID ` .cloudfunctions.net/remote_add.

### Cloud Run

The following sample Python code implements a web service, which can be built and deployed to Cloud Run for the same functionality.

```
"""
Python script which uses Flask framework to spin up an HTTP server to take
integers and return their sum. In case of overflow, it returns the error
as part of the response.
"""
import os

from flask import Flask, request, jsonify

# Max INT64 value encoded as a number in JSON by TO_JSON_STRING. Larger values are encoded as
# strings.
_MAX_LOSSLESS=9007199254740992

app = Flask(__name__)

@app.route("/", methods=['POST'])
def remote_add():
  try:
    return_value = []
    request_json = request.get_json()
    calls = request_json['calls']
    for call in calls:
      return_value.append(sum([int(x) if isinstance(x, str) else x for x in call if x is not None]))
    replies = [str(x) if x > _MAX_LOSSLESS or x < -_MAX_LOSSLESS else x for x in return_value]
    return jsonify( { "replies" :  replies } )
  except Exception as e:
    return jsonify( { "errorMessage": str(e) } ), 400

if __name__ == "__main__":
    app.run(debug=True, host="0.0.0.0", port=int(os.environ.get("PORT", 8080)))
```

To build and deploy the code, see [Quickstart: Build and deploy a Python (Flask) web app to Cloud Run](https://docs.cloud.google.com/run/docs/quickstarts/build-and-deploy/deploy-python-service) .

Assuming that the Cloud Run service is deployed in the project ` PROJECT_ID ` in region `us-east1` as the service name `remote_add` , it can be accessed using the endpoint `https://remote_add-<project_id_hash>-ue.a.run.app` .

## Create a remote function

To create a remote function:

### GoogleSQL

Run the following statements in Spanner:

```
CREATE SCHEMA my_functions;
CREATE FUNCTION my_functions.remote_sum(x INT64, y INT64)
RETURNS INT64
NOT DETERMINISTIC
LANGUAGE REMOTE
OPTIONS (
  endpoint = "ENDPOINT_URL",
  max_batching_rows = MAX_BATCHING_ROWS
);
```

Replace the following:

- `ENDPOINT_URL` : the Cloud Run functions or Cloud Run endpoint created in the prior step.
- `MAX_BATCHING_ROWS` (optional): the maximum number of rows to be sent as part of a request. If not specified, Spanner determines the batch size automatically.

### PostgreSQL

Run the following statements in Spanner:

```
CREATE SCHEMA my_functions;
CREATE FUNCTION my_functions.remote_sum(x BIGINT, y BIGINT)
RETURNS BIGINT
VOLATILE
LANGUAGE REMOTE
AS $${
  "endpoints": ["ENDPOINT_URL"],
  "max_batching_rows": MAX_BATCHING_ROWS
}$$;
```

Replace the following:

- `ENDPOINT_URL` : the Cloud Run functions or Cloud Run endpoint created in the prior step.
- `MAX_BATCHING_ROWS` (optional): the maximum number of rows to be sent as part of a request. If not specified, Spanner determines the batch size automatically.

## Use remote function in a query

To call the remote function from the previous step within a query, use the following example:

```
SELECT my_functions.remote_sum(1, 2); -- 1 + 2 = 3
```

## Use remote function in emulator

Your remote functions written in any language can be used with the Spanner emulator. Simply, deploy your function to a local instance of Functions Framework and connect the Spanner emulator to it with the `remote_functions_host_port` flag.

- See [Local functions development](https://docs.cloud.google.com/run/docs/local-dev-functions) for detailed information about Functions Framework.

- See [Emulate Spanner locally](https://docs.cloud.google.com/spanner/docs/emulator) for detailed information about Spanner emulator.

### Deploy Functions Framework

Using Python for this example, save your function implementation to a file named `remote_add.py` .

```
import functions_framework

from flask import jsonify

# The real function implementation.
@functions_framework.http
def remote_add(request):
  try:
    request_json = request.get_json()
    replies = []
    for call in request_json['calls']:
      replies.append(sum([int(x) if isinstance(x, str) else x for x in call if x is not None]))
    return jsonify( { "replies":  replies } )
  except Exception as e:
    return jsonify( { "errorMessage": str(e) } ), 400
```

```
# Run in the same directory as remote_add.py
pip install functions-framework
functions-framework --target remote_add
#  * Running on http://127.0.0.1:8080
```

### Deploy and query Spanner emulator

Next, start the Spanner emulator with the `remote_functions_host_port` flag pointing to the address of the Functions Framework instance. Note that only `localhost` hostname is supported.

```
gcloud emulators spanner start --remote_functions_host_port=localhost:8080
```

### Query

Finally, use Google Cloud CLI to create a database with a remote function and invoke it in a query.

```
# Create a new configuration to redirect spanner commands to the emulator.
gcloud config configurations create emulator
gcloud config set auth/disable_credentials true
gcloud config set project PROJECT_ID
gcloud config set api_endpoint_overrides/spanner http://localhost:9020/

# Create a new instance in the emulator.
gcloud spanner instances create test-instance \
  --config=emulator-config --description="Test Instance" --nodes=1

# Create a new database in the emulator.
gcloud spanner databases create test-database \
  --instance=test-instance \
  --ddl='
    CREATE SCHEMA my_functions;
    CREATE FUNCTION my_functions.remote_sum(x INT64, y INT64)
    RETURNS INT64
    NOT DETERMINISTIC
    LANGUAGE REMOTE
    OPTIONS (
      endpoints = ["ENDPOINT_URL"],
      max_batching_rows = MAX_BATCHING_ROWS
    );
  '
# Run a query that uses the remote function.
gcloud spanner databases execute-sql test-database \
  --instance=test-instance \
  --sql "SELECT my_functions.remote_sum(1, 2)"
```

### Handling multiple remote functions in emulator

The emulator supports only one connection to one Functions Framework instance and a Functions Framework instance can serve only one function. If your database has multiple remote functions, you can use a single router function that can route requests to the appropriate handler based on the invoked endpoint name.

```
# main.py
import functions_framework

from flask import jsonify
# Import implementation of each remote function.
from remote_add import remote_add

# Route the request to the appropriate remote function.
@functions_framework.http
def function_router(request):
  endpoint = request.get_json().get("_spanner_endpoint")
  match endpoint:
    case "ENDPOINT_URL":
      return remote_add(request)
    case _:
      return jsonify( { "errorMessage": f"Endpoint {endpoint} not found"} ), 404
```

More functions can be added using the same case pattern.

## Pricing

- Standard [Spanner pricing](https://cloud.google.com/spanner/pricing) applies.

- Spanner bills for bytes sent to and received from Cloud Run functions or Cloud Run.

- This feature may incur costs from Cloud Run functions and Cloud Run. Review the [Cloud Run functions](https://cloud.google.com/functions/pricing) and [Cloud Run](https://cloud.google.com/run/pricing) pricing pages for details.

## SLA

To ensure [Spanner's high availability](https://docs.cloud.google.com/spanner/sla) for queries using this feature, you must properly configure your remote functions:

1.  Cloud Run functions endpoints must conform to the [Cloud Run functions SLA](https://docs.cloud.google.com/functions/sla) .
2.  Cloud Run functions endpoints must provision enough capacity to handle incoming traffic.
3.  Spanner remote functions must use multiple Cloud Run functions endpoints to enable failover.
4.  Cloud Run functions endpoints must use separate regions close to the Spanner database to avoid regional outages.
5.  Cloud Run functions endpoints should use separate projects to avoid issues with per-project quotas.

The number of redundant Cloud Run functions endpoints you should deploy depends on your Spanner SLA and the number of rows in queries:

| Spanner SLA | Cloud Run functions SLA | Minimum number of Cloud Run functions endpoints |
|-------------|-------------------------|-------------------------------------------------|
| 99.99%      | 99.5%                   | 3                                               |
| 99.999%     | 99.5%                   | 4                                               |

## Troubleshooting

For common errors and troubleshooting tips, see the sections below.

### Permission issues

If your query fails due to Remote UDF returning a 403 error, you may need to0 grant the Spanner agent service account access to your Cloud Run functions instance. See the [required roles](https://docs.cloud.google.com/spanner/docs/cloud-run-remote-function#required_roles) for more information.

```
The Cloud Run endpoint https://bugbash-442004114273.europe-west1.run.app returned an invalid response code: 403 and body: 
<html><head>
<meta http-equiv="content-type" content="text/html;charset=utf-8">
<title>403 Forbidden</title>
</head>
<body text=#000000 bgcolor=#ffffff>
<h1>Error: Forbidden</h1>
<h2>Your client does not have permission to get URL <code>/</code> from this server.</h2>
<h2></h2>
</body></html>
```
