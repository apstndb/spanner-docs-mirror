---
name: documents/docs.cloud.google.com/spanner/docs/pgadapter-start
uri: https://docs.cloud.google.com/spanner/docs/pgadapter-start
title: Start PGAdapter
description: Start PGAdapter to connect PostgreSQL clients, drivers, and ORMs to your Spanner PostgreSQL interface databases.
data_source: docs.cloud.google.com
---

This document shows you how to start PGAdapter to connect your PostgreSQL clients and applications to Spanner by using the PostgreSQL wire protocol. For more information or to download binaries, see [PGAdapter overview](https://docs.cloud.google.com/spanner/docs/pgadapter) and [Get PGAdapter](https://docs.cloud.google.com/spanner/docs/pgadapter-get) .

You can start PGAdapter in the following ways:

- As a standalone process
- Within a Docker container
- On Cloud Run
- Using PGAdapter as a sidecar proxy (for example, in a Kubernetes cluster)
- In-process with your Java application
- Using Spanner PG Connector ( `spgc` ) to run PostgreSQL command-line tools

## Before you begin

Before starting PGAdapter, ensure that you have authenticated with either a user account or service account on the machine where PGAdapter will be running. If you are using a service account, you must know the location of the JSON key file (the credentials file). You can then either specify the credentials path with the PGAdapter `-c` option, or by setting the `GOOGLE_APPLICATION_CREDENTIALS` environment variable.

For more information, see:

- [Authenticate to Spanner](https://docs.cloud.google.com/spanner/docs/authentication)
- [How Application Default Credentials works](https://docs.cloud.google.com/docs/authentication/application-default-credentials)

## Choose a method for running PGAdapter

You can start PGAdapter as a standalone process, within a Docker container, on Cloud Run, in-process with your Java application, or using Spanner PG Connector ( `spgc` ). When you start PGAdapter, you typically specify the project and Spanner instance ID, and optionally the database to connect to. You can also specify the path for a JSON-formatted credentials file (key file).

### Standalone

Download PGAdapter with the following command.

```bash
wget https://storage.googleapis.com/pgadapter-jar-releases/pgadapter.tar.gz \
    && tar -xzvf pgadapter.tar.gz
```

Start PGAdapter with the following command.

```bash
java -jar pgadapter.jar [-p PROJECT_ID] [-i INSTANCE_ID] \
    [-d DATABASE_ID] \
    [-c CREDENTIALS_FILE_PATH] \
    ADDITIONAL_OPTIONS
```

The following options are optional:

`-p `` project_id`  
ID of the project that the Spanner database is running in. If you omit this option and no default project ID is set in the environment (for example, by the `GOOGLE_CLOUD_PROJECT` environment variable), clients must connect with a fully qualified database name in the format `projects/ `` PROJECT_ID `` /instances/ `` INSTANCE_ID `` /databases/ `` DATABASE_ID` .

`-i `` instance_id`  
Spanner instance ID. If you omit this option, clients must connect with a fully qualified database name.

`-d `` database_id`  
ID of the Spanner database to connect to. If you specify this option, PGAdapter ignores the database in client connection requests, and all connections use this database. Omit this option to let clients choose the database. This option requires the `-p` and `-i` options.

If you omit this option, specify the database in your client's connection string. For an example, see [Connect to a running PGAdapter instance](https://docs.cloud.google.com/spanner/docs/psql-connect#connect-pgadapter) .

`-r databaseRole= `` database_role`  
Database role to use for the session. For more information, see [Authorization with PGAdapter](https://docs.cloud.google.com/spanner/docs/pgadapter#pgadapter-authorization) .

`-c `` credentials_file_path`  
Full path for the keys file containing the service account credentials in JSON format. If this option is not set, credentials are read from the path specified by the `GOOGLE_APPLICATION_CREDENTIALS` environment variable.

To learn how to create a service account and download a JSON-formatted key file, see [Creating a service account](https://cloud.google.com/docs/authentication/production#create_service_account) .

Ensure that you grant the service account sufficient credentials to access the database.

You can omit this option if you first authenticate with the Google Cloud CLI with the following command:

`gcloud auth application-default login`

For more information, see [Set up authentication and authorization.](https://docs.cloud.google.com/spanner/docs/getting-started/set-up#set_up_authentication_and_authorization)

`-s `` port`  
Port that PGAdapter listens on. Defaults to 5432 (the default PostgreSQL port).

`-v `` version_number`  
Version number of PostgreSQL to expose to the client during connection. Default value is 14.1

Some PostgreSQL applications and drivers enable additional features depending on this version number. Spanner might not support these features. See [Drivers and Clients](https://github.com/GoogleCloudPlatform/pgadapter#drivers-and-clients) for a full list of supported clients.

`-x`  
Enable connections from hosts other than localhost. *Don't use when starting PGAdapter in standalone mode. Use only when starting within a Docker container* .

By default, as a security measure, PGAdapter accepts connections only from localhost.

The following example starts PGAdapter in standalone mode on port 5432 using the default application credentials.

```sh
java -jar pgadapter.jar \
-p my-project \
-i my-instance \
-d my-database \
-s 5432
```

### Docker

Start PGAdapter with the following command.

```bash
docker run -d -p HOST-PORT:DOCKER-PORT \
-v CREDENTIALS_FILE_PATH:/acct_credentials.json \
gcr.io/cloud-spanner-pg-adapter/pgadapter:latest \
[-p PROJECT_ID] [-i INSTANCE_ID] [-d DATABASE_ID] \
-c /acct_credentials.json -x OTHER_PGAdapter_OPTIONS
```

In addition to the PGAdapter `-c` option and the optional `-p` , `-i` , and `-d` options, the following options are required:

`-p 127.0.0.1: `` HOST-PORT `` : `` DOCKER-PORT`  
This Docker option maps the port `DOCKER-PORT` inside the Docker container to the port `HOST-PORT` outside the container. `DOCKER-PORT` must match how PGAdapter is configured inside the container. It defaults to 5432. `HOST-PORT` is the port that Docker should listen on outside the container for connection requests. It must always be an available port on localhost.

For more information, see [Publish or expose port (-p, --expose)](https://docs.docker.com/engine/reference/commandline/run/#publish-or-expose-port--p---expose) in the Docker documentation.

`-v `` CREDENTIALS_FILE_PATH `` : `` in_container_mount_point`  
This Docker option bind mounts a shared volume. It maps the host path outside the container to a volume (mount point) inside the container. The host and container paths are separated by a colon (:).

This option lets PGAdapter access the JSON credentials file that is outside the container. In the preceding example, the `-c` option references the in-container mount point. This example names the in-container mount point `/acct_credentials.json` . You can name it whatever you want.

For more information, see [VOLUME (shared filesystems)](https://docs.docker.com/engine/reference/run/#volume-shared-filesystems) in the Docker documentation.

`-x`  
Enable connections from hosts other than localhost. This is needed because the port inside the container that is mapped to the host port does not appear to PGAdapter as localhost.

The following options are optional:

`-r databaseRole= `` database_role`  
Database role to use for the session. For more information, see [Authorization with PGAdapter](https://docs.cloud.google.com/spanner/docs/pgadapter#pgadapter-authorization) .

In the following example, the Docker port and host port are both set to the PostgreSQL database service default port 5432.

```bash
docker run -d -p 127.0.0.1:5432:5432 \
-v /tmp/credentials.json:/acct_credentials.json \
gcr.io/cloud-spanner-pg-adapter/pgadapter:latest \
-p my_project -i my_instance -d my_database \
-c /acct_credentials.json -x
```

### Cloud Run

You can't deploy PGAdapter as a standalone service on Cloud Run, but you can deploy it as a sidecar proxy.

Running PGAdapter in a sidecar pattern is recommended over running it as a separate service for the following reasons:

- Prevents a single point of failure. Each application's access to your database is independent of the others, making them more resilient.
- The number of PGAdapter instances automatically scales linearly with the number of application instances.

The PGAdapter GitHub repository contains several [working sample applications using Cloud Run and PGAdapter as a sidecar proxy](https://github.com/GoogleCloudPlatform/pgadapter/tree/postgresql-dialect/samples/cloud-run) for various programming languages. For a walkthrough of deploying PGAdapter as a sidecar proxy on Cloud Run, see the Google Cloud blog post [Use standard PostgreSQL drivers to connect to Spanner](https://cloud.google.com/blog/products/databases/use-standard-postgresql-drivers-to-connect-to-spanner) .

The following configuration file shows how to add PGAdapter as a sidecar proxy to Cloud Run:

```yaml
apiVersion: serving.knative.dev/v1
  kind: Service
  metadata:
    name: pgadapter-sidecar-example
  spec:
    template:
      metadata:
        annotations:
          run.googleapis.com/execution-environment: gen1
          # This registers 'pgadapter' as a dependency of 'app' and ensures that pgadapter starts
          # before the app container.
          run.googleapis.com/container-dependencies: '{"app":["pgadapter"]}'
      spec:
        # Create an in-memory volume that can be used for Unix domain sockets.
        volumes:
          - name: sockets-dir
            emptyDir:
              # This directory contains the virtual socket files that are used to
              # communicate between your application and PGAdapter.
              sizeLimit: 50Mi
              medium: Memory
        containers:
          # This is the main application container.
          - name: app
            # Example: europe-north1-docker.pkg.dev/my-test-project/cloud-run-source-deploy/pgadapter-sidecar-example
            image: MY-REGION.pkg.dev/MY-PROJECT/cloud-run-source-deploy/pgadapter-sidecar-example
            # The PGADAPTER_HOST variable is set to point to /sockets, which is the shared in-memory
            # volume that is used for Unix domain sockets.
            env:
              - name: SPANNER_PROJECT
                value: my-project
              - name: SPANNER_INSTANCE
                value: my-instance
              - name: SPANNER_DATABASE
                value: my-database
              - name: PGADAPTER_HOST
                value: /sockets
              - name: PGADAPTER_PORT
                value: "5432"
            ports:
              - containerPort: 8080
            volumeMounts:
              - mountPath: /sockets
                name: sockets-dir
          # This is the PGAdapter sidecar container.
          - name: pgadapter
            image: gcr.io/cloud-spanner-pg-adapter/pgadapter
            volumeMounts:
              - mountPath: /sockets
                name: sockets-dir
            args:
              - -dir /sockets
              - -x
            # Add a startup probe that checks that PGAdapter is listening on port 5432.
            startupProbe:
              initialDelaySeconds: 10
              timeoutSeconds: 10
              periodSeconds: 10
              failureThreshold: 3
              tcpSocket:
                port: 5432
```

### Sidecar Proxy

You can use PGAdapter as a sidecar proxy in, for example, a Kubernetes cluster. Kubernetes sidecar containers run in parallel with the main container in the pod.

Running PGAdapter in a sidecar pattern is recommended over running it as a separate service for the following reasons:

- Prevents a single point of failure. Each application's access to your database is independent of the others, making them more resilient.
- Because PGAdapter consumes resources in a linear relation to usage, this pattern lets you more accurately scope and request resources to match your applications as they scale.

The following configuration file shows how to add PGAdapter as a sidecar proxy to your Kubernetes cluster:

```yaml
containers:
- name: pgadapter
image: gcr.io/cloud-spanner-pg-adapter/pgadapter
ports:
  - containerPort: 5432
args:
  - "-p my-project"
  - "-i my-instance"
  - "-d my-database"
  - "-x"
resources:
  requests:
    # PGAdapter's memory use scales linearly with the number of active
    # connections. Fewer open connections will use less memory. Adjust
    # this value based on your application's requirements.
    memory: "512Mi"
    # PGAdapter's CPU use scales linearly with the amount of IO between
    # the database and the application. Adjust this value based on your
    # application's requirements.
    cpu: "1"
```

The PGAdapter GitHub repository contains a [step-by-step guide and a sample application](https://github.com/GoogleCloudPlatform/pgadapter/blob/-/samples/sidecar-proxy) . This sample includes instructions for using [Workload Identity Federation for GKE](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/workload-identity) with PGAdapter.

### Java In-process

Create and start a PGAdapter instance with your Java code. This is the recommended setup for Java applications.

If you are using a service account for authentication, ensure that the `GOOGLE_APPLICATION_CREDENTIALS` environment variable is set to the path of the credentials file.

1.  Add `google-cloud-spanner-pgadapter` as a dependency to your project. For details, see [Get PGAdapter](https://docs.cloud.google.com/spanner/docs/pgadapter-get) .
2.  Build a server using the `com.google.cloud.spanner.pgadapter.ProxyServer` class.

```java
/**
* Starts PGAdapter in-process and returns a reference to the server. Use this reference to
* gracefully shut down the server when your application shuts down.
*
* @param project the Google Cloud project that PGAdapter should connect to
* @param instance the Spanner instance that PGAdapter should connect to
* @param credentialsFile the full path of a credentials file that PGAdapter should use, or 
*     null if PGAdapter should use the application default credentials
*/
static Server startPGAdapter(String project, String instance, String credentialsFile) {
OptionsMetadata.Builder builder =
    OptionsMetadata.newBuilder()
        .setProject(project)
        .setInstance(instance)
        // Start PGAdapter on any available port.
        .setPort(0);
if (credentialsFile != null) {
  builder.setCredentialsFile(credentialsFile);
}
ProxyServer server = new ProxyServer(builder.build());
server.startServer();
server.awaitRunning();

return new PGAdapter(server);
}
```

The PGAdapter GitHub repository contains a [full sample application](https://github.com/GoogleCloudPlatform/pgadapter/blob/-/samples/java/jdbc) .

### Spanner PG Connector (spgc)

`spanner-pg-connector` (aliased as `spgc` ) is a standalone CLI wrapper for running PostgreSQL command-line tools (such as `psql` or `pg_dump` ) against Spanner. It bundles PGAdapter and a minimal Java runtime, so you don't need Java or Docker installed locally. When you run a command, `spgc` starts PGAdapter in the background on a dynamically assigned `localhost` port and sets `PGHOST` and `PGPORT` . It then runs your PostgreSQL client command and stops PGAdapter when the command exits.

> **Note:** `spgc` doesn't bundle the PostgreSQL client tool (for example, `psql` ). Install the client tool and add it to your `PATH` .

#### Install `spgc` using the installer script

By default, the installer downloads the latest release into `~/.spanner-pg-connector` and adds that directory to your `PATH` .

To install `spgc` on Linux ( `x86_64` ) or macOS ( `aarch64` or `x86_64` ), run the following command:

```bash
curl -fsSL https://raw.githubusercontent.com/GoogleCloudPlatform/pgadapter/postgresql-dialect/spanner-pg-connector/install.sh | sh
```

To install `spgc` on Windows ( `x86_64` , PowerShell), run the following command:

```powershell
irm https://raw.githubusercontent.com/GoogleCloudPlatform/pgadapter/postgresql-dialect/spanner-pg-connector/install.ps1 | iex
```

To customize the installation on Linux or macOS with `VERSION` and `INSTALL_DIR` , run the following command:

```bash
curl -fsSL https://raw.githubusercontent.com/GoogleCloudPlatform/pgadapter/postgresql-dialect/spanner-pg-connector/install.sh \
  | VERSION=VERSION INSTALL_DIR="INSTALL_DIR" sh
```

To customize the installation on Windows (PowerShell) with `VERSION` and `INSTALL_DIR` , run the following command:

```powershell
$env:VERSION = "VERSION"; $env:INSTALL_DIR = "INSTALL_DIR"; irm https://raw.githubusercontent.com/GoogleCloudPlatform/pgadapter/postgresql-dialect/spanner-pg-connector/install.ps1 | iex
```

#### Install `spgc` manually (without the installer script)

You can also download and extract the release archive directly from Artifact Registry, then add the extracted directory to your `PATH` . The archive includes both `spanner-pg-connector` and `spgc` .

To install `spgc` manually on Linux or macOS, run the following commands (set `PLATFORM` to `linux-x64` , `mac-aarch64` , or `mac-x64` ):

```bash
VERSION=VERSION
PLATFORM=PLATFORM # linux-x64, mac-aarch64, or mac-x64
INSTALL_DIR="INSTALL_DIR"
mkdir -p "${INSTALL_DIR}"
curl -fsSL "https://artifactregistry.googleapis.com/v1/projects/cloud-spanner-pg-adapter/locations/us/repositories/spanner-pg-connector/files/spanner-pg-connector:${VERSION}:spanner-pg-connector-${PLATFORM}.tar.gz:download?alt=media" \
  | tar -xz -C "${INSTALL_DIR}"
export PATH="${INSTALL_DIR}:$PATH"
```

To install `spgc` manually on Windows (PowerShell), run the following commands:

```powershell
$Version = "VERSION"
$InstallDir = "INSTALL_DIR"
$ZipPath = Join-Path $env:TEMP "spanner-pg-connector-windows-x64.zip"
New-Item -ItemType Directory -Path $InstallDir -Force | Out-Null
Invoke-RestMethod -Uri "https://artifactregistry.googleapis.com/v1/projects/cloud-spanner-pg-adapter/locations/us/repositories/spanner-pg-connector/files/spanner-pg-connector:${Version}:spanner-pg-connector-windows-x64.zip:download?alt=media" -OutFile $ZipPath
Expand-Archive -Path $ZipPath -DestinationPath $InstallDir -Force
$env:PATH = "$env:PATH;$InstallDir"
```

To keep `spgc` on your `PATH` across terminal sessions, add the installation directory to your shell profile (such as `~/.bashrc` or `~/.zshrc` on Linux and macOS) or your user `Path` environment variable on Windows.

To verify the installation, check the `spgc` version:

```bash
spgc --version
```

#### Authentication

`spgc` doesn't require a PostgreSQL username or password between the client tool and the local PGAdapter proxy. To authenticate with Spanner, `spgc` uses Google Cloud [Application Default Credentials (ADC)](https://docs.cloud.google.com/docs/authentication/application-default-credentials) in the following order:

1.  **`GOOGLE_APPLICATION_CREDENTIALS` environment variable** : points to a service account key or credentials JSON file.
2.  **User credentials from the gcloud CLI** : run `gcloud auth application-default login` to set up these credentials.
3.  **Attached service account** : `spgc` uses the attached service account when you run it on Google Cloud environments such as Compute Engine, Cloud Shell, Cloud Workstations, Cloud Run, or Workload Identity Federation for GKE.

When you connect to the [Spanner emulator](https://docs.cloud.google.com/spanner/docs/emulator) ( `SPANNER_EMULATOR_HOST` ), `spgc` disables authentication.

#### Usage and environment variables

Pass the client command and its arguments directly to `spgc` (or `spanner-pg-connector` ):

```bash
spgc psql -d "projects/PROJECT_ID/instances/INSTANCE_ID/databases/DATABASE_ID"
```

You can also configure the project, instance, default database, or emulator using environment variables:

`GOOGLE_CLOUD_PROJECT`  
Google Cloud project ID.

`SPANNER_INSTANCE`  
Spanner instance ID.

`SPANNER_DATABASE`  
Default Spanner database ID. `spgc` uses this value if the command doesn't specify `-d` , `--dbname` , or `--database` .

`SPANNER_EMULATOR_HOST`  
If set, connects to the Spanner emulator at `HOST `` : `` PORT` (for example, `localhost:9010` ) instead of Spanner. Unset this variable when you connect to Spanner.

`GOOGLE_APPLICATION_CREDENTIALS`  
Optional path to a Google Cloud credentials JSON file.

The following examples show how to run `spgc` with environment variables:

```bash
export GOOGLE_CLOUD_PROJECT=PROJECT_ID
export SPANNER_INSTANCE=INSTANCE_ID

# Start an interactive psql session
spgc psql -d DATABASE_ID

# Run a single query
spgc psql -d DATABASE_ID -c "SELECT 1"

# Connect to the Spanner emulator
SPANNER_EMULATOR_HOST=localhost:9010 spgc psql -d test-database
```

## Resource allocation guidance for the PGAdapter sidecar proxy

The following guidelines can help you configure the CPU and memory resources for the PGAdapter sidecar proxy. The optimal values vary depending on your specific workload.

### Memory

Because PGAdapter doesn't cache much data, it requires memory to convert query results from the Spanner gRPC format to the PostgreSQL wire protocol format. This is especially relevant for workloads with large binary columns because Spanner and PostgreSQL handle these data types differently.

To determine how much memory to allocate, use the following formula for memory allocation, where `<var>number of concurrent connections</var>` is the number of simultaneous connections your application handles:

384 MB + (2 MB \* ` number of concurrent connections ` )

For example, if your application handles 200 concurrent connections, allocate approximately 784 MB of memory:

384 MB + (2 MB \* 200) = 784 MB

Start with this baseline memory allocation. Monitor its usage under a realistic load to fine-tune the value for your specific needs.

### CPU

PGAdapter isn't CPU-intensive. This is because its primary role is to act as a pass-through proxy. However, CPU usage increases with the amount of data being sent and received.

Consider the following factors when allocating CPU:

- **Workload:** Applications that execute queries returning large amounts of data require more CPU power per connection than those that return only a few rows and columns.
- **Application access pattern:** If your application accesses Spanner synchronously, it is idle while waiting for data from the proxy. In this case, the application and the proxy are less likely to compete for CPU resources.

Start with a baseline CPU allocation. Monitor its usage under a realistic load to fine-tune the value for your specific needs.

## What's next

- [Connect `psql` to a PostgreSQL database](https://docs.cloud.google.com/spanner/docs/psql-connect)
- [Connect `JDBC` to a PostgreSQL database](https://docs.cloud.google.com/spanner/docs/pg-jdbc-connect)
- [Connect `pgx` to a PostgreSQL database](https://docs.cloud.google.com/spanner/docs/pg-pgx-connect)
- [Connect `psycopg2` to a PostgreSQL database](https://docs.cloud.google.com/spanner/docs/pg-psycopg2-connect)
- [Connect `psycopg3` to a PostgreSQL database](https://docs.cloud.google.com/spanner/docs/pg-psycopg3-connect)
- [Connect `node-postgres` to a PostgreSQL database](https://docs.cloud.google.com/spanner/docs/pg-node-postgres-connect)
- [See an overview of drivers and ORMs supported for Spanner](https://docs.cloud.google.com/spanner/docs/drivers-overview)
