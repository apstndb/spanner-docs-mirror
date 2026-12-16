---
name: documents/docs.cloud.google.com/spanner/docs/ml-tutorial
uri: https://docs.cloud.google.com/spanner/docs/ml-tutorial
title: Generate ML predictions using SQL
description: Generate ML predictions from your Spanner database using SQL by calling the ML.PREDICT or spanner.ML_PREDICT_ROW functions.
data_source: docs.cloud.google.com
---

This page shows how to generate machine learning (ML) predictions from a Spanner database. ML predictions work with both GoogleSQL-dialect databases and PostgreSQL-dialect databases.

Spanner Agent Platform integration gives you the ability to generate predictions using your SQL code by calling the [`ML.PREDICT`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/ml-functions#mlpredict) function for GoogleSQL or the [`spanner.ML_PREDICT_ROW`](https://docs.cloud.google.com/spanner/docs/reference/postgresql/functions-and-operators#ml) function for PostgreSQL. For more information about Spanner Agent Platform integration, see [Spanner Agent Platform integration overview](https://docs.cloud.google.com/spanner/docs/ml) .

## Before you begin

Before you can generate predictions from a Spanner instance, you must prepare your database and select a model.

### Configure access for Spanner Agent Platform integration to Agent Platform endpoints

When you execute the first `MODEL` DDL statement in a GoogleSQL database, Spanner automatically creates the [service agent](https://docs.cloud.google.com/iam/docs/service-agents) account ( `service- `` PROJECT_NUMBER `` @gcp-sa-spanner.iam.gserviceaccount.com` ) and grants it the [`roles/spanner.serviceAgent`](https://docs.cloud.google.com/iam/docs/roles-permissions/spanner#spanner.serviceAgent) role, which includes the necessary prediction permissions ( `aiplatform.endpoints.predict` ). If both the Spanner database and the Gemini Enterprise Agent Platform endpoint are in the same project, no additional permission setup is required.

> **Note:** Newly created service agents and Identity and Access Management (IAM) permissions might take 1 to 2 minutes to propagate. If `ML.PREDICT` returns a `PERMISSION_DENIED` error that mentions `aiplatform.endpoints.predict` immediately after you register a model, wait 1 to 2 minutes, and then run the query again.

If you use PostgreSQL (which doesn't use `CREATE MODEL` ) or the service agent doesn't exist for your project, [create it](https://docs.cloud.google.com/sdk/gcloud/reference/beta/services/identity/create) by running the following command:

```bash
gcloud beta services identity create \
    --service=spanner.googleapis.com \
    --project=PROJECT_ID
```

Replace `PROJECT_ID` with the ID of the Google Cloud project that contains your Spanner database.

If the Spanner database and the Agent Platform endpoint are in different projects, grant the [`roles/spanner.serviceAgent`](https://docs.cloud.google.com/iam/docs/roles-permissions/spanner#spanner.serviceAgent) role to the Spanner service agent in the project hosting the endpoint:

```bash
gcloud projects add-iam-policy-binding ENDPOINT_PROJECT_ID \
    --member="serviceAccount:service-SPANNER_PROJECT_NUMBER@gcp-sa-spanner.iam.gserviceaccount.com" \
    --role="roles/spanner.serviceAgent"
```

Replace the following:

- `ENDPOINT_PROJECT_ID` : the project ID where the endpoint is hosted.
- `SPANNER_PROJECT_NUMBER` : the project number of the Google Cloud project that contains your Spanner database.

### Select a model

When you use the `ML.PREDICT` (for GoogleSQL) or the `spanner.ML_PREDICT_ROW` (for PostgreSQL) function, you must specify the location of the ML model. Your selected model can be one of the following:

- A model running in [Model Garden](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/model-garden/explore-models) .

- An Agent Platform model with an active endpoint that your [Spanner service agent](https://docs.cloud.google.com/iam/docs/service-agents) has IAM permission to access.

To learn more about Spanner Agent Platform integration, see [How does Spanner Agent Platform integration work?](https://docs.cloud.google.com/spanner/docs/ml#how-does-it-work) .

## Generate predictions

Depending on the type of your selected model, the steps to generating your predictions will differ.

### Use a model in Model Garden

To generate a prediction using a model from Model Garden, [select a model from Model Garden](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/model-garden/explore-models) .

### GoogleSQL

Before you use a model with `ML.PREDICT()` , you need to register the model using the `CREATE MODEL` statement.

```googlesql
CREATE MODEL 'MODEL_NAME'
INPUT (INPUT_COLUMN_NAME INPUT_COLUMN_TYPE)
OUTPUT (OUTPUT_COLUMN_NAME OUTPUT_COLUMN_TYPE)
REMOTE
OPTIONS (
  endpoint = '//aiplatform.googleapis.com/projects/PROJECT_ID/locations/LOCATION_ID/publishers/google/models/model_id'
);
```

Replace the following:

- `MODEL_NAME` : the name you want to give your model

- `INPUT_COLUMN_NAME` : the name of your input column. For example, if using a Gemini model (such as `gemini-3.8-flash` ), the input column name is `prompt` .

- `INPUT_COLUMN_TYPE` : the data type for `INPUT_COLUMN_NAME`

- `OUTPUT_COLUMN_NAME` : the name of your output column. For example, if using a Gemini model (such as `gemini-3.8-flash` ), the output column name is `content` .

- `OUTPUT_COLUMN_TYPE` : the data type for `OUTPUT_COLUMN_NAME`

- `PROJECT_ID` : the ID of your Google Cloud project

- `REGION_ID` : the ID of the Google Cloud region or multi-region where the model endpoint is located—for example, `global` , `us` , or `eu` for Gemini models, or a regional ID such as `us-central1` for custom models.

- `MODEL_ID` : the ID of the ML model you want to use—for example, `gemini-3.8-flash`

  For more information about models, see [Model API reference for Generative AI](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/models/inference) .

Use the [`ML.PREDICT`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/ml-functions#mlpredict) GoogleSQL function with the model selected from Model Garden to generate your prediction.

```googlesql
SELECT * FROM ML.PREDICT(
  MODEL `MODEL_NAME`,
  `INPUT_RELATION`[, `PARAMETERS`])
```

Replace the following:

- `MODEL_NAME` : the name you want to give your model

  For more information about models, see [Model API reference for Generative AI](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/models/inference) .

- `INPUT_RELATION` : either `TABLE table_name` or a subquery the table or subquery supplying data to run the ML prediction on.

- `PARAMETERS` : a `STRUCT` value that contains parameters supported by `model_id` .

You can also use `SAFE.ML.PREDICT` to return `null` instead of an error in your predictions. This is helpful in cases when running large queries where some failed predictions are tolerable.

### PostgreSQL

Use the [`spanner.ML_PREDICT_ROW`](https://docs.cloud.google.com/spanner/docs/reference/postgresql/functions#ml) PostgreSQL function with the model selected from Model Garden to generate your prediction.

```
SELECT spanner.ml_predict_row(
  'projects/PROJECT_ID/locations/REGION_ID/publishers/google/models/MODEL_ID'::text,
  '{
    "instances": [ INSTANCES ],
    "parameters": { PARAMETERS }
   }'::jsonb);
```

Replace the following:

- `PROJECT_ID` : the ID of your Google Cloud project

- `REGION_ID` : the ID of the Google Cloud region or multi-region where the model endpoint is located—for example, `global` , `us` , or `eu` for Gemini models, or a regional ID such as `us-central1` for custom models.

- `MODEL_ID` : the ID of the ML model you want to use—for example, `gemini-3.8-flash`

  For more information about models, see [Model API reference for Generative AI](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/models/inference) .

- `INSTANCES` : the inputs for the prediction call, in JSON format

- `PARAMETERS` : optional parameters for the prediction call, in JSON format

This query produces a JSON response. For more information about the model's JSON response messages, see [PredictResponse](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1/PredictResponse) .

### Use a Agent Platform model endpoint

To use a trained or downloaded model with Spanner Agent Platform integration, you need to deploy the model to Agent Platform. For more information on how to deploy a model to an endpoint in Agent Platform, see [Deploy a model to an endpoint](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/deployment) .

### GoogleSQL

Use the [`ML.PREDICT`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/ml-functions#mlpredict) GoogleSQL function with the model in an Agent Platform endpoint to generate your prediction. Before you use a model with `ML.PREDICT()` , you need to register the model using the [`CREATE MODEL`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-definition-language#create-model) statement. Each deployed model has its own unique schema. The following is an example schema from [Classification and regression overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/tabular-data/classification-regression/overview)

```googlesql
CREATE MODEL MyClassificationModel
INPUT (
  length FLOAT64,
  material STRING(MAX),
  tag_array ARRAY<STRING(MAX)>
)
OUTPUT (
  scores ARRAY<FLOAT64>,
  classes ARRAY<STRING(MAX)>
)
REMOTE
OPTIONS (
  endpoint = '//aiplatform.googleapis.com/projects/PROJECT_ID/locations/LOCATION/endpoints/ENDPOINT_ID'
)
```

Replace the following:

- `PROJECT_ID` : the ID of your Google Cloud project

- `LOCATION` : the ID of the Google Cloud region that the model is located in—for example, `us-central1`

- `ENDPOINT_ID` : the numeric ID of the deployed model endpoint—for example, `1234567890123456789`

  For more information about models, see [Model API reference for Generative AI](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/models/inference) .

Use the [`ML.PREDICT`](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/ml-functions#mlpredict) GoogleSQL function with the model selected from Model Garden to generate your prediction.

```googlesql
SELECT * FROM ML.PREDICT(
  `MODEL_ID`,
  `INPUT_RELATION`[, `PARAMETERS`])
```

Replace the following:

- `MODEL_ID` : the ID of the ML model you want to use.

- `INPUT_RELATION` : the table or subquery that you want to run the ML prediction on.

- `PARAMETERS` : a `STRUCT` value that contains parameters supported by `model_name` .

This query produces a relation containing all output columns of the model and all columns of the input relation.

### PostgreSQL

Use the [`spanner.ML_PREDICT_ROW`](https://docs.cloud.google.com/spanner/docs/reference/postgresql/functions#ml) PostgreSQL function with the model in an Agent Platform endpoint to generate your prediction.

````
  SELECT spanner.ml_predict_row(
    'projects/PROJECT_ID/locations/REGION_ID/endpoints/ENDPOINT_ID'::text,
    '{
      "instances": [ INSTANCES ],
      "parameters": { PARAMETERS }
      }'::jsonb);
  ```

Replace the following:
````

- `PROJECT_ID` : the ID of the Google Cloud project that the model is located in

- `REGION_ID` : the ID of the Google Cloud region the model is located in—for example, `us-central1`

- `ENDPOINT_ID` : the ID of the model endpoint

- `INSTANCES` : the inputs to the prediction call, in JSON format

- `PARAMETERS` : optional parameters to the prediction call, in JSON format

This query produces a JSON response. For more information about the model's JSON response messages, see [PredictResponse](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1/PredictResponse) .

### Examples for using ML functions to generate predictions

> **Preview — [Gemini](https://docs.cloud.google.com/gemini/docs/overview) in Spanner**
>
> This feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

The following example uses the `gemini-3.8-flash` model, from Model Garden, to generate text based on a short prompt that is provided as an argument. This model is available as part of Gemini in Spanner.

### GoogleSQL

**Register the `gemini-3.8-flash` model**

```googlesql
CREATE MODEL GeminiFlash
INPUT (prompt STRING(MAX))
OUTPUT (content STRING(MAX))
REMOTE
OPTIONS (
  endpoint = '//aiplatform.googleapis.com/projects/PROJECT/locations/global/publishers/google/models/gemini-3.8-flash',
  default_batch_size = 1
);
```

Replace `PROJECT` with your Google Cloud project ID.

This example uses the global endpoint ( `locations/global` ). If you have data-residency requirements, you can replace `global` with a supported multi-region endpoint (such as `us` or `eu` ). Single-region endpoints (such as `us-central1` ) aren't supported for this model.

**Run the model**

```googlesql
SELECT content
FROM ML.PREDICT(
  MODEL GeminiFlash,
  (SELECT "Is 7 a prime number?" AS prompt),
  STRUCT(1024 AS maxOutputTokens)
);
```

**Expected output**

The expected output is as follows:

```
+--------------------+
| content            |
+--------------------+
| "Yes"              |
+--------------------+
```

### PostgreSQL

**Run the model**

```
select spanner.ml_predict_row(
  '{
    "endpoint": "projects/PROJECT_ID/locations/global/publishers/google/models/gemini-3.8-flash",
    "default_batch_size": 1
   }'::jsonb,
  '{
    "instances":[{"prompt": "Is 7 a prime number?"}],
    "parameters":{"maxOutputTokens":1024}
   }'
);
```

This example uses the global endpoint ( `locations/global` ). If you have data-residency requirements, you can replace `global` with a supported multi-region endpoint (such as `us` or `eu` ). Single-region endpoints (such as `us-central1` ) aren't supported for this model.

**Expected output**

The expected output is as follows:

```
+--------------------+
| content            |
+--------------------+
| "Yes"              |
+--------------------+
```
