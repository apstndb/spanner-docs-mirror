---
name: documents/docs.cloud.google.com/spanner-omni/download
uri: https://docs.cloud.google.com/spanner-omni/download
title: Download Spanner Omni
description: A downloadable, self-managed version of Spanner.
data_source: docs.cloud.google.com
---

> [Download Spanner Omni](https://docs.cloud.google.com/spanner-omni/download) to try it out at no charge. If you decide you want to use Spanner Omni for production use, [contact Google](https://cloud.google.com/consulting/spanner-omni) to learn about acquiring a license for the [commercial edition](https://docs.cloud.google.com/spanner-omni/editions-overview#commercial-edition) .

This document provides links and instructions to download Spanner Omni components, including container images, Helm charts, and standalone binaries.

## Container images

Artifact Registry hosts Spanner Omni container images at `us-docker.pkg.dev/spanner-omni/images/` .

The following container images are available:

- `spanner-omni` : includes Spanner Omni, the Spanner Omni CLI, and the Spanner Omni console.

- `spanner-omni-server` : includes Spanner Omni and the Spanner Omni CLI.

- `spanner-omni-ui` : includes only the Spanner Omni console.

Specify the exact version tag when pulling a container image.

### Container image versions

The following table lists the available container image versions.

| Version tag | Release date      |
|-------------|-------------------|
| `2026.r5.2` | November 22, 2026 |

Download the `spanner-omni` image for the 2026.r5.2 release:

```bash
docker pull us-docker.pkg.dev/spanner-omni/images/spanner-omni:2026.r5.2
```

## Helm charts

Helm charts for Spanner Omni deployments are hosted in Artifact Registry at `us-docker.pkg.dev/spanner-omni/charts` and are available as open source in the [Spanner Omni GitHub repository](https://github.com/GoogleCloudPlatform/spanner-omni) . These charts support various deployment topologies, from single-server to multi-cluster. For more information, see [Create a Helm chart configuration for Spanner Omni](https://docs.cloud.google.com/spanner-omni/create-helm-configuration) .

Specify the exact version tag when you download a chart.

### Helm chart versions

The following table lists the available Helm chart versions.

| Version tag | Release date      |
|-------------|-------------------|
| `2.0.0`     | November 20, 2026 |

Download the Helm chart for version 2.0.0 from Artifact Registry:

```bash
helm pull oci://us-docker.pkg.dev/spanner-omni/charts/spanner-omni --version 2.0.0
```

Clone the open-source Helm charts from GitHub:

```bash
git clone https://github.com/GoogleCloudPlatform/spanner-omni.git
```

## Standalone binaries

The following Google Cloud bucket contains standalone binaries: `https://storage.googleapis.com/spanner-omni/` .

Each release is in a folder named after the version tag.

### Spanner Omni packages

The following table lists the available Spanner Omni server and component packages.

| Filename                                            | Description                                                                     |
|-----------------------------------------------------|---------------------------------------------------------------------------------|
| `spanner-omni-2026.r5.2-linux-x86_64.tar.gz`        | Spanner Omni server, Spanner Omni CLI, and Spanner Omni console for Linux (x86) |
| `spanner-omni-server-2026.r5.2-linux-x86_64.tar.gz` | Spanner Omni server and Spanner Omni CLI for Linux (x86)                        |
| `spanner-omni-ui-2026.r5.2-linux-x86_64.tar.gz`     | Spanner Omni console for Linux (x86)                                            |

### Spanner Omni CLI binaries

The following table lists the available Spanner Omni CLI binaries.

| Filename                                          | Description                           |
|---------------------------------------------------|---------------------------------------|
| `spanner-omni-cli-2026.r5.2-darwin-arm.tar.gz`    | Spanner Omni CLI, Mac (M1, M2 and M3) |
| `spanner-omni-cli-2026.r5.2-darwin-x86_64.tar.gz` | Spanner Omni CLI for Mac (x86)        |
| `spanner-omni-cli-2026.r5.2-linux-arm.tar.gz`     | Spanner Omni CLI for Linux (ARM)      |
| `spanner-omni-cli-2026.r5.2-linux-x86_64.tar.gz`  | Spanner Omni CLI for Linux (x86)      |

Download the Spanner Omni CLI for Linux (x86):

```bash
# Download CLI for Linux (x86)
curl -O https://storage.googleapis.com/spanner-omni/2026.r5.2/spanner-omni-cli-2026.r5.2-linux-x86_64.tar.gz
```

## Verify downloads

To help protect against tampering and support software supply chain security, Google cryptographically signs Spanner Omni container images, Helm charts, and standalone binaries using Sigstore Cosign. Signed releases also include Supply-chain Levels for Software Artifacts (SLSA) v1.0 build provenance attestations.

### Before you begin

Install the [`cosign` CLI](https://docs.sigstore.dev/cosign/overview/) version 3.0 or later. To inspect JSON provenance payloads, install the [`jq` tool](https://jqlang.github.io/jq/) . To verify standalone binary archives, you also need `curl` and either `sha256sum` on Linux or `awk` and `shasum` on macOS.

> **Note:** Google publishes Spanner Omni container image and Helm chart signatures and attestations in Artifact Registry as Open Container Initiative (OCI) 1.1 referrers using the Sigstore bundle format, `application/vnd.dev.sigstore.bundle.v0.3+json` . Standalone binary verification uses `.sigstore.json` bundles in the same format. Versions of `cosign` earlier than 3.0, such as `cosign` v2.x, query legacy `.sig` and `.att` tags by default and report `no signatures found` .
>
> Spanner Omni container images, Helm charts, and signatures in Artifact Registry are publicly accessible and don't require authenticated Docker credentials. If you encounter an authentication or token error from a configured Docker credential helper, verify that your client environment allows unauthenticated access to `us-docker.pkg.dev` .

### Verify container images

Using `cosign` v3.0 or later ( [prerequisites](https://docs.cloud.google.com/spanner-omni/download#verify-prerequisites) ), verify the cryptographic signature of an image against Google's official release service account identity:

```bash
IMAGE="us-docker.pkg.dev/spanner-omni/images/spanner-omni:2026.r5.2"

cosign verify \
    --certificate-identity="spanner-omni-releaser@spanner-omni.iam.gserviceaccount.com" \
    --certificate-oidc-issuer="https://accounts.google.com" \
    "${IMAGE}"
```

If the signature and Rekor transparency log proofs are valid, the output is similar to the following:

```
Verification for us-docker.pkg.dev/spanner-omni/images/spanner-omni:... --
The following checks were performed on each of these signatures:
  - The cosign claims were validated
  - Existence of the claims in the transparency log was verified offline
  - The code-signing certificate was verified using trusted certificate
    authority certificates
```

#### Pin container images by digest

For production deployments, resolve the image's immutable `@sha256:` digest, verify that digest reference, and pull by digest instead of a mutable tag:

```bash
DIGEST=$(docker buildx imagetools inspect \
    "us-docker.pkg.dev/spanner-omni/images/spanner-omni:2026.r5.2" \
    --format "{{.Manifest.Digest}}")
IMAGE="us-docker.pkg.dev/spanner-omni/images/spanner-omni@${DIGEST}"

cosign verify \
    --certificate-identity="spanner-omni-releaser@spanner-omni.iam.gserviceaccount.com" \
    --certificate-oidc-issuer="https://accounts.google.com" \
    "${IMAGE}"

docker pull "${IMAGE}"
```

When deploying on Kubernetes with Helm, inspect and run `cosign verify` on `spanner-omni-server` (and `spanner-omni-ui` if the console is enabled, which is the default when `global.insecureMode` is `true` ), then pass `--set image.digest= `` SERVER_IMAGE_DIGEST` and `--set console.image.digest= `` CONSOLE_IMAGE_DIGEST` .

#### Verify container image build provenance

Verify the attached SLSA v1.0 provenance attestation ( `predicateType` `"https://slsa.dev/provenance/v1"` , `buildType` `"https://spanner.google.com/release-pipeline@v1"` ) and inspect its JSON payload, replacing the tag with the verified `@sha256:` digest for production:

```bash
IMAGE="us-docker.pkg.dev/spanner-omni/images/spanner-omni:2026.r5.2"

cosign verify-attestation \
    --certificate-identity="spanner-omni-releaser@spanner-omni.iam.gserviceaccount.com" \
    --certificate-oidc-issuer="https://accounts.google.com" \
    --type=slsaprovenance1 \
    "${IMAGE}" | jq -r '.payload' | base64 -d | jq
```

If verification fails, `cosign` writes an error to standard error, prints no payload, and exits with a nonzero status. Enable `set -o pipefail` in shell scripts so pipes propagate nonzero exit codes. On earlier macOS versions, use `base64 -D` instead of `base64 -d` .

### Verify Helm charts

Using `cosign` v3.0 or later ( [prerequisites](https://docs.cloud.google.com/spanner-omni/download#verify-prerequisites) ), verify the cryptographic signature of a Helm chart against Google's official release service account identity:

```bash
CHART="us-docker.pkg.dev/spanner-omni/charts/spanner-omni:2.0.0"

cosign verify \
    --certificate-identity="spanner-omni-releaser@spanner-omni.iam.gserviceaccount.com" \
    --certificate-oidc-issuer="https://accounts.google.com" \
    "${CHART}"
```

#### Pin Helm charts by digest

For production deployments, pull the chart to obtain its immutable `Digest: sha256:...` output, verify that digest reference, and install from the verified local archive:

```bash
helm pull oci://us-docker.pkg.dev/spanner-omni/charts/spanner-omni --version 2.0.0
# Note the "Digest: sha256:..." line printed by helm pull

CHART="us-docker.pkg.dev/spanner-omni/charts/spanner-omni@sha256:CHART_DIGEST"

cosign verify \
    --certificate-identity="spanner-omni-releaser@spanner-omni.iam.gserviceaccount.com" \
    --certificate-oidc-issuer="https://accounts.google.com" \
    "${CHART}"

helm upgrade --install spanner-omni \
    ./spanner-omni-2.0.0.tgz \
    -f HELM_CONFIG_FILE \
    --set image.digest=SERVER_IMAGE_DIGEST
```

Replace the following:

- `CHART_DIGEST` : the SHA-256 hex digest (after `sha256:` ) printed by `helm pull`
- `HELM_CONFIG_FILE` : your Helm configuration values file
- `SERVER_IMAGE_DIGEST` : the verified `spanner-omni-server` image digest including the `sha256:` prefix from `docker buildx imagetools inspect`

If the console is enabled (the default when `global.insecureMode` is `true` ), also verify `spanner-omni-ui` and pass `--set console.image.digest= `` CONSOLE_IMAGE_DIGEST` .

#### Verify Helm chart build provenance

Verify the attached SLSA v1.0 provenance attestation ( `predicateType` `"https://slsa.dev/provenance/v1"` , `buildType` `"https://spanner.google.com/release-pipeline@v1"` ) for the Helm chart and inspect its JSON payload, replacing the tag with the verified `@sha256:` digest for production:

```bash
CHART="us-docker.pkg.dev/spanner-omni/charts/spanner-omni:2.0.0"

cosign verify-attestation \
    --certificate-identity="spanner-omni-releaser@spanner-omni.iam.gserviceaccount.com" \
    --certificate-oidc-issuer="https://accounts.google.com" \
    --type=slsaprovenance1 \
    "${CHART}" | jq -r '.payload' | base64 -d | jq
```

If verification fails, `cosign` writes an error to standard error, prints no payload, and exits with a nonzero status. Enable `set -o pipefail` in shell scripts so pipes propagate nonzero exit codes. On earlier macOS versions, use `base64 -D` instead of `base64 -d` .

### Verify standalone binaries

Signed release folders in the `spanner-omni` Cloud Storage bucket include the following verification files ( [prerequisites](https://docs.cloud.google.com/spanner-omni/download#verify-prerequisites) ):

- `SHA256SUMS` : a checksum manifest containing SHA-256 digests for all packages and CLI archives in that release.
- `SHA256SUMS.sigstore.json` : a self-contained Sigstore verification bundle containing the cryptographic signature of `SHA256SUMS` , the Fulcio X.509 certificate verifying Google's release identity, and the Rekor transparency log inclusion proof.
- `SHA256SUMS.intoto.jsonl` : the unsigned in-toto SLSA v1.0 provenance statement attesting `SHA256SUMS` and all release archives (optional for manual inspection with `jq` ; verification in the following steps uses `SHA256SUMS.intoto.sigstore.json` ).
- `SHA256SUMS.intoto.sigstore.json` : a self-contained Sigstore verification bundle containing the cryptographic signature and transparency log inclusion proof for the SLSA provenance statement.

#### Verify a downloaded archive

To verify a downloaded Spanner Omni archive, follow these steps:

1.  Download your chosen package or CLI archive along with the `SHA256SUMS` manifest, the `SHA256SUMS.sigstore.json` signature bundle, and the `SHA256SUMS.intoto.sigstore.json` provenance bundle:

    ```bash
    # Set the target version
    VERSION="2026.r5.2"

    # Example: Download the CLI archive for Linux (x86)
    curl -O "https://storage.googleapis.com/spanner-omni/${VERSION}/spanner-omni-cli-${VERSION}-linux-x86_64.tar.gz"

    # Download the checksum manifest, signature bundle, and provenance bundle
    curl -O "https://storage.googleapis.com/spanner-omni/${VERSION}/SHA256SUMS"
    curl -O "https://storage.googleapis.com/spanner-omni/${VERSION}/SHA256SUMS.sigstore.json"
    curl -O "https://storage.googleapis.com/spanner-omni/${VERSION}/SHA256SUMS.intoto.sigstore.json"
    ```

2.  Verify the cryptographic signature of `SHA256SUMS` against Google's official release service account identity:

    ```bash
    cosign verify-blob \
        --certificate-identity="spanner-omni-releaser@spanner-omni.iam.gserviceaccount.com" \
        --certificate-oidc-issuer="https://accounts.google.com" \
        --bundle=SHA256SUMS.sigstore.json \
        SHA256SUMS
    ```

    If the signature and transparency log proofs are valid, the output is similar to the following:

    ```
    Verified OK
    ```

3.  Verify the SLSA build provenance attestation for `SHA256SUMS` :

    ```bash
    cosign verify-blob-attestation \
        --certificate-identity="spanner-omni-releaser@spanner-omni.iam.gserviceaccount.com" \
        --certificate-oidc-issuer="https://accounts.google.com" \
        --type=slsaprovenance1 \
        --bundle=SHA256SUMS.intoto.sigstore.json \
        SHA256SUMS
    ```

    If the provenance attestation and transparency log proofs are valid, the output is similar to the following:

    ```
    Verified OK
    ```

4.  From the directory that contains the downloaded archive and `SHA256SUMS` , validate the integrity of your downloaded archive against the verified checksum manifest:

    - On Linux, validate the checksum:

      ```bash
      sha256sum -c SHA256SUMS --ignore-missing
      ```

    - On macOS, validate the checksum:

      ```bash
      awk -v file="ARCHIVE_FILENAME" '$2 == file' \
          SHA256SUMS | shasum -a 256 -c -
      ```

      Replace `ARCHIVE_FILENAME` with the downloaded archive filename, such as `spanner-omni-cli-2026.r5.2-darwin-arm.tar.gz` .

    For the Linux (x86) CLI archive example, the output is similar to the following:

    ```
    spanner-omni-cli-2026.r5.2-linux-x86_64.tar.gz: OK
    ```
