---
name: documents/docs.cloud.google.com/spanner/docs/graph/create-update-drop-schema-visually
uri: https://docs.cloud.google.com/spanner/docs/graph/create-update-drop-schema-visually
title: Create and manage a Spanner Graph schema visually
description: Learn how to visually design and build optimized graph schemas for Spanner Graph.
data_source: docs.cloud.google.com
---

> **Note:** This feature is available with the Spanner Enterprise edition and Enterprise Plus edition. For more information, see the [Spanner editions overview](https://docs.cloud.google.com/spanner/docs/editions-overview) .

This document explains how to create and manage Spanner Graph schemas visually in Spanner Studio. You can visually design schema-based property graphs or use a guided workflow to create schemaless property graphs instead of writing manual DDL statements. For elements built from scratch, Spanner Studio generates DDL statements that follow [Spanner Graph schema best practices](https://docs.cloud.google.com/spanner/docs/graph/best-practices-designing-schema) .

Spanner Graph schemas can also be [created and edited with DDL](https://docs.cloud.google.com/spanner/docs/graph/create-update-drop-schema) . For more information about property graph schemas, see the [Spanner Graph schema overview](https://docs.cloud.google.com/spanner/docs/graph/schema-overview) . If you encounter errors when you create a property graph schema, see [Troubleshoot Spanner Graph](https://docs.cloud.google.com/spanner/docs/graph/troubleshoot) .

![The edge details panel when editing a graph schema in Spanner Studio](https://docs.cloud.google.com/static/spanner/docs/images/create_update_drop_visual.png)

## Create a graph

To get started with a schema-based property graph, go to Spanner Studio, click **Create Graph** on the homepage, and then click **Create graph visually** . You can also select **Create graph visually** from the **Graphs** menu in the object explorer. The graph modeling tool lets you build your graph in several ways:

- **From scratch:** design nodes and edges entirely through the visual interface. Spanner auto-generates the necessary DDLs and performance-optimizing schema objects.

- **From existing tables:** map your current relational tables directly into a graph model, provided they have established connections to one another.

- **A hybrid approach:** model some elements from scratch while mapping others from your existing tables.

### Model nodes

To add a node to the graph follow these steps:

### From scratch

When you create a new node, Spanner automatically generates a database table for it. As you define the node's properties and keys, Spanner configures the columns and primary keys for the table.

1.  Open the graph modeling canvas in Spanner Studio.
2.  Add a node to the graph and select **New** as its data source.
3.  Assign a name to the node. The table that is created for this node is named according to this value.
4.  Assign a label to the node. By default, this label matches the node's name, but can be changed.
5.  Define the properties associated with the label, including its names and data types. Select **Is element key** for at least one property to designate it as a key. Select **Is not null** to disallow null values.

### From an existing table

When you map a node to an existing table, Spanner uses the table's schema as a foundation. Its label, properties, and keys are automatically inherited from the table, but can be overridden.

1.  Open the graph modeling canvas in Spanner Studio.
2.  Add a node to the graph and select **Existing data source** as its data source.
3.  Assign a label to the node. By default, this label matches the node's name, but can be changed.
4.  Define the properties associated with the label. Spanner maps the table's columns to properties and its primary keys to element keys. You can customize this setup by doing any of the following:
    - **Create new properties:** add new properties, which causes Spanner to automatically create the underlying columns in your table.
    - **Drop properties:** remove any mapped columns you don't need for this node.

### Model edges

To add an edge to the graph follow these steps:

### From scratch

When you create a new edge from scratch, the underlying table is created automatically. As you define the source and destination nodes, Spanner configures the necessary primary keys and referencing columns in the background.

1.  Open the graph modeling canvas in Spanner Studio.

2.  Add an edge to the graph and select **New** as its data source. Input the edge name.

3.  Select the source and destination nodes. Spanner generates the properties needed to identify the source and destination element keys, using them as the edge's default element keys.

    By default, only a single edge can exist between two specific nodes because Spanner uses the source and destination node element keys to uniquely identify each edge. If you need multiple edges between the same two nodes (a common real-world use case), define an additional property and select **Is element key** to keep each edge unique.

4.  Assign a label to the edge. By default, this matches the edge's name.

5.  Define any additional properties for the edge.

When you finalize the edge, Spanner will automatically generate the DDL statements necessary to optimize your edge traversals. For more details, see [Review and generate DDL](https://docs.cloud.google.com/spanner/docs/graph/create-update-drop-schema-visually#review-and-generate-ddl) .

### From an existing table

When you map an edge to an existing table, Spanner uses the table's schema as a foundation. Its label, properties, and keys are automatically inherited from the table, but you can override them or add new properties.

1.  Open the graph modeling canvas in Spanner Studio.

2.  Add an edge to the graph and select **Existing table** as its data source.

3.  Selects the source and destination nodes. Define source and destination [references columns](https://docs.cloud.google.com/spanner/docs/graph/schema-overview#source-destination-node-reference) .

4.  Assign a label to the edge. By default, this matches the edge's input table name.

5.  Define the properties associated with the label. Spanner automatically maps the table's columns to properties and its primary keys to edge element keys. You can modify this setup in the following ways:

    - **Create new properties:** Add new properties, and Spanner will create the underlying columns in your table.
    - **Drop properties:** Remove any mapped columns you don't need for this edge.

For edges created from existing tables, Spanner does not generate DDL statements to optimize edge traversals. Refer to the [schema best practice](https://docs.cloud.google.com/spanner/docs/graph/best-practices-designing-schema#optimize-edge-traversal) to apply optimizations manually.

## Modify a graph

You can load an existing property graph into Spanner Studio to update its structure.

1.  In the object explorer, find the graph you want to edit and choose **View/modify visually** from the **More options** menu.
2.  Add new nodes or edges from scratch or mapped from existing tables.
3.  Update the properties of existing nodes and edges. You can use available columns from the underlying tables, or add new properties and the corresponding columns are automatically added to the underlying table.
4.  Remove nodes or edges from the graph definition.

## Create a schemaless graph

You can create a schemaless property graph backed by a single node table and a single edge table through a guided workflow in Spanner Studio. For conceptual background on schemaless graphs, see [Manage schemaless data](https://docs.cloud.google.com/spanner/docs/graph/manage-schemaless-data) .

1.  In Spanner Studio, click **Create Graph** on the homepage, and then click **Create schemaless graph** . You can also select **Create schemaless graph** from the **Graphs** menu in the object explorer.
2.  In the **Overview** step, review the two-table schemaless graph model.
3.  In the **Name your graph** step, enter a unique name in the **Property graph name** field.
4.  In the **Configure node table** step, select **New** to create a node table from scratch or **Existing table** to map an existing table, and then configure the following fields:
    - **Node table name** : enter a name for the table (when creating a table from scratch) or select an existing table.
    - **Primary key column** : define or select at least one element key column for the node table. Click **Add element key** to define a composite key.
    - **Label column** ( **Existing table** only): select the `STRING` column used for [dynamic labels](https://docs.cloud.google.com/spanner/docs/graph/manage-schemaless-data#dynamic-label) . When you select **New** , Spanner Studio automatically generates a `label STRING(MAX) NOT NULL` column.
    - **Use dynamic properties (JSON)?** : optionally select **Yes** and specify the `JSON` **Properties column** for [dynamic properties](https://docs.cloud.google.com/spanner/docs/graph/manage-schemaless-data#dynamic-properties) , or select **No** to omit dynamic properties.
    - **Other schema defined properties** : optionally click **Add static property** to include typed static properties. When mapping an existing table, Spanner generates `ALTER TABLE ADD COLUMN` statements for added static properties.
5.  In the **Configure edge table** step, select **New** or **Existing table** (using a different table than the node table), and then configure the following fields:
    - **Edge table name** : enter a name for the table or select an existing table. Edge tables created from scratch are interleaved in the parent node table.
    - **Edge element keys (Primary key)** : verify or select the **Source node key** and **Destination node key** columns matching the node primary key types, and configure at least one column under **Additional edge keys** so multiple edges can connect the same pair of nodes.
    - **Label column** ( **Existing table** only): select the `STRING` column used for dynamic labels. When you select **New** , Spanner Studio automatically generates a `label STRING(MAX) NOT NULL` column.
    - **Use dynamic properties (JSON)?** and **Other schema defined properties** : configure optional dynamic properties and optional static properties for the edge table.
6.  Click **Generate DDL** , review the generated statements in the Spanner Studio editor, and run them to commit the changes.

When you build schemaless tables from scratch, Spanner also generates the following schema objects alongside `CREATE TABLE` and `CREATE PROPERTY GRAPH` :

- `ALTER TABLE ADD CONSTRAINT` : adds a `NOT ENFORCED` foreign key constraint on the edge table for forward edge traversal, plus `CHECK` constraints that enforce lowercase dynamic labels and (when enabled) lowercase top-level `JSON` property keys.
- `CREATE INDEX` : creates an interleaved reverse edge index on the edge table.
- `CREATE SEARCH INDEX` : creates a `JSON` search index on the node table when dynamic properties are enabled.

## Review and generate DDL

When your modeling is complete, Spanner generates the following DDL statements based on your model.

- `CREATE OR REPLACE PROPERTY GRAPH` : creates or updates the graph definition.
- `CREATE TABLE` : creates the underlying tables for any nodes or edges built from scratch.
- `ALTER TABLE ADD COLUMN` : adds new property columns to nodes or edges mapped from existing tables.
- `ALTER TABLE ADD CONSTRAINT` : creates foreign key constraints to [optimize forward edge traversal](https://docs.cloud.google.com/spanner/docs/graph/best-practices-designing-schema#optimize-forward-edge-traversal) .
- `CREATE INDEX` : creates reverse edge indexes to [optimize reverse edge traversal](https://docs.cloud.google.com/spanner/docs/graph/best-practices-designing-schema#optimize-edge-traversal) .

Commit the graph changes by following these steps:

1.  Press the **Generate DDL** button to generate the schema. The necessary DDL statements described previously are created.
2.  Review the generated DDL statements in the Spanner Studio editor. The statements are presented in the correct order for execution and include comments explaining each schema object. You can edit any statements before proceeding.
3.  Execute the statements to commit the changes to your database.

## Limitations

- **Additive changes only:** for safety the tool does not generate `DROP TABLE` or `DROP COLUMN` statements. Removing a node, edge, or property only updates the `PROPERTY GRAPH` definition. It does not drop the underlying tables and columns.
- **Some unsupported schema objects:** this tool does not automatically generate all possible schema objects, column data types, or their qualifiers. However, you can manually edit the generated DDL statements in the editor before committing them.
- **No support for saving drafts:** when you model a graph, the progress is not saved if you close the page.
- **No visual editing for schemaless graphs:** you can create a schemaless property graph with the guided **Create schemaless graph** workflow, but **View/modify visually** isn't supported for schemaless graphs. To modify an existing schemaless graph, use [DDL statements](https://docs.cloud.google.com/spanner/docs/graph/create-update-drop-schema) .
- **No support for views and named schema tables:** you cannot select database views or named schema tables as a data source when mapping nodes and edges to existing data sources.
- **No mapped edge constraints or indexes:** the tool does not generate foreign key constraints or reverse edge indexes for edges mapped from existing tables. See [best practices](https://docs.cloud.google.com/spanner/docs/graph/best-practices-designing-schema#optimize-edge-traversal) for manual creation.

## What's next

- [Manage schemaless data](https://docs.cloud.google.com/spanner/docs/graph/manage-schemaless-data) .
- [Manage Spanner Graph data](https://docs.cloud.google.com/spanner/docs/graph/insert-update-delete-data) .
- [Learn about Spanner Graph queries](https://docs.cloud.google.com/spanner/docs/graph/queries-overview) .
- [Learn best practices for tuning Spanner Graph queries](https://docs.cloud.google.com/spanner/docs/graph/best-practices-tuning-queries) .
