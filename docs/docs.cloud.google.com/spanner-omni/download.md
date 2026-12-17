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
| `2026.r6.2` | December 14, 2026 |

Download the `spanner-omni` image for the 2026.r6.2 release:

```bash
docker pull us-docker.pkg.dev/spanner-omni/images/spanner-omni:2026.r6.2
```

## Helm charts

Helm charts for Spanner Omni deployments are hosted in Artifact Registry at `us-docker.pkg.dev/spanner-omni/charts` and are available as open source in the [Spanner Omni GitHub repository](https://github.com/GoogleCloudPlatform/spanner-omni) . These charts support various deployment topologies, from single-server to multi-cluster. For more information, see [Create a Helm chart configuration for Spanner Omni](https://docs.cloud.google.com/spanner-omni/create-helm-configuration) .

Specify the exact version tag when you download a chart.

### Helm chart versions

The following table lists the available Helm chart versions.

| Version tag | Release date      |
|-------------|-------------------|
| `3.0.0`     | December 14, 2026 |

Download the Helm chart for version 3.0.0 from Artifact Registry:

```bash
helm pull oci://us-docker.pkg.dev/spanner-omni/charts/spanner-omni --version 3.0.0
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
| `spanner-omni-2026.r6.2-linux-x86_64.tar.gz`        | Spanner Omni server, Spanner Omni CLI, and Spanner Omni console for Linux (x86) |
| `spanner-omni-server-2026.r6.2-linux-x86_64.tar.gz` | Spanner Omni server and Spanner Omni CLI for Linux (x86)                        |
| `spanner-omni-ui-2026.r6.2-linux-x86_64.tar.gz`     | Spanner Omni console for Linux (x86)                                            |

### Spanner Omni CLI binaries

The following table lists the available Spanner Omni CLI binaries.

| Filename                                          | Description                           |
|---------------------------------------------------|---------------------------------------|
| `spanner-omni-cli-2026.r6.2-darwin-arm.tar.gz`    | Spanner Omni CLI, Mac (M1, M2 and M3) |
| `spanner-omni-cli-2026.r6.2-darwin-x86_64.tar.gz` | Spanner Omni CLI for Mac (x86)        |
| `spanner-omni-cli-2026.r6.2-linux-arm.tar.gz`     | Spanner Omni CLI for Linux (ARM)      |
| `spanner-omni-cli-2026.r6.2-linux-x86_64.tar.gz`  | Spanner Omni CLI for Linux (x86)      |

Download the Spanner Omni CLI for Linux (x86):

```bash
# Download CLI for Linux (x86)
curl -O https://storage.googleapis.com/spanner-omni/2026.r6.2/spanner-omni-cli-2026.r6.2-linux-x86_64.tar.gz
```

## Verify downloads

To help protect against tampering and support software supply chain security, Google cryptographically signs Spanner Omni container images, Helm charts, and standalone binaries using Sigstore Cosign, and includes Supply-chain Levels for Software Artifacts (SLSA) v1.0 build provenance attestations. Container images and standalone binaries also include a software bill of materials (SBOM), delivered as an attestation for container images and as a `.spdx.json` file for standalone binaries.

Artifact signatures, SLSA provenance attestations, and SBOMs are available starting in Spanner Omni patch release `2026.r4-lts.4` (for the `2026.r4-lts` release line) and release `2026.r6.2` (they aren't available in `2026.r5` releases).

### Before you begin

Install the [`cosign` CLI](https://docs.sigstore.dev/cosign/overview/) version 3.0 or later. To inspect JSON provenance or SBOM payloads, install the [`jq` tool](https://jqlang.github.io/jq/) . To verify standalone binary archives, you also need `curl` and either `sha256sum` on Linux or `awk` and `shasum` on macOS.

> **Note:** In Artifact Registry, Google publishes signatures and SLSA provenance attestations for Spanner Omni container images and Helm charts, and SBOM attestations for container images. These artifacts are Open Container Initiative (OCI) 1.1 referrers in the Sigstore bundle format, `application/vnd.dev.sigstore.bundle.v0.3+json` . Standalone binary verification uses `.sigstore.json` bundles in the same format. Versions of `cosign` earlier than 3.0, such as `cosign` v2.x, query legacy `.sig` and `.att` tags by default and report `no signatures found` .
>
> Spanner Omni container images, Helm charts, and signatures in Artifact Registry are publicly accessible and don't require authenticated Docker credentials. If you encounter an authentication or token error from a configured Docker credential helper, verify that your client environment allows unauthenticated access to `us-docker.pkg.dev` .

If any `cosign` verification command fails, `cosign` writes an error to standard error, prints no payload, and exits with a nonzero status. In shell scripts, enable `set -o pipefail` so pipes propagate nonzero exit codes. On earlier macOS versions, use `base64 -D` instead of `base64 -d` .

### Verify container images

Using `cosign` v3.0 or later ( [prerequisites](https://docs.cloud.google.com/spanner-omni/download#verify-prerequisites) ), verify the cryptographic signature of an image against Google's official release service account identity:

```bash
IMAGE="us-docker.pkg.dev/spanner-omni/images/spanner-omni:2026.r6.2"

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
    "us-docker.pkg.dev/spanner-omni/images/spanner-omni:2026.r6.2" \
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
IMAGE="us-docker.pkg.dev/spanner-omni/images/spanner-omni:2026.r6.2"

cosign verify-attestation \
    --certificate-identity="spanner-omni-releaser@spanner-omni.iam.gserviceaccount.com" \
    --certificate-oidc-issuer="https://accounts.google.com" \
    --type=slsaprovenance1 \
    "${IMAGE}" | jq -r '.payload' | base64 -d | jq
```

#### Verify container image SBOM

Google generates and attaches an SBOM in Software Package Data Exchange (SPDX) 2.3 JSON format as an in-toto attestation (a signed statement that binds the SBOM to the image digest) to all release container images. For multi-architecture images, each platform manifest has its own SBOM attestation, and the top-level index attestation covers `linux/amd64` when the image includes that platform.

Verify the SBOM attestation and extract the SPDX 2.3 JSON document for compliance audits or vulnerability scanners (for production, replace the tag with a verified `@sha256:` digest):

```bash
IMAGE="us-docker.pkg.dev/spanner-omni/images/spanner-omni:2026.r6.2"

SBOM_JSON=$(set -o pipefail; cosign verify-attestation \
    --certificate-identity="spanner-omni-releaser@spanner-omni.iam.gserviceaccount.com" \
    --certificate-oidc-issuer="https://accounts.google.com" \
    --type=spdxjson \
    "${IMAGE}" | jq -r '.payload' | base64 -d | jq '.predicate') && \
    printf '%s\n' "${SBOM_JSON}" > spanner-omni-sbom.spdx.json
```

If verification succeeds, `cosign` prints its verification summary to standard error and the command writes the SPDX document to `spanner-omni-sbom.spdx.json` in the current directory. To check the document, run `jq '.packages | length' spanner-omni-sbom.spdx.json` , which prints the number of cataloged packages. The release pipeline rejects SBOMs with zero packages, so the value is greater than `0` .

Optional: To audit another architecture such as `linux/arm64` , resolve that platform's manifest digest and set `IMAGE` to `us-docker.pkg.dev/spanner-omni/images/spanner-omni@ `` DIGEST` before you run the extraction command:

```bash
docker buildx imagetools inspect \
    "us-docker.pkg.dev/spanner-omni/images/spanner-omni:2026.r6.2" \
    --format '{{json .Manifest}}' \
    | jq -r '.manifests[] |
      select(.platform.os=="linux" and .platform.architecture=="arm64") |
      .digest'
```

### Verify Helm charts

Using `cosign` v3.0 or later ( [prerequisites](https://docs.cloud.google.com/spanner-omni/download#verify-prerequisites) ), verify the cryptographic signature of a Helm chart against Google's official release service account identity:

```bash
CHART="us-docker.pkg.dev/spanner-omni/charts/spanner-omni:3.0.0"

cosign verify \
    --certificate-identity="spanner-omni-releaser@spanner-omni.iam.gserviceaccount.com" \
    --certificate-oidc-issuer="https://accounts.google.com" \
    "${CHART}"
```

#### Pin Helm charts by digest

For production deployments, pull the chart to obtain its immutable `Digest: sha256:...` output, verify that digest reference, and install from the verified local archive:

```bash
helm pull oci://us-docker.pkg.dev/spanner-omni/charts/spanner-omni --version 3.0.0
# Note the "Digest: sha256:..." line printed by helm pull

CHART="us-docker.pkg.dev/spanner-omni/charts/spanner-omni@sha256:CHART_DIGEST"

cosign verify \
    --certificate-identity="spanner-omni-releaser@spanner-omni.iam.gserviceaccount.com" \
    --certificate-oidc-issuer="https://accounts.google.com" \
    "${CHART}"

helm upgrade --install spanner-omni \
    ./spanner-omni-3.0.0.tgz \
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
CHART="us-docker.pkg.dev/spanner-omni/charts/spanner-omni:3.0.0"

cosign verify-attestation \
    --certificate-identity="spanner-omni-releaser@spanner-omni.iam.gserviceaccount.com" \
    --certificate-oidc-issuer="https://accounts.google.com" \
    --type=slsaprovenance1 \
    "${CHART}" | jq -r '.payload' | base64 -d | jq
```

### Verify standalone binaries

Signed release folders in the `spanner-omni` Cloud Storage bucket include the following verification files ( [prerequisites](https://docs.cloud.google.com/spanner-omni/download#verify-prerequisites) ):

- `SHA256SUMS` : a checksum manifest containing SHA-256 digests for all packages, CLI archives, and `.spdx.json` SBOM files in that release.
- `SHA256SUMS.sigstore.json` : a self-contained Sigstore verification bundle containing the cryptographic signature of `SHA256SUMS` , the Fulcio X.509 certificate verifying Google's release identity, and the Rekor transparency log inclusion proof.
- `SHA256SUMS.intoto.jsonl` : the unsigned in-toto SLSA v1.0 provenance statement attesting `SHA256SUMS` , all release archives, and their `.spdx.json` SBOM files (optional for manual inspection with `jq` ; verification in the following steps uses `SHA256SUMS.intoto.sigstore.json` ).
- `SHA256SUMS.intoto.sigstore.json` : a self-contained Sigstore verification bundle containing the cryptographic signature and transparency log inclusion proof for the SLSA provenance statement.
- `ARCHIVE_FILENAME `` .spdx.json` : an SPDX 2.3 JSON SBOM for each standalone package and CLI archive, where `ARCHIVE_FILENAME` is the archive filename (for example, `spanner-omni-cli-2026.r6.2-linux-x86_64.tar.gz.spdx.json` ).

#### Verify a downloaded archive

To verify a downloaded Spanner Omni archive, follow these steps:

1.  Download your chosen package or CLI archive, its `.spdx.json` SBOM, and the three `SHA256SUMS` files (manifest, signature bundle, and provenance bundle):

    ```bash
    # Set the target version
    VERSION="2026.r6.2"

    # Example: Download the CLI archive for Linux (x86) and its SBOM
    curl -O "https://storage.googleapis.com/spanner-omni/${VERSION}/spanner-omni-cli-${VERSION}-linux-x86_64.tar.gz"
    curl -O "https://storage.googleapis.com/spanner-omni/${VERSION}/spanner-omni-cli-${VERSION}-linux-x86_64.tar.gz.spdx.json"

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

4.  From the directory that contains the downloaded archive, SBOM, and `SHA256SUMS` , validate the integrity of your downloaded files against the verified checksum manifest:

    - On Linux, validate the checksum:

      ```bash
      sha256sum -c SHA256SUMS --ignore-missing
      ```

    - On macOS, validate the checksum:

      ```bash
      awk -v file="ARCHIVE_FILENAME" \
          '$2 == file || $2 == file ".spdx.json"' SHA256SUMS \
          | shasum -a 256 -c -
      ```

      Replace `ARCHIVE_FILENAME` with the downloaded archive filename, such as `spanner-omni-cli-2026.r6.2-darwin-arm.tar.gz` . If you didn't download the `.spdx.json` SBOM file, omit `|| $2 == file ".spdx.json"` from the `awk` filter.

    For the Linux (x86) CLI archive and SBOM example, the output is similar to the following:

    ```
    spanner-omni-cli-2026.r6.2-linux-x86_64.tar.gz: OK
    spanner-omni-cli-2026.r6.2-linux-x86_64.tar.gz.spdx.json: OK
    ```
