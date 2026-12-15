---
name: documents/docs.cloud.google.com/spanner/docs/fgac-about
uri: https://docs.cloud.google.com/spanner/docs/fgac-about
title: Fine-grained access control overview
description: Learn how fine-grained access control in Spanner combines IAM with database roles and privileges to control access to tables, columns, and other objects.
data_source: docs.cloud.google.com
---

Spanner fine-grained access control combines [Identity and Access Management (IAM)](https://docs.cloud.google.com/iam/docs) with SQL role-based access control to manage access to individual database objects. You can control access to tables, columns, views, change streams, sequences, models (GoogleSQL only), queues, and schemas. This document explains how fine-grained access control works for GoogleSQL-dialect databases and PostgreSQL-dialect databases.

Fine-grained access control works alongside existing database-level IAM access control. Use [IAM roles](https://docs.cloud.google.com/spanner/docs/iam) to control access to an entire database, and use fine-grained access control to control access to individual database objects. To set up fine-grained access control, see [Configure fine-grained access control](https://docs.cloud.google.com/spanner/docs/configure-fgac) .

## Use cases

The following are sample use cases for fine-grained access control:

- An HR information system that has roles for sales compensation analyst, sales management, and HR analyst, each with different access levels on the data. For example, compensation analysts and sales management shouldn't see employees' national ID numbers.
- A ride-sharing application with different service accounts and privileges for riders and drivers.
- A ledger that permits `SELECT` and `INSERT` operations but not `UPDATE` and `DELETE` operations.

## How fine-grained access control works

Spanner doesn't manage user credentials in the database. Instead, it relies on IAM for identity. With fine-grained access control, you define database roles, grant privileges to those roles, and grant IAM principals access to the roles:

1.  An administrator creates database roles and grants privileges on database objects to those roles by using DDL statements.
2.  The administrator enables fine-grained access control for an IAM principal by granting the [Cloud Spanner Fine-grained Access User role](https://docs.cloud.google.com/iam/docs/roles-permissions/spanner#spanner.fineGrainedAccessUser) ( `roles/spanner.fineGrainedAccessUser` ). Principals for whom fine-grained access control is enabled are called *fine-grained access control users* . Enabling fine-grained access control automatically grants the principal access to the `public` system role, which has no privileges by default.
3.  The administrator grants the principal access to one or more database roles by granting the [Cloud Spanner Database Role User role](https://docs.cloud.google.com/iam/docs/roles-permissions/spanner#spanner.databaseRoleUser) ( `roles/spanner.databaseRoleUser` ). To limit the principal to specific database roles, the administrator adds an IAM condition that names those roles. Without a condition, the principal can use every database role.
4.  When a fine-grained access control user submits a query, DML statement, or row operation, the client can specify a database role. If the client specifies a role, Spanner checks only that role's privileges and doesn't fall back to database-level IAM roles. If the client doesn't specify a role, Spanner checks database-level IAM roles. For details, see [Access a database with fine-grained access control](https://docs.cloud.google.com/spanner/docs/access-with-fgac) .

To manage fine-grained access control, you use the following DDL statements:

- `CREATE ROLE` and `DROP ROLE` statements to create and drop database roles. Database roles are collections of privileges. For the maximum number of roles per database, see [Database limits](https://docs.cloud.google.com/spanner/quotas#roles-per-database) .

- `GRANT` and `REVOKE` statements to grant and revoke privileges to and from database roles. Privileges include `SELECT` , `INSERT` , `UPDATE` , `DELETE` , `EXECUTE` , and `USAGE` . Most privilege names correspond to the like-named SQL statements. For example, a role with the `INSERT` privilege can run the `INSERT` statement on the tables that are specified in the `GRANT` statement.

  The following statements create the `hr_rep` role and grant it `SELECT` on the `employees` table:

  ### GoogleSQL

  ```googlesql
  CREATE ROLE hr_rep;
  GRANT SELECT ON TABLE employees TO ROLE hr_rep;
  ```

  ### PostgreSQL

  ```
  CREATE ROLE hr_rep;
  GRANT SELECT ON TABLE employees TO hr_rep;
  ```

  For more information about privileges, see [Fine-grained access control privileges](https://docs.cloud.google.com/spanner/docs/fgac-privileges) .

- `GRANT` statements to grant roles to other roles and create hierarchies of roles with privilege inheritance.

## Spanner database objects and their privileges

The following list describes the Spanner database objects and the [fine-grained access control privileges](https://docs.cloud.google.com/spanner/docs/fgac-privileges) that you can grant on them:

Schemas  
You can grant the `USAGE` privilege on schemas to specific database roles. To access an object in a non-default schema, a role needs `USAGE` on the schema and the required privilege on the object.

To grant a privilege on all existing objects of one type in a schema, use a bulk-grant clause such as `ALL TABLES IN SCHEMA` . For views in GoogleSQL-dialect databases, use the `ALL VIEWS IN SCHEMA` clause. In PostgreSQL-dialect databases, the `ALL TABLES IN SCHEMA` clause covers both tables and views. Objects that you create later need their own grants.

Tables  
You can grant the `SELECT` , `INSERT` , `UPDATE` , and `DELETE` privileges on tables to database roles. For interleaved tables, privileges granted on the parent table don't propagate to child tables. However, if a child table specifies `ON DELETE CASCADE` , deleting a parent row deletes the corresponding child rows without requiring `DELETE` on the child table. For more information, see [`DELETE` privilege](https://docs.cloud.google.com/spanner/docs/fgac-privileges#delete) .

Columns  
You can grant `SELECT` , `INSERT` , and `UPDATE` on a subset of columns in a table. The privilege is then valid only for those columns. `DELETE` isn't permitted at the column level.

Views  
Views support only the `SELECT` privilege. For invoker's rights views, the database role that queries the view also needs `SELECT` on the underlying objects. For definer's rights views, that role needs `SELECT` only on the view. For more information, see [Views overview](https://docs.cloud.google.com/spanner/docs/views) and [Fine-grained access control privileges](https://docs.cloud.google.com/spanner/docs/fgac-privileges) .

Change streams  
You can grant `SELECT` on change streams. You must also grant `EXECUTE` on the read function associated with a change stream. For more information, see [Fine-grained access control for change streams](https://docs.cloud.google.com/spanner/docs/fgac-change-streams) .

Sequences  
You can grant `SELECT` and `UPDATE` on sequences. For more information, see [Fine-grained access control for sequences](https://docs.cloud.google.com/spanner/docs/fgac-sequences) .

Models  
You can grant `EXECUTE` on models (GoogleSQL only). For more information, see [Fine-grained access control for models](https://docs.cloud.google.com/spanner/docs/fgac-models) .

Queues  
You can grant `INSERT` , `SELECT` , and `DELETE` on queues. To let a role receive messages or extend message leases, grant `EXECUTE` on the queue's receive and lease-renewal table-valued functions. Those functions don't require `SELECT` on the queue. For more information, see [Fine-grained access control for queues](https://docs.cloud.google.com/spanner/docs/fgac-queues) .

## Database role hierarchies and inheritance

You can create hierarchies of database roles, where child roles inherit the privileges of parent roles. Child roles are known as *members* of the parent role.

For example, consider the following `GRANT` statements:

### GoogleSQL

```googlesql
GRANT SELECT ON TABLE employees TO ROLE pii_access;
GRANT ROLE pii_access TO ROLE hr_manager, hr_director;
```

### PostgreSQL

```
GRANT SELECT ON TABLE employees TO pii_access;
GRANT pii_access TO hr_manager, hr_director;
```

The `hr_manager` and `hr_director` roles are members of the `pii_access` role and inherit the `SELECT` privilege on the `employees` table.

![The hr_manager and hr_director roles are members of the pii_access role and inherit the SELECT privilege on the employees table.](https://docs.cloud.google.com/static/spanner/docs/images/role_hierarchy.png)

The `hr_manager` and `hr_director` roles can also have members, and those members inherit the `SELECT` privilege on `employees` .

There are no limits on the depth of role hierarchies, but deep and wide hierarchies can degrade query performance. We recommend keeping role hierarchies as shallow and narrow as practical.

## Fine-grained access control system roles

Fine-grained access control provides three predefined *system roles* for each database to control access to Spanner database objects and metadata:

- `public` : Has no privileges initially. Every fine-grained access control user can use `public` , and all database roles inherit privileges that you grant to it.
- `spanner_info_reader` : Has the `SELECT` privilege on `INFORMATION_SCHEMA` views (GoogleSQL-dialect databases) and `information_schema` views (PostgreSQL-dialect databases). Without this role, some of these views show only the objects that the current database role has privileges on.
- `spanner_sys_reader` : Has the `SELECT` privilege on `SPANNER_SYS` tables, which features such as Key Visualizer require.

For more information, see [Fine-grained access control system roles](https://docs.cloud.google.com/spanner/docs/fgac-system-roles) .

## Backup and restore

Spanner [backups](https://docs.cloud.google.com/spanner/docs/backup) include database role definitions. When a database is restored from backup, database roles are recreated with their granted privileges. However, IAM allow policies aren't part of database backups. After the restore, grant principals access to database roles again by adding role bindings to the IAM allow policy on the restored database.

## Limitations

Fine-grained access control has the following limitations:

- Export operations don't export database roles and privileges, and import operations can't import them. You must manually set up roles and privileges after your import is complete.
- A table's **Data** page in the Google Cloud console isn't available to fine-grained access control users.

## What's next

- [Configure fine-grained access control](https://docs.cloud.google.com/spanner/docs/configure-fgac)
- [Access a database with fine-grained access control](https://docs.cloud.google.com/spanner/docs/access-with-fgac)
- [Fine-grained access control privileges](https://docs.cloud.google.com/spanner/docs/fgac-privileges)
- [Fine-grained access control system roles](https://docs.cloud.google.com/spanner/docs/fgac-system-roles)
