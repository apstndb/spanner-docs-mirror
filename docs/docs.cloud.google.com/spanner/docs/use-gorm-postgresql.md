---
name: documents/docs.cloud.google.com/spanner/docs/use-gorm-postgresql
uri: https://docs.cloud.google.com/spanner/docs/use-gorm-postgresql
title: Integrate Spanner with GORM (PostgreSQL dialect)
description: Use GORM with the Spanner PostgreSQL dialect to interact with your database in Go applications.
data_source: docs.cloud.google.com
---

GORM is an object-relational mapping tool for the Go programming language. It provides a framework for mapping an object-oriented domain model to a relational database.

You can integrate PostgreSQL-dialect databases with GORM using the open-source [Spanner PostgreSQL dialect](https://github.com/googleapis/go-gorm-spanner/blob/-/postgresql/README.md) . The dialect uses the [Spanner `database/sql` driver](https://docs.cloud.google.com/spanner/docs/use-golang-database-sql) to connect directly to Spanner without requiring the [PGAdapter](https://docs.cloud.google.com/spanner/docs/pgadapter) proxy.

## Set up GORM with Spanner PostgreSQL-dialect databases

To use the PostgreSQL GORM dialect in your application, add the following code to the file where GORM is initialized:

```go
import (
  spannerpg "github.com/googleapis/go-gorm-spanner/postgresql"
  _ "github.com/googleapis/go-sql-spanner"
  "gorm.io/driver/postgres"
  "gorm.io/gorm"
)

dsn := "projects/PROJECT_ID/instances/INSTANCE_ID/databases/DATABASE_ID"
db, err := gorm.Open(spannerpg.New(postgres.Config{DSN: dsn}), &gorm.Config{})
```

For more connection options for Spanner, see the [Spanner Go `database/sql` driver documentation](https://github.com/googleapis/go-sql-spanner) on GitHub.

## Use GORM with Spanner PostgreSQL-dialect databases

For more information about the features and recommendations for using GORM with Spanner, consult the [reference documentation](https://github.com/googleapis/go-gorm-spanner/blob/-/postgresql/README.md) on GitHub.

## What's next

- Check out the [sample application](https://github.com/googleapis/go-gorm-spanner/blob/-/samples/postgresql/helloworld/main.go) using GORM with PostgreSQL and Spanner.
- Learn more about [GORM](https://gorm.io/) .
- [File a GitHub issue](https://github.com/googleapis/go-gorm-spanner/issues) to report a bug or ask a question about using GORM with Spanner.
- See [Integrate Spanner with GORM (GoogleSQL dialect)](https://docs.cloud.google.com/spanner/docs/use-gorm) .
- See an [overview of drivers and ORMs](https://docs.cloud.google.com/spanner/docs/drivers-overview) supported for Spanner.
