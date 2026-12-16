---
name: documents/docs.cloud.google.com/spanner-omni/deploy-multi-cluster-on-kubernetes
uri: https://docs.cloud.google.com/spanner-omni/deploy-multi-cluster-on-kubernetes
title: Create a multi-cluster deployment for Spanner Omni on Kubernetes
description: Learn how to create a Spanner Omni deployment across multiple Kubernetes clusters.
data_source: docs.cloud.google.com
---

This document describes how to set up a Spanner Omni deployment across multiple Kubernetes clusters. You can deploy Spanner Omni with or without TLS encryption. If you use encryption, then Spanner Omni uses Transport Layer Security (TLS) 1.3 to encrypt and authenticate communication within the deployment and with its clients.

A deployment without TLS encryption has the following security risks:

- Anyone can access the deployment if they can reach its IP address.
- There is no network encryption between the client and the server or between the pods.

Because of these risks, avoid a deployment that's not configured with TLS encryption for production environments.

## Before you begin

To prepare for the deployment, complete these requirements:

- Create multiple Kubernetes clusters in each location for your deployment. Clusters can be zonal if you deploy in only one zone in that cluster. Spanner Omni supports Helm chart configuration for Google Kubernetes Engine (GKE), Amazon Elastic Kubernetes Service (Amazon EKS), and Azure Kubernetes Service (AKS) environments. Other environments might require custom configurations.

- Get access to the container image hosted in Artifact Registry.

- Install and configure the [`kubectl` command-line tool](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/) and [Helm](https://helm.sh/docs/intro/install/) .

- Download and extract the Spanner Omni CLI from the `spanner-omni` Cloud Storage bucket. The `spanner` CLI commands in this document use the relative path `./google/spanner/bin/spanner` , so run them from the directory where you extracted the archive. For more information, see [Spanner Omni CLI binaries](https://docs.cloud.google.com/spanner-omni/download#cli_binaries) .

- If you set up the Kubernetes environment on vSphere virtualization platform machines, disable Time Stamp Counter (TSC) virtualization by adding `monitor_control.virtual_rdtsc = FALSE` to the virtual machine's `.vmx` configuration file. This helps TrueTime work correctly.

- Configure the Kubernetes cluster network so that pods can connect across clusters. Keep internal and status ports isolated from untrusted client networks. With the default `deployment.basePort` of `15000` , configure access for these ports:

  - **Client API ( `15000` TCP)** : Allow traffic from database clients to the `spanner` service.
  - **Internal inter-cluster communication ( `15001` through `15011` and `15013` through `15031` TCP, and `15011` UDP)** : Allow traffic only between the pod CIDR ranges of your Spanner Omni clusters.
  - **Status, health checks, and metrics ( `15012` TCP)** : Allow traffic only from Prometheus scrapers, health-check probes, and trusted operators. Don't expose port `15012` to untrusted client networks.

- Configure the cluster DNS to resolve a pod's hostname, such as `spanner-a-0.pod.spanner-ns-r1` , to its IP address. Spanner Omni requires hostname resolution for TCP connections between pods in different clusters.

## Prepare the Helm chart configuration

Create a Helm configuration. For more information, see [Create a Helm configuration](https://docs.cloud.google.com/spanner-omni/create-helm-configuration) .

The number of root servers per zone must be an odd number between one and nine, inclusive, to ensure quorum for consistency. If the number of servers is an even number, deployments might fail. When configuring your zones, designate servers as root servers. We recommend that you use one for development or testing and three for highly available production zones.

For a multi-cluster deployment, set `deployment.multiCluster` to `true` in your Helm values file. Starting with Helm chart version 3.0.0, also set `networkPolicy.peerCIDRs` on each cluster to the pod CIDR ranges of its remote peer clusters (omitting the local cluster's own CIDR, which `spanner-ingress` already permits using pod selectors):

```yaml
# Required for a multi-cluster deployment setup.
deployment:
  multiCluster: true

# Example for a cluster using 10.10.0.0/16; override per cluster with only the
# remote peer clusters' pod CIDRs.
networkPolicy:
  peerCIDRs:
    - 10.20.0.0/16
    - 10.30.0.0/16
```

Replace `10.20.0.0/16` and `10.30.0.0/16` with the pod CIDR ranges of the remote peer clusters.

### Restrict access to status and internal ports

Starting with Helm chart version 3.0.0, each cluster exposes port `15012` ( `basePort + 12` ) only on a dedicated `ClusterIP` service ( `spanner-debug-console` ) by default, separate from the client-facing `spanner` service ( `15000` ). The chart also installs a default `spanner-ingress` `NetworkPolicy` ( `networkPolicy.enabled: true` ) to help restrict ingress on `spanner` pods.

For multi-cluster deployments, set the following `networkPolicy` values in your Helm values file:

- **`networkPolicy.peerCIDRs` (required when `networkPolicy.enabled` is `true` and `networkPolicy.extraIngress` is empty)** : List only the remote peer clusters' pod CIDR ranges. Don't include the local cluster's own CIDR, because `ipBlock` rules bypass same-cluster pod-selector isolation and allow every local pod to reach `15001` through `15031` TCP (including port `15012` ) and `15011` UDP. Scope `peerCIDRs` to dedicated Spanner Omni pod or subnet CIDRs, or use `networkPolicy.extraIngress` in shared clusters. If `deployment.multiCluster` and `networkPolicy.enabled` are `true` , and both `peerCIDRs` and `extraIngress` are empty, `helm template` , `helm install` , and `helm upgrade` fail validation.
- **`networkPolicy.monitoringCIDRs` (optional)** : If Prometheus scrapes metrics on port `15012` from another cluster, add only that monitoring cluster's pod or scraper CIDRs.
- **`networkPolicy.clientCIDRs` (optional)** : Restrict port `15000` ingress to your application network CIDRs.

Before you upgrade from Helm chart version 2.0.0 or earlier to version 3.0.0 or later, set `networkPolicy.peerCIDRs` or `networkPolicy.extraIngress` (or set `networkPolicy.enabled` to `false` only if you enforce equivalent virtual private cloud (VPC) firewall rules or cloud security groups) so validation succeeds.

> **Caution:** If a cluster doesn't enforce Kubernetes `NetworkPolicy` resources—or if you still run Helm chart version 2.0.0 or earlier—apply equivalent VPC firewall rules or cloud security groups to your nodes and load balancers to restrict access to port `15012` and internal ports.

For the full service and `NetworkPolicy` reference, see [Network and port configuration](https://docs.cloud.google.com/spanner-omni/create-helm-configuration#network-port-configuration) . For customization and verification examples, see [Create a deployment with TLS encryption on Kubernetes](https://docs.cloud.google.com/spanner-omni/deploy-encryption-kubernetes#restrict-network-access) .

## Sample Helm chart configuration for multi-cluster deployment

The following is an example of a Helm chart that's configured for a Spanner Omni multi-cluster deployment. This configuration creates a deployment across three Google Cloud regions: `us-west1` , `us-west2` , and `us-west3` . The deployment is spread over five zones, with each zone representing a replica. The replicas in `us-west1` and `us-west2` are read-write, while the single replica in `us-west3` is a witness replica.

```yaml
# The platform of the deployment
global:
  platform: gke

# This is required for a multi-cluster deployment setup.
deployment:
  multiCluster: true

# Locations and zones where clusters are created for the deployment
locations:
  - name: us-west1
    namespace: spanner-ns-usw1
    zones:
      - name: "us-west1-a"
        shortName: "a"
      - name: "us-west1-b"
        shortName: "b"
  - name: us-west2
    namespace: spanner-ns-usw2
    zones:
      - name: "us-west2-a"
        shortName: "a"
      - name: "us-west2-b"
        shortName: "b"
  - name: us-west3
    namespace: spanner-ns-usw3
    zones:
      - name: "us-west3-a"
        shortName: "a"
        replicaType: WITNESS

# Remaining configuration like storage, resources, isn't included in this sample.
```

> **Note:** To deploy in Amazon EKS or AKS, set `global.platform` to `eks` or `aks` . For a multi-cloud deployment that spans different providers, omit `global.platform` from the shared configuration file and pass `--set global.platform= `` PLATFORM` when you install the Helm chart in each cluster.
>
> Omit `networkPolicy.peerCIDRs` from the shared configuration file and pass each cluster's remote peer pod CIDRs with `--set 'networkPolicy.peerCIDRs={...}'` when you install the Helm chart. In the [Helm chart install command examples](https://docs.cloud.google.com/spanner-omni/deploy-multi-cluster-on-kubernetes#helm-install-examples) , `us-west1` uses `10.10.0.0/16` , `us-west2` uses `10.20.0.0/16` , and `us-west3` uses `10.30.0.0/16` . Add `networkPolicy.monitoringCIDRs` if Prometheus scrapes across clusters.

## Configure `kubectl` to connect with multiple clusters

Before proceeding, create clusters with `kubectl` contexts. For example, in your [Helm configuration](https://docs.cloud.google.com/spanner-omni/create-helm-configuration) YAML file, you can name the contexts based on the location, such as `ctx-usw1` , `ctx-usw2` , and `ctx-usw3` .

## Configure TLS encryption

If you are setting up a deployment without encryption, skip to [Install a Helm chart for each cluster](https://docs.cloud.google.com/spanner-omni/deploy-multi-cluster-on-kubernetes#install-helm-cluster) .

To configure TLS encryption on a multi-cluster deployment, create an internal server certificate authority (CA) and a separate API and client CA, and then generate certificates that cover all clusters. For more information, see [Add TLS encryption to your Kubernetes deployment](https://docs.cloud.google.com/spanner-omni/deploy-encryption-kubernetes) .

### Generate the certificates

To create an internal server CA ( `certs/ca.crt` ) and a separate API and client CA ( `api-certs/ca.crt` , copied to `certs/ca-api.crt` ), follow the steps in [Create certificate authorities](https://docs.cloud.google.com/spanner-omni/deploy-encryption-kubernetes#create-ca) . The linked steps write the API CA private key to `$HOME/.spanner/api-private-keys/ca.key` . The API certificate commands on this page read the key from that directory.

Then generate the server and API certificates. Both certificates must include the hosts from all clusters.

#### Create the Spanner Omni server certificate

The Spanner Omni servers use server certificates to encrypt inter-server communication.

To create the server certificate, run the following commands. In the first command, set the `SERVER_NAMES` variable to a comma-separated list of Spanner Omni server pod fully qualified domain names, or use wildcards as shown in the example.

```bash
SERVER_NAMES=*.pod.spanner-ns-usw1,*.pod.spanner-ns-usw2,*.pod.spanner-ns-usw3
./google/spanner/bin/spanner certificates create-server \
    --hostnames=${SERVER_NAMES} \
    --ca-certificate-directory=certs \
    --output-directory=certs
```

#### Create the API certificate

API certificates encrypt communication from systems interacting with the deployment. Sign the API certificate with the API and client CA ( `api-certs/ca.crt` ), not with the internal server CA ( `certs/ca.crt` ).

To create the API certificate, run the following. Replace ` OMNI_ENDPOINT ` with the service endpoints for each cluster.

```bash
OMNI_ENDPOINT=spanner.spanner-ns-usw1,spanner.spanner-ns-usw2,spanner.spanner-ns-usw3
./google/spanner/bin/spanner certificates create-server \
    --filename-prefix=api \
    --hostnames=${OMNI_ENDPOINT} \
    --ca-certificate-directory=api-certs \
    --ca-private-key-directory=$HOME/.spanner/api-private-keys \
    --output-directory=certs
```

#### Create the trace collector CA and certificate

If you export traces to a remote trace collector, including the Jaeger collector that the Helm chart installs with `monitoring.enabled=true` , create a trace collector CA ( `certs/ca-otlp.crt` ) and a collector certificate ( `otlp-certs/collector.crt` and `otlp-certs/collector.key` ). For more information, see [Create certificate authorities](https://docs.cloud.google.com/spanner-omni/deploy-encryption-kubernetes#create-ca) and [Create the trace collector certificate](https://docs.cloud.google.com/spanner-omni/deploy-encryption-kubernetes#create-collector-cert) . For the Jaeger collector that the Helm chart installs, use `jaeger.monitoring.svc.cluster.local` as the collector hostname.

### Push the certificates to each Kubernetes cluster

For each cluster, create the namespace and a generic secret that contains the certificates.

```bash
# Repeat for each context (for example, ctx-usw1, ctx-usw2, ctx-usw3)
# Replace NAMESPACE with the appropriate namespace for each region

kubectl create namespace <var>NAMESPACE</var> --context <var>CONTEXT</var>
kubectl create secret generic tls-certs \
  --from-file=ca.crt="certs/ca.crt" \
  --from-file=ca-api.crt="certs/ca-api.crt" \
  --from-file=server.crt="certs/server.crt" \
  --from-file=server.key="certs/server.key" \
  --from-file=api.crt="certs/api.crt" \
  --from-file=api.key="certs/api.key" \
  -n <var>NAMESPACE</var> \
  --context <var>CONTEXT</var>
```

If you created a trace collector CA, include `ca-otlp.crt` in the secret instead:

```bash
# Repeat for each context (for example, ctx-usw1, ctx-usw2, ctx-usw3)
# Replace NAMESPACE with the appropriate namespace for each region

kubectl create namespace <var>NAMESPACE</var> --context <var>CONTEXT</var>
kubectl create secret generic tls-certs \
  --from-file=ca.crt="certs/ca.crt" \
  --from-file=ca-api.crt="certs/ca-api.crt" \
  --from-file=ca-otlp.crt="certs/ca-otlp.crt" \
  --from-file=server.crt="certs/server.crt" \
  --from-file=server.key="certs/server.key" \
  --from-file=api.crt="certs/api.crt" \
  --from-file=api.key="certs/api.key" \
  -n <var>NAMESPACE</var> \
  --context <var>CONTEXT</var>
```

### Create the administrator password secret

Starting with Helm chart version 2.0.0, when you create a deployment with TLS encryption, `helm install` fails unless `deployment.adminPasswordSecret` names a Kubernetes secret that contains the initial `admin` user password under the `password` key. For each cluster, create the secret, and set `deployment.adminPasswordSecret` in your Helm configuration file or with `--set deployment.adminPasswordSecret=spanner-admin-password` :

```bash
# Repeat for each context (for example, ctx-usw1, ctx-usw2, ctx-usw3)
# Replace NAMESPACE with the appropriate namespace for each region

kubectl create secret generic spanner-admin-password \
  --from-file=password=admin_password.txt \
  -n <var>NAMESPACE</var> \
  --context <var>CONTEXT</var>
```

For the password requirements and how to create `admin_password.txt` , see [Push the certificates, wrapper keyset, and administrator password to the Kubernetes cluster](https://docs.cloud.google.com/spanner-omni/deploy-encryption-kubernetes#push-certs) .

## Install a Helm chart for each cluster

Create a Helm configuration. For more information, see [Create a Helm configuration](https://docs.cloud.google.com/spanner-omni/create-helm-configuration) .

For a multi-cluster deployment, apply the Helm chart configuration from your Helm configuration file to each Kubernetes cluster. In each command, target a specific location and its namespace to bind it to the Spanner Omni deployment. Apply the configuration to each location in the same order as listed in your Helm configuration file. When you apply the configuration to the final location, the system creates a deployment bootstrap job in that cluster.

Before you install Helm for each cluster, create the monitoring namespace on the cluster where you plan to host the observability stack:

```bash
kubectl create namespace monitoring --context ctx-usw1
```

In a deployment with TLS encryption, also push the trace collector certificate to a TLS secret named `jaeger-tls` in the monitoring namespace of that cluster:

```bash
kubectl create secret tls jaeger-tls -n monitoring --context ctx-usw1 \
  --cert=otlp-certs/collector.crt --key=otlp-certs/collector.key
```

Starting with Helm chart version 2.0.0, in deployments with TLS encryption, the Jaeger collector serves TLS by default, and `helm install` fails if this secret doesn't exist. Only the servers in the cluster where you install the chart with `monitoring.enabled=true` export traces to this Jaeger collector. Servers in the other clusters export traces only if you set `deployment.traceExporterEndpoint` for them. For more information, see [Export traces over TLS](https://docs.cloud.google.com/spanner-omni/monitoring-overview#export-traces-tls) .

### Helm chart install command examples

The following commands install a Helm chart on clusters. In each command, ` PATH_TO_HELM_CONFIG_FILE ` is the path to the Helm chart configuration YAML file that you created for your deployment.

#### Install a chart in `us-west1` with monitoring enabled

```bash
helm upgrade --install spanner-omni oci://us-docker.pkg.dev/spanner-omni/charts/spanner-omni --version 3.0.0 \
  -f PATH_TO_HELM_CONFIG_FILE \
  --namespace spanner-ns-usw1 \
  --set currentLocation=us-west1 \
  --set 'networkPolicy.peerCIDRs={10.20.0.0/16,10.30.0.0/16}' \
  --set monitoring.enabled=true \
  --create-namespace \
  --kube-context ctx-usw1
```

#### Install a chart in `us-west2` without monitoring

```bash
helm upgrade --install spanner-omni oci://us-docker.pkg.dev/spanner-omni/charts/spanner-omni --version 3.0.0 \
  -f  PATH_TO_HELM_CONFIG_FILE \
  --namespace spanner-ns-usw2 \
  --set currentLocation=us-west2 \
  --set 'networkPolicy.peerCIDRs={10.10.0.0/16,10.30.0.0/16}' \
  --create-namespace \
  --kube-context ctx-usw2
```

#### Install a chart in `us-west3` without monitoring

```bash
helm upgrade --install spanner-omni oci://us-docker.pkg.dev/spanner-omni/charts/spanner-omni --version 3.0.0 \
  -f  PATH_TO_HELM_CONFIG_FILE \
  --namespace spanner-ns-usw3 \
  --set currentLocation=us-west3 \
  --set 'networkPolicy.peerCIDRs={10.10.0.0/16,10.20.0.0/16}' \
  --create-namespace \
  --kube-context ctx-usw3
```

### Follow the progress of your deployment

After you apply the Helm chart configuration, a bootstrap job starts in each Kubernetes cluster. After the bootstrap job starts in the last cluster, run the following command to follow the deployment process:

```bash
kubectl logs -n spanner-ns-usw3 -l app.kubernetes.io/component=bootstrap -f
```

If the logs indicate that the deployment can't reach all servers, ensure the DNS service on each [cluster is configured correctly](https://docs.cloud.google.com/spanner-omni/deploy-multi-cluster-on-kubernetes#config-cluster-dns) .

## Configure the cluster DNS service

If you are using an [external DNS](https://github.com/kubernetes-sigs/external-dns) with your Kubernetes cluster and it manages DNS entries for [headless services](https://kubernetes.io/docs/concepts/services-networking/service/#headless-services) , you can skip this step.

Spanner uses the pod hostname for all internal communication. Configure the DNS so that pods can resolve hostnames even when running in different Kubernetes clusters. When you set `deployment.multiCluster: true` , the Helm chart creates a `spanner-dns` load balancer service in each cluster that exposes the `kube-dns` service to the other clusters. The `dns-setup.sh` script then updates the DNS configuration in each cluster to forward lookups for the other clusters' namespaces to those load balancer services. Although `dns-setup.sh` configures `kube-dns` and `CoreDNS` across GKE, Amazon EKS, and AKS, you might need to configure it for your environment.

To configure the cluster DNS service:

1.  If you haven't already, clone the [Spanner Omni GitHub repository](https://github.com/GoogleCloudPlatform/spanner-omni) . The script is at `SpannerOmni/scripts/dns-setup.sh` .

    ```bash
    git clone https://github.com/GoogleCloudPlatform/spanner-omni.git
    ```

2.  Run the `dns-setup.sh` script:

    ```bash
    ./spanner-omni/SpannerOmni/scripts/dns-setup.sh -n CSV_NAME_SPACE_LIST CONTEXTS
    ```

    - Replace ` CSV_NAME_SPACE_LIST ` with a comma-separated list of your namespaces.

    - Replace ` CONTEXTS ` with a list of your contexts.

    The following is an example of using the `dns-setup.sh` script:

    ```bash
    ./spanner-omni/SpannerOmni/scripts/dns-setup.sh -n spanner-ns-usw1,spanner-ns-usw2,spanner-ns-usw3 ctx-usw1 ctx-usw2 ctx-usw3
    ```

After running the script, check the logs from the deployment job. Messages indicate that deployment is progressing, and a `Deployment created successfully` message appears.

## Update the API certificate

If you are setting up deployment without TLS encryption, proceed to [Interact with Spanner Omni](https://docs.cloud.google.com/spanner-omni/deploy-multi-cluster-on-kubernetes#step-4-interact) .

To implement TLS encryption, you must update the API certificate with the external IP addresses or DNS names of the load balancers for each cluster. This ensures that clients can connect to the deployment over secure channels.

1.  Get the service details for each cluster:

    ```bash
    kubectl get service spanner -n spanner-ns-usw1 --context ctx-usw1
    kubectl get service spanner -n spanner-ns-usw2 --context ctx-usw2
    kubectl get service spanner -n spanner-ns-usw3 --context ctx-usw3
    ```

2.  Update the API certificate to include the external IP addresses or DNS names of the load balancers:

    ```bash
    OMNI_ENDPOINT=EXTERNAL_IP_USW1,EXTERNAL_IP_USW2,EXTERNAL_IP_USW3
    ./google/spanner/bin/spanner certificates update \
        --certificate-file=certs/api.crt \
        --certificate-key-file=certs/api.key \
        --hostnames=${OMNI_ENDPOINT} \
        --ca-certificate-directory=api-certs \
        --ca-private-key-directory=$HOME/.spanner/api-private-keys
    ```

    Replace ` EXTERNAL_IP_USW1 ` , ` EXTERNAL_IP_USW2 ` , and ` EXTERNAL_IP_USW3 ` with the external IP addresses or DNS names of the `spanner` load balancer service in each cluster.

3.  Update the secrets in each Kubernetes cluster with the new API certificate:

    ```bash
    # Repeat for each context
    kubectl patch secret tls-certs -n spanner-ns-usw1 --context ctx-usw1 -p "{\"data\":{\"api.crt\":\"$(base64 -w 0 certs/api.crt)\"}}"
    kubectl patch secret tls-certs -n spanner-ns-usw2 --context ctx-usw2 -p "{\"data\":{\"api.crt\":\"$(base64 -w 0 certs/api.crt)\"}}"
    kubectl patch secret tls-certs -n spanner-ns-usw3 --context ctx-usw3 -p "{\"data\":{\"api.crt\":\"$(base64 -w 0 certs/api.crt)\"}}"
    ```

## Interact with Spanner Omni

Each cluster in a multi-cluster setup has one load balancer service. You can use any of the service's external IP addresses to interact with Spanner Omni. For writes and strong reads, use the address that acts as the leader region. For stale read requests, use the nearest region to your application to achieve optimal performance.

1.  Run the following command to get the service address:

    ```bash
    kubectl get service spanner -n spanner-ns-usw1 --context ctx-usw1
    ```

    The `EXTERNAL-IP:PORT` is the ` DEPLOYMENT_ENDPOINT ` for your deployment.

2.  Adjust the certificate flags in the following commands for your deployment. The commands include the `--ca-certificate-file=certs/ca-api.crt` flag, which the Spanner Omni CLI needs to connect to a deployment that uses TLS encryption.

    - If your deployment doesn't use TLS encryption, omit the `--ca-certificate-file` flag.
    - If you enabled mutual TLS (mTLS) for clients, add the `--client-certificate-directory=clientcerts` flag to each command. For more information, see [Generate client certificates](https://docs.cloud.google.com/spanner-omni/deploy-encryption-kubernetes#generate-client-certs) .

3.  If your deployment uses TLS encryption and you don't use client certificates, log in as the `admin` user. Without a login or a client certificate, the deployment rejects the commands in the next step as unauthenticated.

    ```bash
    ./google/spanner/bin/spanner auth login admin \
        --deployment-endpoint=dns:///DEPLOYMENT_ENDPOINT \
        --ca-certificate-file=certs/ca-api.crt
    ```

    When prompted, enter the password from the `admin_password.txt` file that you used to [create the administrator password secret](https://docs.cloud.google.com/spanner-omni/deploy-multi-cluster-on-kubernetes#admin-password-secret) .

4.  Use the Spanner Omni CLI to create a GoogleSQL or PostgreSQL database and interact with it.

    ### GoogleSQL

    To create and interact with a GoogleSQL database, run the following:

    ```bash
    ./google/spanner/bin/spanner databases create DATABASE_NAME \
        --deployment-endpoint=dns:///DEPLOYMENT_ENDPOINT \
        --ca-certificate-file=certs/ca-api.crt
    ./google/spanner/bin/spanner sql --database=DATABASE_NAME \
        --deployment-endpoint=dns:///DEPLOYMENT_ENDPOINT \
        --ca-certificate-file=certs/ca-api.crt
    ```

    Replace ` DATABASE_NAME ` with the name of the database to create.

    ### PostgreSQL

    To create and interact with a PostgreSQL database, run the following:

    ```bash
    ./google/spanner/bin/spanner databases create POSTGRESQL_DATABASE_NAME \
        --database-dialect=POSTGRESQL \
        --deployment-endpoint=dns:///DEPLOYMENT_ENDPOINT \
        --ca-certificate-file=certs/ca-api.crt
    ./google/spanner/bin/spanner sql --database=POSTGRESQL_DATABASE_NAME \
        --deployment-endpoint=dns:///DEPLOYMENT_ENDPOINT \
        --ca-certificate-file=certs/ca-api.crt
    ```

    Replace ` POSTGRESQL_DATABASE_NAME ` with the name of the PostgreSQL database to create.

    You can also interact with a PostgreSQL database by following the instructions in [Connect using PGAdapter](https://docs.cloud.google.com/spanner-omni/pgadapter) to configure PGAdapter and use PostgreSQL tools, such as `psql` , with your PostgreSQL-dialect databases.

## What's next

- Learn how to use [client libraries](https://docs.cloud.google.com/spanner-omni/client-library-overview) and [JDBC drivers](https://docs.cloud.google.com/spanner-omni/jdbc-driver) to connect your application to the deployment.
