---
name: documents/docs.cloud.google.com/spanner-omni/deploy-encryption-kubernetes
uri: https://docs.cloud.google.com/spanner-omni/deploy-encryption-kubernetes
title: Create a deployment with TLS encryption on Kubernetes
description: A downloadable, self-managed version of Spanner.
data_source: docs.cloud.google.com
---

Spanner Omni uses TLS 1.3 to encrypt data that flows between the client and server, and between Spanner Omni servers. Spanner Omni provides mTLS for enhanced security where both parties establish the authenticity of each other before exchanging any data. If you use encryption, then your servers must communicate over mTLS. You can choose whether your client and server also use mTLS.

## Before you begin

Ensure that you meet the following requirements:

- Create a Kubernetes cluster. The configuration supports Google Kubernetes Engine (GKE), Amazon Elastic Kubernetes Service (Amazon EKS), and Azure Kubernetes Service (AKS). You might need to customize the configuration to work in other environments.

- Ensure the Kubernetes cluster can access the Artifact Registry artifact that hosts the Spanner Omni container.

- Install and configure the [`kubectl` command line tool](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/) and [Helm](https://helm.sh/) .

- If you set up the Kubernetes environment on vSphere virtualization platform machines, disable Time Stamp Counter (TSC) virtualization by adding `monitor_control.virtual_rdtsc = FALSE` to the virtual machine's `.vmx` configuration file. This ensures TrueTime works correctly.

- Verify your environment meets [Spanner Omni system requirements](https://docs.cloud.google.com/spanner-omni/system-requirements) .

- Verify that your cluster enforces Kubernetes `NetworkPolicy` resources (for example, using GKE Dataplane V2 or Calico), or configure equivalent virtual private cloud (VPC) firewall rules or cloud security groups. Starting with Helm chart version 3.0.0, the chart installs a default `spanner-ingress` `NetworkPolicy` to help restrict access to status and internal server ports on `spanner` pods. These ports are `15012` TCP, `15001` through `15011` and `15013` through `15031` TCP, and `15011` UDP.

## Step 1: Generate the certificates

You must create three sets of certificates:

- **API certificates** : These help protect the Spanner Omni API server.

- **Server certificates** : These help protect inter-server communication.

- **Client certificates** : End users or applications use these to establish their identity and trust with Spanner Omni servers.

A certificate authority (CA) issues these certificates. Spanner Omni provides tools to create a self-signed CA and all three types of certificates.

Perform the following steps on one of your machines. The steps assume that the namespace is `spanner-ns` . Change this to the namespace that you intend to use in your deployment.

You can create these certificates on your workstation using the Spanner Omni CLI.

### 1. Create certificate authorities

You must create two separate certificate authorities (CAs) to isolate internal inter-server communication from external client and API communication:

- **Internal server CA ( `ca.crt` )** : issues server certificates ( `server.crt` ) used exclusively for internal mTLS communication between Spanner Omni servers.
- **API and client CA ( `ca-api.crt` )** : issues the API server certificate ( `api.crt` ) and client mTLS certificates ( `client.crt` ). Alternatively, you can use an externally trusted CA or your organization's CA for the API and client certificates.
- **Trace collector CA ( `ca-otlp.crt` )** : verifies the TLS certificate of a remote trace collector. You need this CA only if you export traces to a remote collector, including the Jaeger collector that the Helm chart installs with `monitoring.enabled=true` .

> **Caution:** Keep the internal server CA ( `ca.crt` ) separate from the API and client CA ( `ca-api.crt` ). Don't sign client certificates with the internal server CA ( `ca.crt` ), because Spanner Omni servers trust certificates signed by `ca.crt` for internal inter-server communication.

1.  Create the internal server CA for inter-server communication:

    ```bash
    ./google/spanner/bin/spanner certificates create-ca --ca-certificate-directory=certs
    ```

    This command creates the internal server CA certificate ( `certs/ca.crt` ) and writes its private key to `$HOME/.spanner/private-keys/ca.key` .

2.  Create a separate CA for the API and client certificates, and copy its CA certificate to `certs/ca-api.crt` :

    ```bash
    ./google/spanner/bin/spanner certificates create-ca \
        --ca-certificate-directory=api-certs \
        --ca-private-key-directory=$HOME/.spanner/api-private-keys
    cp api-certs/ca.crt certs/ca-api.crt
    ```

    These commands create the API and client CA certificate ( `api-certs/ca.crt` , copied to `certs/ca-api.crt` ) and write its private key to `$HOME/.spanner/api-private-keys/ca.key` .

3.  If you export traces to a remote trace collector, including the Jaeger collector that the Helm chart installs with `monitoring.enabled=true` , create a separate CA for the trace collector, and copy its CA certificate to `certs/ca-otlp.crt` :

    ```bash
    ./google/spanner/bin/spanner certificates create-ca \
        --ca-certificate-directory=otlp-certs \
        --ca-private-key-directory=$HOME/.spanner/otlp-private-keys
    cp otlp-certs/ca.crt certs/ca-otlp.crt
    ```

    These commands create the trace collector CA certificate ( `otlp-certs/ca.crt` , copied to `certs/ca-otlp.crt` ) and write its private key to `$HOME/.spanner/otlp-private-keys/ca.key` . Servers use `ca-otlp.crt` only to verify the collector. Alternatively, you can use the CA that issued your collector's existing certificate as `ca-otlp.crt` .

    Don't use the internal server CA ( `ca.crt` ) as `ca-otlp.crt` , and don't issue the collector's certificate with it. Servers accept clients that present a certificate issued by `ca.crt` , so a collector with such a certificate could call internal services.

Back up and secure `$HOME/.spanner/private-keys` , `$HOME/.spanner/api-private-keys` , and, if you created a trace collector CA, `$HOME/.spanner/otlp-private-keys` . Users with access to these private keys can sign arbitrary certificates that the deployment trusts.

### 2. Generate server certificates

You must generate two types of server certificates:

- **API certificate** : Use this certificate to encrypt communication from systems interacting with the deployment.

- **Spanner server certificate** : Spanner Omni servers use this certificate to encrypt communication with each other.

This configuration provides flexibility in managing these certificates. For example, it lets you use certificate rotation.

#### Create the Spanner server certificate

Create the server certificate:

```bash
# Comma-separate names of the Spanner servers; wildcards are supported.
SERVER_NAMES=*.pod.NAMESPACE
./google/spanner/bin/spanner certificates create-server --hostnames=${SERVER_NAMES} --ca-certificate-directory certs --output-directory certs
```

This command creates `server.crt` and `server.key` in the `certs` directory.

#### Create the API certificate

Create the API certificate using the API CA:

```bash
OMNI_ENDPOINT=spanner.NAMESPACE.svc
./google/spanner/bin/spanner certificates create-server \
    --filename-prefix=api \
    --hostnames=${OMNI_ENDPOINT} \
    --ca-certificate-directory=api-certs \
    --ca-private-key-directory=$HOME/.spanner/api-private-keys \
    --output-directory=certs
```

This command creates `api.crt` and `api.key` in the `certs` directory. If necessary, use an externally trusted CA for the API certificates.

#### Create the trace collector certificate

If you created a trace collector CA, create the collector's TLS certificate using the trace collector CA:

```bash
./google/spanner/bin/spanner certificates create-server \
    --filename-prefix=collector \
    --hostnames=COLLECTOR_HOST \
    --ca-certificate-directory=otlp-certs \
    --ca-private-key-directory=$HOME/.spanner/otlp-private-keys \
    --output-directory=otlp-certs
```

Replace ` COLLECTOR_HOST ` with the hostname of the collector in the trace exporter endpoint. For the Jaeger collector that the Helm chart installs with `monitoring.enabled=true` , use `jaeger.monitoring.svc.cluster.local` . If the endpoint uses an IP address, such as the node IP address of a DaemonSet collector, specify the IP address; `--hostnames` adds IP addresses to the certificate as IP subject alternative names.

This command creates `collector.crt` and `collector.key` in the `otlp-certs` directory. Use them to enable TLS on the collector, as described in [Export traces over TLS](https://docs.cloud.google.com/spanner-omni/monitoring-overview#export-traces-tls) . For the Jaeger collector that the Helm chart installs, push them to the `jaeger-tls` secret in [Step 2](https://docs.cloud.google.com/spanner-omni/deploy-encryption-kubernetes#push-certs) . Servers don't need these files, so don't add them to the `tls-certs` secret.

### 3. Generate client certificates

You can use client certificates to authenticate users and applications. Client certificates enable mTLS between the client and the server. You can skip this step if you don't plan to use mTLS.

Sign client certificates with the API and client CA ( `api-certs/ca.crt` , which matches `certs/ca-api.crt` ) and include a username for authorization. Don't sign client certificates with the internal server CA ( `certs/ca.crt` ). For this example, use the `admin` user, which is the default user for each new database. For more information, see [Authentication and authorization in Spanner Omni](https://docs.cloud.google.com/spanner-omni/authentication) .

Create the client certificate:

```bash
USERNAME=admin
./google/spanner/bin/spanner certificates create-client $USERNAME \
    --output-directory=clientcerts \
    --ca-certificate-directory=api-certs \
    --ca-private-key-directory=$HOME/.spanner/api-private-keys
```

This command creates `client.crt` and `client.key` in the `clientcerts` directory. Send these files to any machine that connects to the deployment.

If you plan to use client certificates with the Java client library, you must generate the certificate key in PKCS#8 format. Use the following command:

```bash
USERNAME=admin
./google/spanner/bin/spanner certificates create-client $USERNAME \
    --output-directory=clientcerts \
    --ca-certificate-directory=api-certs \
    --ca-private-key-directory=$HOME/.spanner/api-private-keys \
    --generate-pkcs8-key
```

### 4. Generate the wrapper keyset

Spanner Omni uses a Key Encryption Key (KEK) wrapper keyset mounted at `/spanner/kms/wrapper_key` in each server pod to encrypt internal keys, such as token encryption and signing keys.

To generate a new wrapper keyset file using `spanner keys create-keyset` , run the following command:

```bash
./google/spanner/bin/spanner keys create-keyset --output-file=kms/wrapper_key
```

By default, `spanner keys create-keyset` generates an `AES256_GCM` key. To generate a different type of key, use the `--key-template` flag with one of the following key type values: `AES256_GCM` , `AES128_GCM` , `AES256_GCM_RAW` , `CHACHA20_POLY1305` , or `XCHACHA20_POLY1305` .

## Step 2: Push the certificates, wrapper keyset, and administrator password to the Kubernetes cluster

Run the following commands to create the namespace and push the certificates, wrapper keyset, and administrator password to your Kubernetes cluster:

1.  Create the namespace:

    ```bash
    kubectl create namespace NAMESPACE
    ```

2.  Push the TLS certificates to a secret:

    ```bash
    kubectl create secret generic tls-certs \
      --from-file=ca.crt="certs/ca.crt" \
      --from-file=ca-api.crt="certs/ca-api.crt" \
      --from-file=server.crt="certs/server.crt" \
      --from-file=server.key="certs/server.key" \
      --from-file=api.crt="certs/api.crt" \
      --from-file=api.key="certs/api.key" \
      -n NAMESPACE
    ```

    If you created a trace collector CA, include `ca-otlp.crt` in the secret instead. Each server pod reads `ca-otlp.crt` from the `tls-certs` secret, which is mounted at `/spanner/tls` :

    ```bash
    kubectl create secret generic tls-certs \
      --from-file=ca.crt="certs/ca.crt" \
      --from-file=ca-api.crt="certs/ca-api.crt" \
      --from-file=ca-otlp.crt="certs/ca-otlp.crt" \
      --from-file=server.crt="certs/server.crt" \
      --from-file=server.key="certs/server.key" \
      --from-file=api.crt="certs/api.crt" \
      --from-file=api.key="certs/api.key" \
      -n NAMESPACE
    ```

3.  If you install the Helm chart with `monitoring.enabled=true` , as in [Step 3](https://docs.cloud.google.com/spanner-omni/deploy-encryption-kubernetes#create-secure-deployment) , push the trace collector certificate to a TLS secret named `jaeger-tls` in the `monitoring` namespace:

    ```bash
    kubectl create namespace monitoring
    kubectl create secret tls jaeger-tls -n monitoring \
      --cert=otlp-certs/collector.crt --key=otlp-certs/collector.key
    ```

    Starting with Helm chart version 2.0.0, in deployments with TLS encryption, the Jaeger collector serves TLS by default, and `helm install` fails if this secret doesn't exist. For more information, see [Export traces over TLS](https://docs.cloud.google.com/spanner-omni/monitoring-overview#export-traces-tls) .

4.  Push the wrapper keyset to a secret ( `wrapper-key` ), which is mounted at `/spanner/kms` in each server pod:

    ```bash
    kubectl create secret generic wrapper-key \
      --from-file=wrapper_key="kms/wrapper_key" \
      -n NAMESPACE
    ```

5.  Create a password file containing the password for the default `admin` user, with restricted permissions (readable only by its owner, permissions 600):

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

6.  Create a secret for the administrator password:

    ```bash
    kubectl create secret generic spanner-admin-password \
      --from-file=password=admin_password.txt \
      -n NAMESPACE
    ```

## Step 3: Create the deployment with TLS encryption

Follow these steps to create your deployment with TLS encryption.

### 1. Prepare the Helm configuration

Refer to [Create a Helm chart configuration](https://docs.cloud.google.com/spanner-omni/create-helm-configuration) and create the deployment configuration for your environment.

To enable TLS and configure the administrator password, set the following values in your Helm chart configuration:

```yaml
# Enables TLS
global:
  insecureMode: false

# Enables client certificate authentication (mTLS)
deployment:
  enableClientCertificateAuthentication: true
  # Name of the secret containing the administrator password
  adminPasswordSecret: spanner-admin-password
```

Starting with Helm chart version 3.0.0, the chart exposes port `15012` only on a `ClusterIP` service by default and installs `spanner-ingress` to help restrict access to status and internal ports on enforcing clusters. To customize `networkPolicy` values before you install the chart, see [Restrict access to status and internal ports](https://docs.cloud.google.com/spanner-omni/deploy-encryption-kubernetes#restrict-network-access) .

### 2. Create the deployment

Run the following command to create the deployment:

```bash
helm upgrade --install spanner-omni oci://us-docker.pkg.dev/spanner-omni/charts/spanner-omni \
  --version VERSION \
  --set global.platform=gke \
  --set global.insecureMode=false \
  --set deployment.enableClientCertificateAuthentication=true \
  --set deployment.adminPasswordSecret=spanner-admin-password \
  --namespace NAMESPACE \
  --set monitoring.enabled=true
```

> **Note:** To deploy in Amazon EKS or AKS, update `global.platform` to `eks` or `aks` . If your cluster isn't in the platform's default region and zones, also override `locations` in your Helm chart configuration. Otherwise, the zonal node selector leaves the pods in the `Pending` state. The default zones are `us-east1-b` , `us-east1-c` , and `us-east1-d` for GKE; `us-east-1a` , `us-east-1c` , and `us-east-1d` for Amazon EKS; and `centralus-1` , `centralus-2` , and `centralus-3` for AKS.

The command triggers a bootstrap job. You can track the progress by watching the logs of this job:

```bash
kubectl logs -n NAMESPACE -l app.kubernetes.io/component=bootstrap -f
```

The output indicates the progress. When complete, you see a message stating "Deployment created successfully".

### 3. Check the status of the pods

Run the following command to verify the pod status:

```bash
kubectl get pods --watch --namespace NAMESPACE
```

All pods are in the `READY` state.

### 4. Update the certificate and deployment with load balancer details

This step is required if you want clients to connect from outside the Kubernetes cluster.

```bash
# Get the service details
kubectl get service spanner -n NAMESPACE

# The EXTERNAL-IP:PORT is the API or deployment endpoint for your deployment.
# Update the API certificate with these details.
OMNI_ENDPOINT=EXTERNAL_IP,spanner.NAMESPACE.svc
./google/spanner/bin/spanner certificates update \
    --certificate-file=certs/api.crt \
    --certificate-key-file=certs/api.key \
    --hostnames=${OMNI_ENDPOINT} \
    --ca-certificate-directory=api-certs \
    --ca-private-key-directory=$HOME/.spanner/api-private-keys

# Update the secrets in Kubernetes
kubectl patch secret tls-certs -n NAMESPACE -p "{\"data\":{\"api.crt\":\"$(base64 -w 0 certs/api.crt)\"}}"
```

## Step 4: Interact with Spanner Omni

You can interact with your Spanner Omni deployment from any VM using the Spanner Omni CLI.

If you enabled mTLS for clients, use the following flags with each command:

- `--client-certificate-directory= `` CLIENT_CERTIFICATE_DIRECTORY`

- `--ca-certificate-file= `` API_CA_CERT_FILE_PATH`

### 1. Log in to Spanner Omni (optional)

Log in to Spanner Omni (this step is optional if you use client certificates):

```bash
./google/spanner/bin/spanner auth login admin \
    --ca-certificate-file=certs/ca-api.crt \
    --deployment-endpoint=DEPLOYMENT_ENDPOINT
```

When prompted, enter the password configured in `admin_password.txt` .

```
Successfully logged in as "admin"
```

### 2. Create a database

Run the following command to create a database:

```bash
./google/spanner/bin/spanner --deployment-endpoint=DEPLOYMENT_ENDPOINT databases create DATABASE_NAME --ca-certificate-file=certs/ca-api.crt --client-certificate-directory=clientcerts
```

### 3. Open the SQL Shell

Run the following command to open the shell:

```bash
./google/spanner/bin/spanner sql --database=DATABASE_NAME --deployment-endpoint=DEPLOYMENT_ENDPOINT --ca-certificate-file=certs/ca-api.crt --client-certificate-directory=clientcerts
```

### 4. Create a table and add data

Run the following SQL commands:

```sql
spanner> CREATE TABLE names (nameId INT64 NOT NULL, name String(100)) PRIMARY KEY (nameId);
Query OK, 0 rows affected (4.62 sec)

spanner> INSERT names (nameId, name) VALUES (1, "Jack");
Query OK, 1 rows affected (0.18 sec)
```

### 5. Verify the deployment

To list the databases, run the following command:

```bash
./google/spanner/bin/spanner databases list --ca-certificate-file=certs/ca-api.crt --client-certificate-directory=clientcerts --deployment-endpoint=DEPLOYMENT_ENDPOINT
```

The output looks similar to the following:

| NAME              | STATE | VERSION_RETENTION_PERIOD | EARLIEST_VERSION_TIME | ENABLE_DROP_PROTECTION |
|-------------------|-------|--------------------------|-----------------------|------------------------|
| ` DATABASE_NAME ` | READY | 1h                       | 2025-02-07T12:25:30Z  | false                  |

To query the data, run the following command:

```bash
./google/spanner/bin/spanner sql --database=DATABASE_NAME --ca-certificate-file=certs/ca-api.crt --client-certificate-directory=clientcerts --deployment-endpoint=DEPLOYMENT_ENDPOINT
```

Run the following SQL commands:

```sql
SHOW TABLES;
SELECT * FROM names;
```

Alternatively, you can follow the instructions in [Using PGAdapter with Spanner Omni](https://docs.cloud.google.com/spanner-omni/pgadapter) to configure PGAdapter and interact using tools like `psql` .

## Step 5: Monitor the deployment

Starting with Helm chart version 3.0.0, if you installed Spanner Omni with `monitoring.enabled=true` , Prometheus discovers scrape targets through the cluster-internal `spanner-debug-console` service on port `15012` and scrapes metrics on port `15012` (or `workers.port + 12` for compute workers). You can use Grafana to visualize these metrics. For more information about restricting port `15012` and customizing `networkPolicy` , see [Restrict access to status and internal ports](https://docs.cloud.google.com/spanner-omni/deploy-encryption-kubernetes#restrict-network-access) .

### 1. Get the service details

Run the following commands to get the service details:

```bash
# Prometheus service details. Default port is 9090.
kubectl get service prometheus-service -n monitoring

# Grafana service details. Default port is 3000.
kubectl get service grafana -n monitoring
```

> **Caution:** In a deployment with TLS encryption, servers export traces to remote collectors, including the Jaeger collector that the Helm chart installs with `monitoring.enabled=true` , only over TLS. To keep receiving traces, follow the steps in [Export traces over TLS](https://docs.cloud.google.com/spanner-omni/monitoring-overview#export-traces-tls) .

## Restrict access to status and internal ports

With the default `deployment.basePort` of `15000` , Spanner Omni server pods listen on the following ports: `15000` TCP for the client gRPC API, `15001` through `15011` and `15013` through `15031` TCP plus `15011` UDP for internal cluster traffic, and `15012` TCP for status, `/healthz` probes, and Prometheus metrics.

Starting with Helm chart version 3.0.0, on clusters that enforce `NetworkPolicy` resources, the chart helps restrict access to status and internal ports on `app.kubernetes.io/component: spanner` pods:

- The client-facing `spanner` service exposes only port `15000` .

- A separate `ClusterIP` service named `spanner-debug-console` exposes port `15012` only on a cluster-internal IP address by default. This service is distinct from the interactive Spanner Omni console ( `spanner-omni-console` , port `15026` ).

- The default `spanner-ingress` `NetworkPolicy` ( `networkPolicy.enabled: true` ) enforces the following ingress rules:

  - Allows port `15000` from all sources unless you set `networkPolicy.clientCIDRs` .
  - Allows ports `15001` through `15031` TCP (which includes port `15012` ) and `15011` UDP from matching component pods and remote peer cluster CIDRs in `networkPolicy.peerCIDRs` .
  - Allows port `15012` TCP from bundled Prometheus and `networkPolicy.monitoringCIDRs` .
  - Appends any `networkPolicy.extraIngress` rules.

  For full service, selector, and `spanner-worker` ( `workers.port + 12` ) details, see [Network and port configuration](https://docs.cloud.google.com/spanner-omni/create-helm-configuration#network-port-configuration) .

To restrict client source CIDRs or allow trusted external Prometheus scrapers and health-check probes, customize the default `NetworkPolicy` rules in your Helm values file:

```yaml
networkPolicy:
  enabled: true
  # Optional: replace with trusted application CIDRs for client port 15000.
  clientCIDRs:
    - 192.0.2.0/24
  # Optional: replace with trusted external Prometheus scraper or external
  # health-check probe CIDRs for port 15012.
  monitoringCIDRs:
    - 198.51.100.0/24
```

Replace the following:

- `192.0.2.0/24` : your trusted client application CIDR ranges for port `15000`
- `198.51.100.0/24` : your trusted external Prometheus scraper or health-check probe CIDR ranges for port `15012`

If you update an existing release, run `helm upgrade` using your updated values file. Keep these details in mind:

- Setting `networkPolicy.clientCIDRs` replaces the allow-all rule on port `15000` with only IP-block rules. Include the pod CIDR of any in-cluster clients (such as the Spanner Omni console, if enabled), or allow them using `networkPolicy.extraIngress` .

- `spanner-debug-console` defaults to `ClusterIP` and omits `spec.externalTrafficPolicy` . If you set `statusService.type` to `NodePort` or `LoadBalancer` , Kubernetes defaults `externalTrafficPolicy` to `Cluster` . Sources in `networkPolicy.monitoringCIDRs` match external CIDRs only when traffic reaches pods without node-level source network address translation (SNAT), such as from directly routable pod IP addresses or an IP-target internal load balancer.

  With `NodePort` or a node-routed `LoadBalancer` , node SNAT can replace the scraper's source IP address with a node IP address, so `monitoringCIDRs` matches only if you include node CIDRs. Because adding node CIDRs permits traffic originating from or translated through SNAT on those nodes, pair this configuration with VPC firewall rules or cloud security groups on port `15012` . Node-local kubelet probes don't require entries in `monitoringCIDRs` .

- To allow an in-cluster Prometheus server outside `monitoring.namespace` using pod and namespace selectors, add a `NetworkPolicyIngressRule` entry to `networkPolicy.extraIngress` .

Verify that `spanner-debug-console` uses type `ClusterIP` and that `spanner-ingress` is present in your namespace:

```bash
kubectl get service spanner spanner-debug-console -n NAMESPACE
kubectl get networkpolicy spanner-ingress -n NAMESPACE
```

Replace ` NAMESPACE ` with the Kubernetes namespace of your Spanner Omni deployment. The output lists `spanner` on port `15000` , `spanner-debug-console` as type `ClusterIP` on port `15012` , and the `spanner-ingress` policy.

To access the diagnostic status endpoints from an operator workstation without exposing `spanner-debug-console` externally, forward port `15012` :

```bash
kubectl port-forward service/spanner-debug-console 15012:15012 \
    -n NAMESPACE
```

Keep the command running and open `https://localhost:15012` (or `http://localhost:15012` when `global.insecureMode` is `true` ) from your workstation. When `global.insecureMode` is `false` , browsers display a TLS hostname warning unless `api.crt` includes `localhost` as a subject alternative name (SAN).

### `NetworkPolicy` enforcement and upgrades

Your cluster enforces Kubernetes `NetworkPolicy` resources only when it uses a supported networking plugin, such as GKE Dataplane V2 or Calico. Otherwise, use VPC firewall rules or cloud security groups to restrict untrusted client access to the status and internal ports listed earlier in this section.

If you run Helm chart version 2.0.0 or earlier, upgrade to version 3.0.0 or later, or apply firewall rules to restrict access to port `15012` . Before you upgrade from version 2.0.0 or earlier, plan for these changes:

- Update Prometheus scrapers, health-check probes, and scripts that connect to port `15012` to target `spanner-debug-console` instead of `spanner` .
- If a custom Prometheus server runs outside `monitoring.namespace` (or doesn't use the `app: prometheus-server` label), configure `networkPolicy.monitoringCIDRs` or `networkPolicy.extraIngress` before you upgrade.
- For multi-cluster deployments ( `deployment.multiCluster: true` ), set `networkPolicy.peerCIDRs` or `networkPolicy.extraIngress` (or set `networkPolicy.enabled` to `false` only if you enforce equivalent VPC firewall rules or cloud security groups) before you upgrade so Helm validation succeeds.

## What's next

- Use [Client libraries and JDBC drivers](https://docs.cloud.google.com/spanner-omni/jdbc-driver) to connect your application with the deployment.
- [Manage users and roles](https://docs.cloud.google.com/spanner-omni/authentication) .
