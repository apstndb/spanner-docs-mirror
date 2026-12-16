---
name: documents/docs.cloud.google.com/spanner-omni/deploy-encryption-vms
uri: https://docs.cloud.google.com/spanner-omni/deploy-encryption-vms
title: Create a deployment with TLS encryption on VMs
description: Describes how to add TLS encryption to a deployment of Spanner Omni on virtual machines (VMs).
data_source: docs.cloud.google.com
---

This document describes how to add TLS encryption to a Spanner Omni deployment on virtual machines (VMs). A deployment with network security features uses Transport Layer Security (TLS) 1.3 to encrypt and authenticate communication within the deployment and with its clients. Spanner Omni provides mutual TLS (mTLS) for enhanced security, where both parties establish authenticity before exchanging data. mTLS is optional between the client and the server, but Spanner Omni servers communicate with each other over mTLS.

## Before you begin

Before you begin, ensure your environment meets the following requirements:

- Make sure you have SSH access to each machine in the deployment. This access lets you download and run the Spanner Omni binary.

- Configure host and virtual private cloud (VPC) firewall rules (or cloud security groups) to segment network access by port (assuming the default base port of `15000` ):

  - **Client API ( `15000` TCP)** : Allow traffic from database clients and your client-facing load balancer.
  - **Internal inter-server communication ( `15001` through `15011` and `15013` through `15031` TCP, and `15011` UDP)** : Allow traffic only between Spanner Omni server VMs (and worker VMs, if used). Block untrusted client networks from reaching these ports. If you run the Spanner Omni console on a server VM, allow trusted operator access to port `15026` separately.
  - **Status, health checks, and metrics ( `15012` TCP)** : Allow traffic only from the IP ranges for your load balancer's health-check probes ( `/healthz` ), Prometheus scrapers ( `/metrics` , `/metrics/targets` , and `/metrics/targets/workers` ), and trusted operator hosts. Don't expose port `15012` to database clients or untrusted networks.

- Each machine must have sufficient storage to host the data the deployment handles.

- Review the [System requirements](https://docs.cloud.google.com/spanner-omni/system-requirements) page to ensure your setup meets the requirements.

- If you run the binaries on the vSphere virtualization platform, disable TSC virtualization. To do this, add the `monitor_control.virtual_rdtsc = FALSE` setting to the virtual machine's `.vmx` configuration file.

## Step 1: Create a deployment without TLS encryption

Follow the steps in [Create a Spanner Omni VM deployment without encryption](https://docs.cloud.google.com/spanner-omni/deploy-on-kubernetes) . Verify that your VM deployment without encryption and security features works properly. This page assumes that you have created a regional deployment with three zones.

## Step 2: Generate the certificates

You need to create three sets of certificates:

| Certificate type    | Description                                                                                                        |
|---------------------|--------------------------------------------------------------------------------------------------------------------|
| API certificates    | API certificates help protect the Spanner API server.                                                              |
| Server certificates | Server certificates help protect inter-server communication.                                                       |
| Client certificates | End users or applications use client certificates to establish their identity and trust with Spanner Omni servers. |

A certificate authority (CA) issues these certificates. Spanner Omni provides tools to create a CA and all three types of certificates. Perform the following steps on one of your machines.

You can create these certificates on your workstation using the Spanner Omni CLI and then transfer the certificate files to each Spanner Omni server. For more information, see the [Quickstart using the Spanner Omni CLI](https://docs.cloud.google.com/spanner-omni/cli-quickstart) .

To generate certificates, you must complete the following steps:

- [Create certificate authorities](https://docs.cloud.google.com/spanner-omni/deploy-encryption-vms#create-ca)
- [Generate server certificates](https://docs.cloud.google.com/spanner-omni/deploy-encryption-vms#generate-server-certs)
- [Generate client certificates](https://docs.cloud.google.com/spanner-omni/deploy-encryption-vms#generate-client-certs)

### Create certificate authorities

You must create two separate certificate authorities (CAs) to isolate internal inter-server communication from external client and API communication:

- **Internal server CA ( `ca.crt` )** : issues server certificates ( `server.crt` ) used exclusively for internal mTLS communication between Spanner Omni servers.
- **API and client CA ( `ca-api.crt` )** : issues the API server certificate ( `api.crt` ) and client mTLS certificates ( `client.crt` ). Alternatively, you can use an externally trusted CA for the API and client certificates.
- **Optional: Trace collector CA ( `ca-otlp.crt` )** : verifies the TLS certificate of a remote trace collector. You need this CA only if you export traces to a remote collector.

> **Caution:** Keep the internal server CA ( `ca.crt` ) separate from the API and client CA ( `ca-api.crt` ). Don't sign client certificates with the internal server CA ( `ca.crt` ), because Spanner Omni servers trust certificates signed by `ca.crt` for internal inter-server communication.

1.  Create the internal server CA for inter-server communication:

    ```bash
    spanner certificates create-ca --ca-certificate-directory=certs
    ```

    This command creates the internal server CA certificate ( `certs/ca.crt` ) and writes its private key to `$HOME/.spanner/private-keys/ca.key` .

2.  Create a separate CA for the API and client certificates, and copy its CA certificate to `certs/ca-api.crt` :

    ```bash
    spanner certificates create-ca \
        --ca-certificate-directory=api-certs \
        --ca-private-key-directory=$HOME/.spanner/api-private-keys
    cp api-certs/ca.crt certs/ca-api.crt
    ```

    These commands create the API and client CA certificate ( `api-certs/ca.crt` , copied to `certs/ca-api.crt` ) and write its private key to `$HOME/.spanner/api-private-keys/ca.key` .

3.  Optional: If you export traces to a remote trace collector, create a separate CA for the trace collector, and copy its CA certificate to `certs/ca-otlp.crt` :

    ```bash
    spanner certificates create-ca \
        --ca-certificate-directory=otlp-certs \
        --ca-private-key-directory=$HOME/.spanner/otlp-private-keys
    cp otlp-certs/ca.crt certs/ca-otlp.crt
    ```

    These commands create the trace collector CA certificate ( `otlp-certs/ca.crt` , copied to `certs/ca-otlp.crt` ) and write its private key to `$HOME/.spanner/otlp-private-keys/ca.key` . Servers use `ca-otlp.crt` only to verify the collector. Alternatively, you can use the CA that issued your collector's existing certificate as `ca-otlp.crt` .

    Don't use the internal server CA ( `ca.crt` ) as `ca-otlp.crt` , and don't issue the collector's certificate with it. Servers accept clients that present a certificate issued by `ca.crt` , so a collector with such a certificate could call internal services.

Back up and secure `$HOME/.spanner/private-keys` , `$HOME/.spanner/api-private-keys` , and, if you created a trace collector CA, `$HOME/.spanner/otlp-private-keys` . A user with access to these private keys can sign arbitrary certificates that the deployment trusts.

### Generate server certificates

You generate two types of server certificates:

- [Spanner server certificate](https://docs.cloud.google.com/spanner-omni/deploy-encryption-vms#create-spanner-server-cert) : Encrypts communication between Spanner Omni servers.

- [API certificate](https://docs.cloud.google.com/spanner-omni/deploy-encryption-vms#generate-api-cert) : Encrypts communication from systems interacting with the deployment.

This setup provides more flexible management of these certificates, like a certificate rotation.

#### Create the Spanner server certificate

Spanner Omni servers use server certificates to encrypt communication with each other (inter-server communication).

Create the server certificate:

```bash
SERVER_NAMES=SERVER_LIST
spanner certificates create-server --hostnames=${SERVER_NAMES} --ca-certificate-directory certs --output-directory certs
```

Replace ` SERVER_LIST ` with a comma-separated list of names of Spanner servers or suffixes.

This command creates two files, `server.crt` and `server.key` , in the `certs` directory.

#### Create the API certificate

API certificates encrypt communication from systems interacting with the deployment. Using separate certificates and CAs for the API and inter-server communication lets you isolate trust domains and rotate each type independently.

Create the API certificate using the API CA:

```bash
SERVER_NAMES=LB_DNS
spanner certificates create-server \
    --filename-prefix=api \
    --hostnames=${SERVER_NAMES} \
    --ca-certificate-directory=api-certs \
    --ca-private-key-directory=$HOME/.spanner/api-private-keys \
    --output-directory=certs
```

Replace ` LB_DNS ` with the DNS hostname of the load balancer.

This command creates two more files, `api.crt` and `api.key` , in the `certs` directory. If required, you can use an externally trusted CA for the API certificates.

#### Optional: Create the trace collector certificate

If you created a trace collector CA, create the collector's TLS certificate using the trace collector CA:

```bash
spanner certificates create-server \
    --filename-prefix=collector \
    --hostnames=COLLECTOR_HOST \
    --ca-certificate-directory=otlp-certs \
    --ca-private-key-directory=$HOME/.spanner/otlp-private-keys \
    --output-directory=otlp-certs
```

Replace ` COLLECTOR_HOST ` with the hostname of the collector in the trace exporter endpoint. If the endpoint uses an IP address, specify the IP address; `--hostnames` adds IP addresses to the certificate as IP subject alternative names.

This command creates `collector.crt` and `collector.key` in the `otlp-certs` directory. Use them to enable TLS on the collector, as described in [Export traces over TLS](https://docs.cloud.google.com/spanner-omni/monitoring-overview#export-traces-tls) . Servers don't need these files, so don't copy them to the `certs` directory.

#### Distribute the certificates to all servers

Copy the `certs` directory to all other servers in the deployment to start them with network security features.

```bash
scp -r certs REMOTE_HOST:SPANNER_DIR/certs
```

## Step 3: Generate client certificates

You can use client certificates to authenticate users and applications in Spanner. Client certificates enable mTLS between the client and server.

Sign client certificates with the API and client CA ( `api-certs/ca.crt` , which matches `certs/ca-api.crt` ) and include a username for authorization. Don't sign client certificates with the internal server CA ( `certs/ca.crt` ). This example uses the `admin` user, which is the default user for each database. For more information about users, roles, and authentication options, see [Authentication and authorization in Spanner Omni](https://docs.cloud.google.com/spanner-omni/authentication) .

Create the client certificate:

```bash
USERNAME=admin
spanner certificates create-client $USERNAME \
    --output-directory=clientcerts \
    --ca-certificate-directory=api-certs \
    --ca-private-key-directory=$HOME/.spanner/api-private-keys
```

This command creates `client.crt` and `client.key` files in the `clientcerts` directory. Send these files to any machine that connects to servers of the deployment.

If you plan to use the client certificates with the Java client library, you must generate the certificate key in PKCS#8 format. Use the following command:

```bash
USERNAME=admin
spanner certificates create-client $USERNAME \
    --output-directory=clientcerts \
    --ca-certificate-directory=api-certs \
    --ca-private-key-directory=$HOME/.spanner/api-private-keys \
    --generate-pkcs8-key
```

## Step 4: Generate the wrapper keyset

Spanner Omni uses a Key Encryption Key (KEK) wrapper keyset to encrypt internal keys, such as token encryption and signing keys. Spanner Omni servers read this keyset from `BASE_DIR `` /kms/wrapper_key` .

To generate a new wrapper keyset file using `spanner keys create-keyset` , run the following command:

```bash
spanner keys create-keyset --output-file=kms/wrapper_key
```

By default, `spanner keys create-keyset` generates an `AES256_GCM` key. To generate a different type of key, use the `--key-template` flag with one of the following key type values: `AES256_GCM` , `AES128_GCM` , `AES256_GCM_RAW` , `CHACHA20_POLY1305` , or `XCHACHA20_POLY1305` .

#### Distribute the wrapper keyset to all servers

Copy the `kms` directory into the base directory on all servers in the deployment before starting them:

```bash
scp -r kms REMOTE_HOST:BASE_DIR/kms
```

## Step 5: Start the servers

To start the servers in your deployment, follow these steps:

1.  Confirm that you generated the certificates and wrapper keyset and copied them to all servers in your deployment.
2.  Create a base directory on each server to store data, metadata, and logs. If a server needs to restart, specify the same base directory for continuity.
3.  Start each server using the instructions for your deployment type in the following sections.

### Single server deployment

To start a single-server deployment with encryption, create a password file for the initial `admin` user and start the server with your supported authentication methods and certificates.

1.  Create the password file with permissions set to 600 so that it's readable by only its owner:

    ```bash
    printf '%s' 'PASSWORD' > admin_password.txt
    chmod 600 admin_password.txt
    ```

    The password must meet the following requirements:

    - Between 8 and 32 characters in length.
    - At least one uppercase character.
    - At least one lowercase character.
    - At least one number.
    - At least one special character.

2.  Start the single server with TLS and authentication configured:

    ```bash
    nohup spanner start-single-server \
        --base-dir=BASE_DIR \
        --certificate-directory=${HOME}/.spanner/certs \
        --auth-methods=password,client-certificate \
        --password-protocol=opaque \
        --initial-admin-password-file=admin_password.txt &
    ```

    On initial startup, `spanner start-single-server` sets the supported authentication methods and password protocol, and creates the initial `admin` user with the `roles/spanner.admin` role using the specified password file.

For information about interacting with your deployment, see [Step 8: Interact with the deployment](https://docs.cloud.google.com/spanner-omni/deploy-encryption-vms#interact-deployment) .

### Scale-out deployment

For scale-out deployments, start the server on each machine. The values for `server-address` and `zone` must match the values in the deployment configuration. The network must resolve `server-address` . Servers use `server-address` for internal communication. Run the following to start the root server:

```bash
nohup spanner start \
    --root \
    --server-address=HOST_NAME \
    --zone=ZONE_NAME \
    --base-dir=BASE_DIR \
    --certificate-directory=${HOME}/.spanner/certs &
```

The following command shows an example with specific values:

```bash
nohup spanner start \
    --root \
    --server-address=rootserver1 \
    --zone=us-central-1a \
    --base-dir=./spanbasedir \
    --certificate-directory=${HOME}/.spanner/certs &
```

With the servers now running on each machine, you are ready to create the deployment.

## Step 6: Create a deployment with TLS encryption

To create the deployment, follow these steps:

1.  Create a password file containing the password for the default `admin` user with its permissions set to 600 (readable by only its owner):

    ```bash
    printf '%s' 'PASSWORD' > admin_password.txt
    chmod 600 admin_password.txt
    ```

    The password must meet the following requirements:

    - Between 8 and 32 characters in length.
    - At least one uppercase character.
    - At least one lowercase character.
    - At least one number.
    - At least one special character.

2.  Ensure that `deployment.yaml` includes your selected authentication methods and password protocol:

    ```yaml
    deployment_settings:
      security_settings:
        authentication_methods:
          - AUTHENTICATION_METHOD_PASSWORD
          - AUTHENTICATION_METHOD_CLIENT_CERTIFICATE
        password_authentication_protocol: PASSWORD_AUTHENTICATION_PROTOCOL_OPAQUE
    ```

    You can specify one or more of the following authentication methods:

    - `AUTHENTICATION_METHOD_PASSWORD` : password authentication
    - `AUTHENTICATION_METHOD_CLIENT_CERTIFICATE` : client certificate authentication

    You can specify the following password protocol:

    - `PASSWORD_AUTHENTICATION_PROTOCOL_OPAQUE` : OPAQUE protocol

3.  Run the `spanner deployment create` command from one of the root servers to create the deployment. Specify the base directory with the `--base-dir` flag (using the same ` BASE_DIR ` specified when starting the root server), and provide the administrator password file with the `--admin-password-file` flag:

    ```bash
    spanner deployment create \
        --config-file=deployment.yaml \
        --base-dir=BASE_DIR \
        --admin-password-file=admin_password.txt
    ```

The console for each machine shows messages indicating that the deployment now includes TLS encryption. All servers communicate with each other over an encrypted channel.

## Step 7: (Optional) Configure a load balancer

To manage and distribute client traffic across the servers in your deployment, set up a load balancer. Ensure that the load balancer configuration for the health check uses HTTPS instead of HTTP.

> **Caution:** Configure the load balancer to forward client traffic only to port `15000` (or your configured base port). Don't publish port `15012` on a client-facing load balancer listener or virtual IP address. Restrict host and VPC firewall ingress on port `15012` to the IP ranges for your load balancer's health-check probes, Prometheus servers, and trusted operator hosts.

The following table lists the load balancer configuration details:

| Parameter          | Value                                                                                                           |
|--------------------|-----------------------------------------------------------------------------------------------------------------|
| Protocol           | TCP                                                                                                             |
| Backend IP         | The IP addresses of your servers.                                                                               |
| Port               | `15000` (This is the default port. If you used a different port in the `--server-address` flag, use that port.) |
| Health check URL   | `https:// `` IP_ADDRESS `` :15012/healthz`                                                                      |
| Balancing strategy | roundrobin (distributes requests sequentially across servers)                                                   |

## Step 8: Interact with the deployment

You can interact with your Spanner Omni deployment from any VM using the [Spanner Omni CLI](https://docs.cloud.google.com/spanner-omni/cli-quickstart) .

You must include the following flag with each command to establish an encrypted connection:

- `--ca-certificate-file=certs/ca-api.crt`

If you enabled mTLS for clients, also include the following flag with each command:

- `--client-certificate-directory=clientcerts`

To sign in and interact with your deployment, follow these steps:

1.  <div id="sign-in">

    Sign in to Spanner Omni

    ```bash
    spanner auth login admin \
        --ca-certificate-file=certs/ca-api.crt \
        --deployment-endpoint=ENDPOINT
    ```

    When prompted, enter the password configured in `admin_password.txt` .

    ```bash
    Successfully logged in as "admin"
    ```

    </div>

2.  <div id="create-db">

    Create a database

    ```bash
    spanner --deployment-endpoint=ENDPOINT databases create mydb --ca-certificate-file=certs/ca-api.crt
    ```

    ```bash
    Creating database...done.
    ```

    </div>

3.  <div id="sql-shell">

    Open the SQL Shell

    ```bash
    spanner sql --database=mydb --ca-certificate-file=certs/ca-api.crt
    ```

    ```bash
    Connected.
    spanner>
    ```

    </div>

4.  <div id="add-data">

    Create a table and add data

    ```sql
    spanner> create table names (nameId INT64 NOT NULL, name String(100)) Primary Key (nameId);
    Query OK, 0 rows affected (4.62 sec)

    spanner> insert names (nameId, name) values (1, "Jack");
    Query OK, 1 rows affected (0.18 sec)
    ```

    </div>

5.  <div id="verify-data">

    Verify the data

    List the databases:

    ```bash
    spanner databases list --ca-certificate-file=certs/ca-api.crt
    ```

    ```bash
    NAME  STATE  VERSION_RETENTION_PERIOD  EARLIEST_VERSION_TIME  KMS_KEY_NAME  ENABLE_DROP_PROTECTION
    mydb  READY  1h                        2025-02-07T12:25:30Z                 false
    ```

    Get the data from the table:

    ```bash
    spanner sql --database=mydb --ca-certificate-file=certs/ca-api.crt
    ```

    ```bash
    Connected.
    spanner> show tables;
    +----------------+
    | Tables_in_mydb |
    +----------------+
    | names          |
    +----------------+
    1 rows in set (0.14 sec)

    spanner> select * from names;
    +--------+--------+
    | nameId | name   |
    +--------+--------+
    | 1      | Jack   |
    +--------+--------+
    1 rows in set (18.69 msecs)
    ```

    </div>

## Step 9: (Optional) Scale the deployment

You can add non-root servers to a zone to scale its capacity. To add a non-root server, follow these steps:

1.  Generate a server certificate for the non-root server and copy the certificates to it. For more information, see [Step 2: Generate the certificates](https://docs.cloud.google.com/spanner-omni/deploy-encryption-vms#generate-certificates) .

2.  Copy the wrapper keyset to the non-root server. For more information, see [Step 4: Generate the wrapper keyset](https://docs.cloud.google.com/spanner-omni/deploy-encryption-vms#generate-wrapper-keyset) .

3.  Start the non-root server:

    ```bash
    spanner start \
        --server-address=NON_ROOT_MACHINE \
        --join-servers=ROOT_SERVER1,ROOT_SERVER2,ROOT_SERVER3 \
        --zone=us-central1-a \
        --base-dir=./spandir \
        --certificate-directory=${HOME}/.spanner/certs
    ```

## Next steps

- Use [Client libraries and JDBC drivers](https://docs.cloud.google.com/spanner-omni/jdbc-driver) to connect your application with the deployment.
- [Manage users and roles](https://docs.cloud.google.com/spanner-omni/authentication) .
