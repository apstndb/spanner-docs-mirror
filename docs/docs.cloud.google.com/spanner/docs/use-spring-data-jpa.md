---
name: documents/docs.cloud.google.com/spanner/docs/use-spring-data-jpa
uri: https://docs.cloud.google.com/spanner/docs/use-spring-data-jpa
title: Integrate Spanner with Spring Data JPA (GoogleSQL dialect)
description: Use Spring Data JPA with Spanner to build Java applications, using its ORM capabilities.
data_source: docs.cloud.google.com
---

Spring Data JPA, part of the larger Spring Data family, makes it easier to implement JPA based repositories. Spring Data JPA supports Spanner and a wide range of other database systems. It adds an abstraction layer between your application and your database that makes your application easier to port from one database system to another.

You can integrate GoogleSQL-dialect databases with Spring Data JPA using [Hibernate ORM 6.x and 7.x](https://hibernate.org/orm/) . Hibernate ORM includes a built-in Spanner dialect, and you can also use the [Google-maintained Hibernate dialect](https://github.com/GoogleCloudPlatform/google-cloud-spanner-hibernate) on GitHub. Both dialects produce SQL, DML, and DDL statements for most common entity types and relationships using standard Hibernate and Jakarta Persistence (JPA) annotations.

## Before you begin

To authenticate with Spanner, configure [Application Default Credentials (ADC)](https://docs.cloud.google.com/docs/authentication/provide-credentials-adc) for the Spanner JDBC driver. On Google Cloud, attach a service account to your compute resource (or use Workload Identity Federation for GKE). For local development, run `gcloud auth application-default login` .

## Use built-in Hibernate integration (Hibernate ORM 7.4+)

Starting with Hibernate ORM 7.4, Hibernate includes a built-in dialect for Spanner ( `org.hibernate.dialect.SpannerDialect` ). Using Hibernate ORM 7.4 or later with Spring Data JPA requires Spring Boot 4.x. Spring Boot 4.1 and later include Hibernate 7.4 by default; on Spring Boot 4.0, upgrade Hibernate to `7.4.0.Final` or later. If your project uses Spring Boot 3.x (Hibernate ORM 6.x), then use the [Google-maintained external dialect](https://docs.cloud.google.com/spanner/docs/use-spring-data-jpa#setup-external) instead.

For new projects on Spring Boot 4.x, use this built-in dialect because it doesn't require adding the external `google-cloud-spanner-hibernate-dialect` dependency. The built-in dialect supports standard Hibernate and JPA features. If your application requires [advanced Spanner-specific features](https://docs.cloud.google.com/spanner/docs/use-spring-data-jpa#setup-external) , then use the Google-maintained external dialect instead.

### Dependencies

In your Spring Boot 4.x project, add Apache Maven dependencies for [Spring Data JPA](https://spring.io/projects/spring-data-jpa) and the officially supported [Spanner open source JDBC driver](https://docs.cloud.google.com/spanner/docs/use-oss-jdbc) . To find the most recent versions of these dependencies, see the [Hibernate ORM releases](https://hibernate.org/orm/releases/) and the [Spanner JDBC driver releases](https://github.com/googleapis/google-cloud-java/releases) .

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

Configure `application.properties` to use the built-in Spanner Hibernate dialect and the Spanner JDBC driver:

```properties
# Spanner connection URL.
# - PROJECT_ID: Replace with your Google Cloud project ID.
# - INSTANCE_ID: Replace with your Spanner instance ID.
# - DATABASE_NAME: Replace with the name of your Spanner database.

spring.datasource.url=jdbc:cloudspanner:/projects/PROJECT_ID/instances/INSTANCE_ID/databases/DATABASE_NAME

# Specify the Spanner JDBC driver.
spring.datasource.driver-class-name=com.google.cloud.spanner.jdbc.JdbcDriver

# Specify the built-in Spanner Hibernate dialect.
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.SpannerDialect
```

## Use Google-maintained Spanner dialect

Use the [Google-maintained Spanner dialect](https://github.com/GoogleCloudPlatform/google-cloud-spanner-hibernate) ( `com.google.cloud.spanner.hibernate.SpannerDialect` ) for projects on Hibernate 6.x or 7.x before 7.4. You can also use it if you need advanced Spanner-specific features that the built-in dialect doesn't support yet.

The Google-maintained dialect supports the following advanced features:

- Interleaved table hierarchies ( `@Interleaved` )
- Query, index, and scan hints
- DDL schema batching
- Transaction tagging ( `@TransactionTag` )
- Pooled sequences ( `@PooledBitReversedSequenceGenerator` )

To see an example, refer to the full [working sample application](https://github.com/GoogleCloudPlatform/google-cloud-spanner-hibernate/blob/-/google-cloud-spanner-hibernate-samples/spring-data-jpa-full-sample) on GitHub.

### Dependencies

In your project, add Apache Maven dependencies for [Spring Data JPA](https://spring.io/projects/spring-data-jpa) , the [Google-maintained Spanner Hibernate dialect](https://github.com/GoogleCloudPlatform/google-cloud-spanner-hibernate) , and the officially supported [Spanner open source JDBC driver](https://docs.cloud.google.com/spanner/docs/use-oss-jdbc) :

```xml
  <dependencies>
    <!-- Spring Data JPA -->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <!-- Spanner Hibernate dialect and JDBC driver -->
    <dependency>
      <groupId>com.google.cloud</groupId>
      <artifactId>google-cloud-spanner-hibernate-dialect</artifactId>
      <version>4.3.1</version>
    </dependency>
    <dependency>
      <groupId>com.google.cloud</groupId>
      <artifactId>google-cloud-spanner-jdbc</artifactId>
      <version>2.40.0</version>
    </dependency>
  </dependencies>
```

### Configuration

Configure `application.properties` to use the Google-maintained Spanner Hibernate dialect and the Spanner JDBC driver:

```properties
# Spanner connection URL.
# - PROJECT_ID: Replace with your Google Cloud project ID.
# - INSTANCE_ID: Replace with your Spanner instance ID.
# - DATABASE_NAME: Replace with the name of your Spanner database.

spring.datasource.url=jdbc:cloudspanner:/projects/PROJECT_ID/instances/INSTANCE_ID/databases/DATABASE_NAME

# Specify the Spanner JDBC driver.
spring.datasource.driver-class-name=com.google.cloud.spanner.jdbc.JdbcDriver

# Specify the Google-maintained Spanner Hibernate dialect.
spring.jpa.properties.hibernate.dialect=com.google.cloud.spanner.hibernate.SpannerDialect
```

## What's next

- Learn more about [Spring Data JPA](https://spring.io/projects/spring-data-jpa) .
- Learn more about [Hibernate ORM](https://hibernate.org/orm/) .
- View the repository for the [Google-maintained Spanner dialect](https://github.com/GoogleCloudPlatform/google-cloud-spanner-hibernate) on GitHub.
- [File a GitHub issue](https://github.com/GoogleCloudPlatform/google-cloud-spanner-hibernate/issues) to report a bug or ask a question about the Google-maintained Spanner dialect.
- [Integrate Spanner with Spring Data JPA (PostgreSQL dialect)](https://docs.cloud.google.com/spanner/docs/use-spring-data-jpa-postgresql) .
