---
name: documents/docs.cloud.google.com/spanner/docs/use-spring-data-jpa-postgresql
uri: https://docs.cloud.google.com/spanner/docs/use-spring-data-jpa-postgresql
title: Integrate Spanner with Spring Data JPA (PostgreSQL dialect)
description: Integrate Spanner PostgreSQL-dialect databases with Spring Data JPA using the built-in Hibernate ORM 7.4+ SpannerPostgreSQLDialect or PGAdapter.
data_source: docs.cloud.google.com
---

Spring Data JPA, part of the larger Spring Data family, makes it easier to implement JPA based repositories. Spring Data JPA supports PostgreSQL and a wide range of other database systems. It adds an abstraction layer between your application and your database that makes your application easier to port from one database system to another.

You can integrate Spanner PostgreSQL-dialect databases with Spring Data JPA either directly using Hibernate ORM 7.4 or later ( `SpannerPostgreSQLDialect` ) with the Spanner JDBC driver, or through [PGAdapter](https://docs.cloud.google.com/spanner/docs/pgadapter) with the standard PostgreSQL Hibernate dialect.

## Use built-in Hibernate integration (Hibernate ORM 7.4+)

Starting with Hibernate ORM 7.4, Hibernate includes a built-in dialect ( `org.hibernate.dialect.SpannerPostgreSQLDialect` ) that connects directly to PostgreSQL-dialect databases using the Spanner JDBC driver without PGAdapter. Using Hibernate ORM 7.4 or later with Spring Data JPA requires Spring Boot 4.x. Spring Boot 4.1 and later include Hibernate 7.4 by default; on Spring Boot 4.0, upgrade Hibernate to `7.4.0.Final` or later. If your project uses Spring Boot 3.x (Hibernate ORM 6.x), use the [PGAdapter integration](https://docs.cloud.google.com/spanner/docs/use-spring-data-jpa-postgresql#use-pgadapter) instead.

### Dependencies

In your Spring Boot 4.x project, add Apache Maven dependencies for [Spring Data JPA](https://spring.io/projects/spring-data-jpa) and the Spanner JDBC driver. To find the most recent versions of Hibernate ORM and the Spanner JDBC driver, see the [Hibernate ORM releases](https://hibernate.org/orm/releases/) and the [Spanner JDBC driver repository](https://github.com/googleapis/google-cloud-java/tree/main/java-spanner-jdbc) on GitHub.

```xml
  <dependencies>
    <!-- Spring Data JPA -->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <!-- Spanner JDBC driver -->
    <dependency>
      <groupId>com.google.cloud</groupId>
      <artifactId>google-cloud-spanner-jdbc</artifactId>
      <version>2.40.0</version>
    </dependency>
  </dependencies>
```

If your project uses Spring Boot 4.0 with `spring-boot-starter-parent` , override the managed Hibernate version in `<properties>` :

```xml
  <properties>
    <hibernate.version>7.4.0.Final</hibernate.version>
  </properties>
```

### Configuration

Configure `application.properties` to use `SpannerPostgreSQLDialect` and the Spanner JDBC driver:

```properties
# Spanner connection URL.
spanner.project=PROJECT_ID
spanner.instance=INSTANCE_ID
spanner.database=DATABASE_ID

# Use bit_reversed_positive sequences to avoid write hotspots on generated keys.
spring.datasource.url=jdbc:cloudspanner:/projects/${spanner.project}/instances/${spanner.instance}/databases/${spanner.database}?defaultsequencekind=bit_reversed_positive
spring.datasource.driver-class-name=com.google.cloud.spanner.jdbc.JdbcDriver

# Specify the built-in Spanner PostgreSQL Hibernate dialect.
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.SpannerPostgreSQLDialect

spring.jpa.hibernate.ddl-auto=update

# Enable JDBC batching.
spring.jpa.properties.hibernate.jdbc.batch_size=100
spring.jpa.properties.hibernate.order_inserts=true

# Display formatted SQL statements for debugging if needed.
spring.jpa.properties.hibernate.show_sql=true
spring.jpa.properties.hibernate.format_sql=true
```

To authenticate with Spanner, configure [Application Default Credentials (ADC)](https://docs.cloud.google.com/docs/authentication/provide-credentials-adc) for the JDBC driver. On Google Cloud, attach a service account to your compute resource (or use Workload Identity Federation for GKE). For local development, run `gcloud auth application-default login` .

## Use PGAdapter

For projects using Spring Boot 3.x (Hibernate ORM 6.x), or if you prefer to connect with the standard PostgreSQL JDBC driver and Hibernate dialect, you can integrate Spanner PostgreSQL-dialect databases with Spring Data JPA through [PGAdapter](https://docs.cloud.google.com/spanner/docs/pgadapter) . This setup also works with Spring Boot 4.x.

To see an example, refer to the full [working sample application](https://github.com/GoogleCloudPlatform/pgadapter/blob/-/samples/java/spring-data-jpa) on GitHub.

### Dependencies

In your project, add Apache Maven dependencies for [Spring Data JPA](https://spring.io/projects/spring-data-jpa) , the [PostgreSQL JDBC driver](https://github.com/pgjdbc/pgjdbc) , and [PGAdapter](https://docs.cloud.google.com/spanner/docs/pgadapter) .

```xml
  <dependencies>
    <!-- Spring Data JPA -->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <!-- Add the PostgreSQL JDBC driver -->
    <dependency>
      <groupId>org.postgresql</groupId>
      <artifactId>postgresql</artifactId>
    </dependency>
    <!-- Add PGAdapter as a dependency, so we can start it in-process -->
    <dependency>
      <groupId>com.google.cloud</groupId>
      <artifactId>google-cloud-spanner-pgadapter</artifactId>
    </dependency>
  </dependencies>
```

### Start PGAdapter in-process

Add the following method to your application to start PGAdapter directly from your Java application. PGAdapter runs in the same JVM as your application, and the application connects to PGAdapter on `localhost:port` .

```java
  /** Starts PGAdapter in-process and returns a reference to the server. */
  static ProxyServer startPGAdapter() {
    // Start PGAdapter using the default credentials of the runtime environment on port 9432.
    OptionsMetadata options = OptionsMetadata.newBuilder().setPort(9432).build();
    ProxyServer server = new ProxyServer(options);
    server.startServer();
    server.awaitRunning();

    return server;
  }
```

### Configuration

Configure `application.properties` to use the PostgreSQL Hibernate Dialect and the PostgreSQL JDBC Driver. Configure the PostgreSQL JDBC Driver to connect to a PostgreSQL-dialect database through PGAdapter.

```properties
# The example uses the standard PostgreSQL Hibernate dialect.
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect

# Defining these properties here makes it a bit easier to build the connection string.
# Change these to match your Cloud Spanner PostgreSQL-dialect database.
spanner.project=my-project
spanner.instance=my-instance
spanner.database=my-database
# This setting ensures that PGAdapter automatically commits the current transaction if it encounters
# a DDL statement in a read/write transaction, and then executes the DDL statements as a single DDL
# batch.
spanner.ddl_transaction_mode=options=-c%20spanner.ddl_transaction_mode=AutocommitExplicitTransaction

# This is the connection string to PGAdapter running in-process.
spring.datasource.url=jdbc:postgresql://localhost:9432/projects%2F${spanner.project}%2Finstances%2F${spanner.instance}%2Fdatabases%2F${spanner.database}?${spanner.ddl_transaction_mode}

# You can display SQL statements and stats for debugging if needed.
spring.jpa.properties.hibernate.show_sql=true
spring.jpa.properties.hibernate.format_sql=true

# Enable JDBC batching.
spring.jpa.properties.hibernate.jdbc.batch_size=100
spring.jpa.properties.hibernate.order_inserts=true
```

## What's next

- Learn more about [Spring Data JPA](https://spring.io/projects/spring-data-jpa) .
- Learn more about [Hibernate ORM](https://hibernate.org/orm/) .
- [Integrate Spanner with Hibernate ORM (PostgreSQL dialect)](https://docs.cloud.google.com/spanner/docs/use-hibernate-postgresql) .
- View the repository for [PGAdapter](https://github.com/GoogleCloudPlatform/pgadapter) on GitHub.
- [File a GitHub issue](https://github.com/GoogleCloudPlatform/pgadapter/issues) to report a bug or ask a question about PGAdapter.
- [Integrate Spanner with Spring Data JPA (GoogleSQL dialect)](https://docs.cloud.google.com/spanner/docs/use-spring-data-jpa) .
