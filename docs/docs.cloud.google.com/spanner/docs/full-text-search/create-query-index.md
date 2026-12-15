---
name: documents/docs.cloud.google.com/spanner/docs/full-text-search/create-query-index
uri: https://docs.cloud.google.com/spanner/docs/full-text-search/create-query-index
title: Create and query a full-text search index
description: This quickstart shows you how to create a Spanner table with a tokenized column, build a search index, insert data, and run a full-text search query.
data_source: docs.cloud.google.com
---

> **Note:** This feature is available with the Spanner Enterprise edition and Enterprise Plus edition. For more information, see the [Spanner editions overview](https://docs.cloud.google.com/spanner/docs/editions-overview) .

This quickstart shows you how to create a Spanner table with a tokenized column, build a search index, insert sample data, and run a ranked full-text search query using Spanner Studio.

This quickstart creates a provisioned Spanner instance, which incurs charges. For details, see [Spanner pricing](https://docs.cloud.google.com/spanner/pricing) . To evaluate Spanner full-text search at no cost for 90 days instead, see [Create a Spanner free trial instance](https://docs.cloud.google.com/spanner/docs/free-trial-quickstart) .

## Before you begin

When you finish the tasks that are described in this document, you can avoid continued billing by deleting the resources that you created. For more information, see [Clean up](https://docs.cloud.google.com/spanner/docs/full-text-search/create-query-index#clean-up) .

### Required roles

To get the permissions that you need to complete this quickstart, ask your administrator to grant you the [Cloud Spanner Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/spanner#spanner.admin) ( `roles/spanner.admin` ) IAM role on your project. For more information about granting roles, see [Manage access to projects, folders, and organizations](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

You might also be able to get the required permissions through [custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles) or other [predefined roles](https://docs.cloud.google.com/iam/docs/roles-overview#predefined) .

## Create an instance

1.  In the Google Cloud console, go to the **Spanner** page:

2.  On the **Spanner** page, click **Create a provisioned instance** .

    If you've used Spanner before, you see the **Spanner Instances** page instead of the product page. Click **Create instance** .

3.  In the **Select an edition** section, select **Enterprise** , and then click **Continue** . Full-text search is available only in the Enterprise edition or Enterprise Plus edition.

4.  In the **Name your instance** section, enter `Test Instance` in the **Instance name** field.

    Spanner populates the **Instance ID** field with `test-instance` . Click **Continue** .

5.  In the **Configure your instance** section, retain **Regional** , select a configuration location from the drop-down menu, and then click **Continue** .

6.  In the **Configure compute capacity** section, select **Processing units (PUs)** , and retain **Manual allocation** and `1000` processing units.

7.  Optional: In the **Backups** section, clear the **Enable default backup schedules** checkbox if you don't want default backup schedules created for this test instance.

8.  Click **Create** .

    The Google Cloud console displays the **Overview** page for the instance.

## Create a database

1.  On the instance **Overview** page, click **Create database** .

2.  In the **Database name** field, enter `example-db` .

3.  In the **Select a database dialect** section, select **GoogleSQL** .

4.  Click **Create** .

    The Google Cloud console displays the **Overview** page for the database.

## Create a table and search index

1.  In the navigation menu, click **Spanner Studio** .

2.  Click **New tab** or use the **Untitled query** tab, and copy the following DDL statements into the query editor:

    ```googlesql
    CREATE TABLE Albums (
      SingerId INT64 NOT NULL,
      AlbumId INT64 NOT NULL,
      Description STRING(MAX),
      DescriptionTokens TOKENLIST AS (TOKENIZE_FULLTEXT(Description)) HIDDEN
    ) PRIMARY KEY (SingerId, AlbumId);

    CREATE SEARCH INDEX AlbumsIndex ON Albums(DescriptionTokens);
    ```

3.  Click **Run** .

    After Spanner runs the statements, the **Results** tab displays **Update completed** .

    The `DescriptionTokens` column is a generated `TOKENLIST` column that uses the `TOKENIZE_FULLTEXT` function to split each `Description` value into tokens. The `HIDDEN` keyword excludes the column from `SELECT *` results. The `AlbumsIndex` search index stores these tokens so that full-text queries can find matching rows efficiently.

## Insert sample data

1.  Click **New tab** to open a new query tab, and copy the following `INSERT` statements into the query editor:

    ```googlesql
    INSERT INTO Albums (SingerId, AlbumId, Description)
    VALUES (1, 1, 'classical album');

    INSERT INTO Albums (SingerId, AlbumId, Description)
    VALUES (1, 2, 'classical and rock album');

    INSERT INTO Albums (SingerId, AlbumId, Description)
    VALUES (2, 1, 'rock album');
    ```

2.  Click **Run** .

    After Spanner runs the statements, the **Results** tab displays the confirmation for the inserted rows.

## Run a full-text search query

1.  Click **New tab** to open a new query tab, and copy the following query into the query editor:

    ```googlesql
    SELECT
      a.Description,
      SCORE(a.DescriptionTokens, 'classical album') AS Score
    FROM
      Albums a
    WHERE
      SEARCH(a.DescriptionTokens, 'classical album')
    ORDER BY
      Score DESC;
    ```

2.  Click **Run** .

    The `SEARCH` function returns rows whose `Description` contains all of the query terms, and the `SCORE` function computes a relevance score that the query uses to order the results. After Spanner runs the query, the **Results** tab displays the matching rows ranked by relevance score.

    The second row has a lower score because its description contains words other than the query terms. The `rock album` row doesn't contain the term "classical", so `SEARCH` doesn't return it. The output is similar to the following:

    ```
    +--------------------------+---------------------+
    | Description              | Score               |
    +--------------------------+---------------------+
    | classical album          | 1.2818930149078369  |
    | classical and rock album | 0.50003194808959961 |
    +--------------------------+---------------------+
    ```

## Clean up

To avoid incurring charges to your Google Cloud account for the resources used in this quickstart, delete `Test Instance` . Deleting the instance also deletes the `example-db` database.

1.  In the Google Cloud console, go to the **Spanner Instances** page:

2.  Click **Test Instance** .

3.  Click **Delete instance** .

4.  Confirm the deletion by entering `test-instance` , and then click **Delete** .

## What's next

- Learn about [tokenization and Spanner tokenizers](https://docs.cloud.google.com/spanner/docs/full-text-search/tokenization) .
- Learn about [full-text search queries](https://docs.cloud.google.com/spanner/docs/full-text-search/query-overview) .
- Learn about [search indexes](https://docs.cloud.google.com/spanner/docs/full-text-search/search-indexes) .
- Learn how to [rank search results](https://docs.cloud.google.com/spanner/docs/full-text-search/ranked-search) .
- See the [search functions reference](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/search_functions) .
