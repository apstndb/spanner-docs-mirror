---
name: documents/docs.cloud.google.com/spanner/docs/use-oss-r2dbc
uri: https://docs.cloud.google.com/spanner/docs/use-oss-r2dbc
title: Use the open-source R2DBC driver
description: Use the open-source R2DBC driver for Spanner to build reactive Java applications that interact with your database asynchronously.
data_source: docs.cloud.google.com
---

[R2DBC](https://r2dbc.io/) is a specification for non-blocking access to relational databases, based on [Reactive Streams](https://www.reactive-streams.org/) . The Spanner R2DBC driver gives your application reactive, non-blocking access to Spanner.

## Add dependencies

If your application is built on Spring Data, add the Spring Data R2DBC dialect for Spanner. Otherwise, add only the Spanner R2DBC driver.

### Use the Spanner R2DBC driver

To add only the Spanner R2DBC driver to your application, add the following dependency:

```xml
<dependency>
  <groupId>com.google.cloud</groupId>
  <artifactId>cloud-spanner-r2dbc</artifactId>
  <version>1.3.0</version>
</dependency>
```

For more information, see the [Spanner R2DBC driver GitHub repository](https://github.com/GoogleCloudPlatform/cloud-spanner-r2dbc) and the [sample code](https://github.com/GoogleCloudPlatform/cloud-spanner-r2dbc/tree/main/cloud-spanner-r2dbc-samples/cloud-spanner-r2dbc-sample) .

### Use the Spring Data R2DBC dialect for Spanner

For users of the Spring Framework, Spring Data provides familiar abstractions to simplify interaction with common database operations.

To use [Spring Data R2DBC](https://spring.io/projects/spring-data-r2dbc) features with Spanner, add the following dependency to your project. The driver is a transitive dependency of the dialect.

```xml
<dependency>
  <groupId>com.google.cloud</groupId>
  <artifactId>cloud-spanner-spring-data-r2dbc</artifactId>
  <version>1.2.2</version>
</dependency>
```

To learn how to use the Spring Data R2DBC template and repositories, see the [Spring Data R2DBC reference](https://docs.spring.io/spring-data/r2dbc/docs/current/reference/html/) . To see which objects are automatically configured for you, see the [Spring Boot reference](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#boot-features-r2dbc) .

For more information, see the [Spanner Spring Data R2DBC GitHub repository](https://github.com/GoogleCloudPlatform/cloud-spanner-r2dbc/tree/main/cloud-spanner-spring-data-r2dbc) .

## Spring Boot configuration

Regardless of which R2DBC dependency you use, if your application is based on Spring Boot, the framework attempts to automatically configure and provide a connection factory for you.

Provide a `spring.r2dbc.url` property so that Spring Boot autoconfiguration can create the R2DBC connection factory. The following sample `application.properties` entry shows the format:

```properties
spring.r2dbc.url=\
r2dbc:cloudspanner://spanner.googleapis.com:443/projects/${project}/instances/${instance}/databases/${database}
```

## What's next

- Learn more about using Spanner through R2DBC with these [code examples](https://github.com/GoogleCloudPlatform/cloud-spanner-r2dbc/tree/main/cloud-spanner-r2dbc-samples) .
- Learn more about [R2DBC](https://r2dbc.io/) .
- [File a GitHub issue](https://github.com/GoogleCloudPlatform/cloud-spanner-r2dbc/issues) to report a bug or ask a question about Spanner R2DBC support.
