<div align="center">
  <h1>terraform-google-docker</h1>
  <p>Terraform Google Docker image with the Google Cloud CLI and TFLint Google ruleset, for development and CI/CD.</p>
  <p>
    <!-- CI -->
    <a href="https://github.com/hansohn/terraform-google-docker/actions/workflows/docker.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/hansohn/terraform-google-docker/docker.yml?branch=main&label=CI&style=for-the-badge"></a>
    <!-- Tag -->
    <a href="https://github.com/hansohn/terraform-google-docker/tags"><img alt="Tag" src="https://img.shields.io/github/v/tag/hansohn/terraform-google-docker?sort=semver&style=for-the-badge"></a>
    <!-- Docker Pulls -->
    <a href="https://hub.docker.com/r/hansohn/terraform-google"><img alt="Docker Pulls" src="https://img.shields.io/docker/pulls/hansohn/terraform-google.svg?style=for-the-badge"></a>
    <!-- Docker Image Size -->
    <a href="https://hub.docker.com/r/hansohn/terraform-google"><img alt="Image Size" src="https://img.shields.io/docker/image-size/hansohn/terraform-google/latest.svg?style=for-the-badge"></a>
    <!-- License -->
    <a href="https://github.com/hansohn/terraform-google-docker/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/github/license/hansohn/terraform-google-docker?style=for-the-badge"></a>
  </p>
  <p>
    <a href="#quick-start">Quick Start</a> •
    <a href="#usage">Usage</a> •
    <a href="#development">Development</a> •
    <a href="#contributing">Contributing</a>
  </p>
</div>

## Overview

A Terraform Google Docker image that extends the [`hansohn/terraform`](https://hub.docker.com/r/hansohn/terraform)
image with Google-specific tooling: the Google Cloud CLI and the Google ruleset for TFLint. Tool versions are
pinned in the Dockerfile and kept current through dependency-update PRs. The image is rebuilt and published to
Docker Hub weekly to pick up base-image security patches.

## Highlights

Built on [hansohn/terraform](https://hub.docker.com/r/hansohn/terraform), which provides:

- **[terraform](https://github.com/hashicorp/terraform)** // Safely and predictably create, change and improve infrastructure
- **[terragrunt](https://github.com/gruntwork-io/terragrunt)** // A thin wrapper for Terraform with extra tools for working with multiple modules
- **[terraform-docs](https://github.com/terraform-docs/terraform-docs)** // Generate documentation from Terraform modules in various output formats
- **[tflint](https://github.com/terraform-linters/tflint)** // A pluggable Terraform linter
- **[trivy](https://github.com/aquasecurity/trivy)** // Security scanner for your Terraform code

Added by this image:

- **[gcloud](https://cloud.google.com/sdk/docs/install-sdk)** // The Google Cloud CLI
- **[tflint-ruleset-google](https://github.com/terraform-linters/tflint-ruleset-google)** // Google ruleset plugin for TFLint, pre-installed (no `tflint --init` required)
- **Multi-platform** // `linux/amd64` and `linux/arm64`, with provenance attestations and an SBOM

## Prerequisites

- Docker 20.10 or later
- Docker Buildx with BuildKit (required for multi-platform builds and the
  build cache mounts the Dockerfile relies on)
- For `make lint` only: [yamllint](https://yamllint.readthedocs.io/),
  [actionlint](https://github.com/rhysd/actionlint) and [zizmor](https://docs.zizmor.sh/)

## Quick Start

```bash
# Pull and run the latest version
docker pull hansohn/terraform-google:latest
docker run -it --rm hansohn/terraform-google:latest terraform version

# Run with your Terraform code mounted
docker run -it --rm -v $(pwd):/workspace -w /workspace hansohn/terraform-google:latest terraform plan
```

## Usage

Run a shell in the latest published image:

```bash
docker run -it --rm hansohn/terraform-google:latest /bin/bash
```

### Tags

Docker images are tagged based on the pinned version of Terraform they include
(inherited from the base image). A single Terraform version is published at a
time (the version pinned in the Dockerfile), and it receives the full set of
tags below:

```
# tag formats (for a pinned Terraform version of e.g. 1.15.7)
hansohn/terraform-google:latest        the currently published release
hansohn/terraform-google:1             the 1.x.x line
hansohn/terraform-google:1.15          the 1.15.x line
hansohn/terraform-google:1.15.7        the exact version
```

For reproducibility, pin by digest (`hansohn/terraform-google@sha256:...`); every image
ships provenance attestations and an SBOM bound to that digest.

### Platform Support

This image supports multiple platforms:

- `linux/amd64` (x86_64)
- `linux/arm64` (ARM64/Apple Silicon)

Docker will automatically pull the correct architecture for your system.

### Examples

#### Initialize Terraform

```bash
docker run -it --rm -v $(pwd):/workspace -w /workspace \
  hansohn/terraform-google:latest terraform init
```

#### Run the Google Cloud CLI

```bash
docker run -it --rm -v $HOME/.config/gcloud:/root/.config/gcloud \
  hansohn/terraform-google:latest gcloud auth list
```

#### Run Linter with the Google Ruleset

```bash
docker run -it --rm -v $(pwd):/src -w /src \
  hansohn/terraform-google:latest tflint
```

#### Generate Documentation

```bash
docker run -it --rm -v $(pwd):/docs -w /docs \
  hansohn/terraform-google:latest terraform-docs markdown . > README.md
```

#### Run Security Scan

```bash
docker run -it --rm -v $(pwd):/src -w /src \
  hansohn/terraform-google:latest trivy config .
```

## Configuration

Utility versions are pinned in the [Dockerfile](Dockerfile) and kept current
through automated dependency-update PRs. For a local build you can override any
of them on the command line to target a specific version:

- TERRAFORM_VERSION (selects the base `hansohn/terraform` image tag)
- TFLINT_GOOGLE_VERSION
- GCLOUD_CLI_VERSION

```bash
# build against a specific Google Cloud CLI version
GCLOUD_CLI_VERSION=579.0.0 make docker/build
```

> **Note:** Builds require BuildKit (the default in modern Docker). The Dockerfile
> uses BuildKit cache mounts, so `DOCKER_BUILDKIT=0` is not supported.

## Development

```bash
make         # hadolint, build and run the local image (same as make dev)
make lint    # run yamllint, actionlint and zizmor
make help    # list targets
```

```bash
Available targets:

  clean                               Clean everything
  dev                                 Initialize development environment
  docker/build                        Docker build image
  docker/check                        Check if Docker daemon is running
  docker/clean                        Docker clean build images
  docker/lint                         Lint Dockerfile
  docker/push                         Docker push image
  docker/run                          Docker run image
  help                                Help screen
  help/all                            Display help for all targets
  help/short                          This help short screen
  lint                                Run all linters
  lint/actions                        Lint and audit GitHub Actions workflows
  lint/yaml                           Lint YAML files
```

> **Tip:** Add a `## Help text` comment above a target to list it in `make help`.

### Build & Refresh Schedule

Images are automatically:

- **Built and linted** on every push, including `main` (multi-platform, without publishing)
- **Published** when a version tag is pushed
- **Refreshed** every Monday at 09:17 UTC, rebuilding `main` so merged dependency updates and base-image security patches reach Docker Hub. This is two hours after the `hansohn/terraform` base image refreshes, so this image picks it up the same morning

Pushes to `main` are built for verification but not published. Merged
dependency updates ship on the next weekly refresh, or immediately if you cut
a release tag.

## Security

To report a vulnerability, see the [Security Policy](https://github.com/hansohn/.github/blob/HEAD/SECURITY.md).
Do not open a public issue.

- Images include provenance attestations and an SBOM (Software Bill of Materials)
- The Google Cloud CLI archive and the TFLint Google ruleset are checksum-verified at build time
- Published images are scanned for vulnerabilities with Trivy

## Related Images

This image is one of a family of infrastructure-tooling images built from
the same Makefile, workflow and Renovate pattern. `terraform-docker` and
`cloudformation-docker` each build directly from Debian; the four
cloud-specific Terraform images layer on top of `hansohn/terraform`.

| Provider | Repo | Image |
| :------: | ---- | ----- |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/terraform/terraform-original.svg" alt="Terraform" width="20" height="20"> | [terraform-docker](https://github.com/hansohn/terraform-docker) | [`hansohn/terraform`](https://hub.docker.com/r/hansohn/terraform) |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/amazonwebservices/amazonwebservices-plain.svg" alt="AWS" width="20" height="20"> | [terraform-aws-docker](https://github.com/hansohn/terraform-aws-docker) | [`hansohn/terraform-aws`](https://hub.docker.com/r/hansohn/terraform-aws) |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/azure/azure-original.svg" alt="Azure" width="20" height="20"> | [terraform-azure-docker](https://github.com/hansohn/terraform-azure-docker) | [`hansohn/terraform-azure`](https://hub.docker.com/r/hansohn/terraform-azure) |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/digitalocean/digitalocean-original.svg" alt="DigitalOcean" width="20" height="20"> | [terraform-digitalocean-docker](https://github.com/hansohn/terraform-digitalocean-docker) | [`hansohn/terraform-digitalocean`](https://hub.docker.com/r/hansohn/terraform-digitalocean) |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/googlecloud/googlecloud-original.svg" alt="Google Cloud" width="20" height="20"> | [terraform-google-docker](https://github.com/hansohn/terraform-google-docker) | [`hansohn/terraform-google`](https://hub.docker.com/r/hansohn/terraform-google) |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/amazonwebservices/amazonwebservices-plain.svg" alt="AWS" width="20" height="20"> | [cloudformation-docker](https://github.com/hansohn/cloudformation-docker) | [`hansohn/cloudformation`](https://hub.docker.com/r/hansohn/cloudformation) |

## Contributing

Contributions are welcome. See the [Contributing Guide](.github/CONTRIBUTING.md)
for the full workflow. Use Conventional Commit PR titles, which CI checks.

- Report bugs via [Bug Reports](https://github.com/hansohn/terraform-google-docker/issues/new?template=bug-report.yml)
- Request features via [Feature Requests](https://github.com/hansohn/terraform-google-docker/issues/new?template=feature-request.yml)
- Ask for help via [Support Requests](https://github.com/hansohn/terraform-google-docker/issues/new?template=support-request.yml)
- Follow the [Code of Conduct](https://github.com/hansohn/.github/blob/HEAD/CODE_OF_CONDUCT.md)

## License

Apache-2.0. See [LICENSE](LICENSE).
