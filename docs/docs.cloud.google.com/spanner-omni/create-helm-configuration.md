---
name: documents/docs.cloud.google.com/spanner-omni/create-helm-configuration
uri: https://docs.cloud.google.com/spanner-omni/create-helm-configuration
title: Create a Helm chart configuration for Spanner Omni
description: Configure Helm for Spanner Omni deployments on Kubernetes, including network and port settings and platform-specific defaults.
data_source: docs.cloud.google.com
---

This document explains how to create a Helm configuration for Spanner Omni on Kubernetes.

## Overview

You configure Helm charts for Spanner Omni deployments on Kubernetes. Review the available configuration options to customize your deployment. The Helm template includes a `global.platform` property, which sets default values for key settings like `StorageClass` and service annotations based on your chosen platform.

Understand how the Helm chart applies platform-specific default values for Google Kubernetes Engine (GKE), Amazon Elastic Kubernetes Service (Amazon EKS), and Azure Kubernetes Service (AKS). These defaults cover configurations such as storage classes, data locations, and service annotations. Customize these settings to align with your specific deployment requirements for each platform.

## Before you begin

If you haven't done so already, install [Helm](https://helm.sh/) .

## Prepare a Helm chart configuration

To create a Helm chart configuration, do the following:

1.  Use the `helm show values` command to review the configuration options available for creating a deployment:

    ```bash
    helm show values oci://us-docker.pkg.dev/spanner-omni/charts/spanner-omni --version 3.0.0
    ```

    The documentation for creating a deployment uses the `--set` flag to specify various options. You can also specify these options in a YAML file and use the `-f` flag in the `helm` command. For ease of deployment, the Helm template includes the `global.platform` property, which determines the default values for the `StorageClass` , service annotations, and other settings based on the platform.

2.  The following table summarizes the platform-specific default values for GKE, Amazon EKS, and AKS:

| Property               | Default                                                                                                                                                                                                                     | Platform                                                                                                                                |                                                                                                                                                                                                                                                                                          |                                                                                                                                                                                                         |
|------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| GKE                    | Amazon EKS                                                                                                                                                                                                                  | AKS                                                                                                                                     |                                                                                                                                                                                                                                                                                          |                                                                                                                                                                                                         |
| `createStorageClasses` | `false`                                                                                                                                                                                                                     | `false`                                                                                                                                 | `true`                                                                                                                                                                                                                                                                                   | `true`                                                                                                                                                                                                  |
| `storageClasses`       | `- name: my_sc` `provisioner: kubernetes.io/no-provisioner` `volumeBindingMode: WaitForFirstConsumer`                                                                                                                       | `- name: hyperdisk-balanced-rwo` `provisioner: pd.csi.storage.gke.io` `parameters:` `type: hyperdisk-balanced`                          | `- name: aws-gp3` `provisioner: ebs.csi.aws.com` `parameters:` `type: gp3` `- name: aws-standard` `provisioner: ebs.csi.aws.com` `parameters:` `type: standard`                                                                                                                          | `- name: azure-premium-lrs` `provisioner: disk.csi.azure.com` `parameters:` `skuName: Premium_LRS` `- name: azure-standard-lrs` `provisioner: disk.csi.azure.com` `parameters:` `skuName: Standard_LRS` |
| `locations`            | `- name: us` `namespace: ""` `zones:` `- name: "us-a"` `shortName: "a"` `replicas: 1` `rootServers: 1` `singleServer: true` `replicaType: "READ_WRITE"` `- name: "us-b"` `shortName: "b"` `- name: "us-c"` `shortName: "c"` | `- name: us-east1` `zones:` `- name: us-east1-b` `shortName: a` `- name: us-east1-c` `shortName: b` `- name: us-east1-d` `shortName: c` | `- name: us-east-1` `zones:` `- name: us-east-1a` `shortName: a` `- name: us-east-1c` `shortName: b` `- name: us-east-1d` `shortName: c`                                                                                                                                                 | `- name: centralus` `zones:` `- name: centralus-1` `shortName: "a"` `- name: centralus-2` `shortName: "b"` `- name: centralus-3` `shortName: "c"`                                                       |
| `dataStorageClass`     | `<default>`                                                                                                                                                                                                                 | `premium-rwo`                                                                                                                           | `aws-gp3`                                                                                                                                                                                                                                                                                | `azure-premium-lrs`                                                                                                                                                                                     |
| `logsStorageClass`     | `<default>`                                                                                                                                                                                                                 | `standard-rwo`                                                                                                                          | `aws-standard`                                                                                                                                                                                                                                                                           | `azure-standard-lrs`                                                                                                                                                                                    |
| `serviceAnnotations`   | `{}`                                                                                                                                                                                                                        | `networking.gke.io/load-balancer-type: "Internal"` `networking.gke.io/internal-load-balancer-allow-global-access: "true"`               | `service.beta.kubernetes.io/aws-load-balancer-internal: "true"` `service.beta.kubernetes.io/aws-load-balancer-type: "nlb"` `service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: "ip"` `service.beta.kubernetes.io/aws-load-balancer-cross-zone-load-balancing-enabled: "true"` | `service.beta.kubernetes.io/azure-load-balancer-internal: "true"` `service.beta.kubernetes.io/azure-load-balancer-sku: "Standard"`                                                                      |

When you work with these platform-specific defaults, keep the following in mind:

- When `createStorageClasses` is `true` , the Helm chart creates the cluster-scoped `StorageClass` objects listed in `storageClasses` . On Amazon EKS and AKS, creating these objects requires permission to create cluster-scoped `StorageClass` objects. To install a second release in a cluster that already has these storage classes, pass the `--set createStorageClasses=false` flag.

- To override any of these properties, pass them at the top level—for example, `--set dataStorageClass= `` STORAGE_CLASS` . Don't nest them under `defaults` , even though `helm show values` lists them under the `defaults` key.

- When the `monitoring.enabled` property is `true` , the monitoring subchart applies its own platform default for the `monitoring.defaultStorageClass` property: `premium-rwo` on GKE, `aws-gp3` on Amazon EKS, and `azure-premium-lrs` on AKS. This value doesn't follow a top-level `dataStorageClass` override. If you override `dataStorageClass` —for example, alongside the `--set createStorageClasses=false` flag—also pass the `--set monitoring.defaultStorageClass= `` STORAGE_CLASS` flag.

The number of root servers per zone must be an odd number between one and nine, inclusive, to ensure quorum for consistency. If the number of servers is an even number, deployments might fail. When configuring your zones, designate servers as root servers. We recommend that you use one for development or testing and three for highly available production zones.

## Network and port configuration

By default, `deployment.basePort` is `15000` . Starting with Helm chart version 3.0.0, two dedicated Kubernetes services ( `spanner` and `spanner-debug-console` ) separate client traffic from status and metrics endpoints. A headless `pod` service handles internal communication, and the chart installs a default ingress `NetworkPolicy` . The chart configures the following ports and ingress policy:

- **Client API ( `basePort` , default `15000` TCP)** : The client-facing `spanner` service exposes only this port.

- **Status, health checks, and metrics ( `basePort + 12` , default `15012` TCP)** : A separate `spanner-debug-console` service exposes `/healthz` , Prometheus endpoints ( `/metrics` , `/metrics/targets` , and `/metrics/targets/workers` ), and diagnostic status endpoints using `statusService.type: ClusterIP` by default. This service is distinct from the interactive Spanner Omni console ( `spanner-omni-console` , default port `basePort + 26` , or `15026` ), which connects to `spanner` on `basePort` . If you enable the bundled Prometheus subchart ( `monitoring.enabled: true` ), keep the default `deployment.basePort` of `15000` , because bundled Prometheus service discovery targets port `15012` .

  Configure `spanner-debug-console` using `statusService.type` ( `ClusterIP` , `NodePort` , or `LoadBalancer` ), `statusService.nodePort` (default `null` ), and `statusService.annotations` . The service omits `spec.externalTrafficPolicy` , so Kubernetes defaults to `Cluster` when you set `statusService.type` to `NodePort` or `LoadBalancer` . If you choose `LoadBalancer` , add internal load balancer annotations, because `spanner-debug-console` doesn't inherit platform `serviceAnnotations` . Helm template validation checks only that `statusService.annotations` isn't empty. Confirm that your annotations configure an internal load balancer for your provider.

- **Internal inter-server traffic ( `basePort + 1` through `basePort + 11` and `basePort + 13` through `basePort + 31` TCP, and `basePort + 11` UDP)** : These ports carry internal traffic between Spanner Omni pods and jobs.

- **Default `NetworkPolicy` ( `networkPolicy.enabled: true` )** : The chart installs a `spanner-ingress` `NetworkPolicy` to help control ingress to `app.kubernetes.io/component: spanner` pods:

  - Allows client traffic on `basePort` TCP from any source by default, or only from `networkPolicy.clientCIDRs` when you set it.
  - Allows traffic on the contiguous range `basePort + 1` through `basePort + 31` TCP (which includes `basePort + 12` ) and `basePort + 11` UDP from matching Spanner Omni component pods and `networkPolicy.peerCIDRs` . Matching component pods are `spanner` , `spanner-worker` , `bootstrap` , and `prepare-upgrade` in the release namespace and same-cluster peer location namespaces ( `locations[].namespace` ). List only remote peer cluster pod or subnet CIDRs in `networkPolicy.peerCIDRs` (omit the local cluster's own CIDR), and scope those CIDRs to dedicated Spanner Omni networks.
  - Allows traffic on `basePort + 12` TCP from Prometheus ( `app: prometheus-server` in `monitoring.namespace` , default `monitoring` ) and `networkPolicy.monitoringCIDRs` .
  - Appends any custom Kubernetes `NetworkPolicyIngressRule` entries from `networkPolicy.extraIngress` . Use `extraIngress` to allow traffic by using pod and namespace selectors, such as for an in-cluster Prometheus server outside `monitoring.namespace` .
  - Requires `networkPolicy.peerCIDRs` or `networkPolicy.extraIngress` when `deployment.multiCluster` and `networkPolicy.enabled` are `true` . Otherwise, `helm template` , `helm install` , and `helm upgrade` fail validation.

  If you enable compute workers, isolate `app.kubernetes.io/component: spanner-worker` pods using a separate `NetworkPolicy` or firewall rule. Worker pods also expose status and metrics on `workers.port + 12` (default `15012` ) alongside internal worker ports ( `+9` , `+14` , and `+27` ). Allow ingress from matching component pods and, if monitoring is enabled, from Prometheus on `workers.port + 12` .

> **Caution:** Verify that your cluster's networking plugin enforces Kubernetes `NetworkPolicy` resources. Otherwise, apply equivalent virtual private cloud (VPC) firewall rules or cloud security groups. If you run Helm chart version 2.0.0 or earlier, upgrade to version 3.0.0 or later, or apply firewall rules to restrict access to port `15012` .

For customization, verification, and upgrade procedures, see [Restrict access to status and internal ports](https://docs.cloud.google.com/spanner-omni/deploy-encryption-kubernetes#restrict-network-access) .

## What's next

- Learn how to use a Helm chart to [create a multi-cluster deployment on Kubernetes for Spanner Omni](https://docs.cloud.google.com/spanner-omni/deploy-multi-cluster-on-kubernetes) .

- Learn how to use a Helm chart to [create a deployment on Kubernetes for Spanner Omni](https://docs.cloud.google.com/spanner-omni/deploy-on-kubernetes) .
