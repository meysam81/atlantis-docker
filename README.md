<h1 align="center">Atlantis Docker</h1>

<p align="center">
  <strong>The Atlantis server image with the Terragrunt CLI added. The official Atlantis image has no Terragrunt, so Terragrunt users end up building their own; this is that image, with every tool version pinned in one Dockerfile.</strong>
</p>

<p align="center">
  <a href="https://github.com/meysam81/atlantis-docker/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/meysam81/atlantis-docker/ci.yml?branch=main&label=CI&logo=githubactions&logoColor=white&style=flat-square"></a>
  <a href="https://github.com/meysam81/atlantis-docker/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/meysam81/atlantis-docker?label=release&logo=github&style=flat-square"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/meysam81/atlantis-docker?style=flat-square"></a>
  <a href="https://developer.mend.io/github/meysam81/atlantis-docker"><img alt="Renovate" src="https://img.shields.io/badge/renovate-enabled-1f8b4c?logo=renovatebot&logoColor=white&style=flat-square"></a>
  <br>
  <a href="https://github.com/meysam81/atlantis-docker/pkgs/container/atlantis-docker"><img alt="Distroless base image" src="https://img.shields.io/badge/base-distroless-4285F4?logo=google&logoColor=white&style=flat-square"></a>
  <a href="https://github.com/meysam81/atlantis-docker/pkgs/container/atlantis-docker"><img alt="linux/amd64 and linux/arm64" src="https://img.shields.io/badge/arch-amd64%20%7C%20arm64-2496ED?logo=linux&logoColor=white&style=flat-square"></a>
  <a href="#verify-the-image"><img alt="Release images signed with cosign" src="https://img.shields.io/badge/signed-cosign-5b3cc4?logo=sigstore&logoColor=white&style=flat-square"></a>
</p>

[Atlantis](https://www.runatlantis.io/) runs Terraform from pull requests. Its official image
carries Atlantis and nothing for Terragrunt, so a team that keeps its infrastructure in Terragrunt
has to build an image of its own. This repository builds one: Atlantis plus Terragrunt,
[terragrunt-atlantis-config](https://github.com/transcend-io/terragrunt-atlantis-config) and
OpenTofu, on a distroless base that runs as a non-root user.

## Quick start

Pull a release and ask it what it contains. The image has no shell, so call each binary directly:

```shell
docker pull ghcr.io/meysam81/atlantis-docker:v<version>

docker run --rm ghcr.io/meysam81/atlantis-docker:v<version> atlantis version
docker run --rm ghcr.io/meysam81/atlantis-docker:v<version> terragrunt --version
docker run --rm ghcr.io/meysam81/atlantis-docker:v<version> tofu version
```

Output from `v0.2.8` (the newest release at the time of writing):

```text
atlantis 0.33.0 (commit: 618d5ac) (build date: 2025-02-03T20:21:04Z)
terragrunt version v0.75.10
OpenTofu v1.9.0
on linux_amd64
```

The release tag counts this repository's releases. It is not the Atlantis version: read that from
`atlantis version`. The pinned versions are the `ARG` lines at the top of the
[Dockerfile](Dockerfile), and Renovate is set up to propose bumps to them.

## What is added to Atlantis

| In the image                                                                             | Notes                                                       |
| ---------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| Atlantis                                                                                 | The upstream release binary, started with `atlantis server` |
| [Terragrunt](https://terragrunt.gruntwork.io/)                                           | Calls `tofu`, which it finds on its own                     |
| [OpenTofu](https://opentofu.org/)                                                        | There is no `terraform` binary in the image                 |
| [terragrunt-atlantis-config](https://github.com/transcend-io/terragrunt-atlantis-config) | Generates `atlantis.yaml` from a Terragrunt tree            |
| `git`                                                                                    | Atlantis needs it to clone your repositories                |

Each binary is downloaded from its project's GitHub release and checked against the SHA-256
checksums published with that release. The base is
`gcr.io/distroless/base-nossl-debian12:nonroot`, so the server runs as user `65532`.

## Tags and registries

- `ghcr.io/meysam81/atlantis-docker:v<version>`: a release, for `linux/amd64` and `linux/arm64`,
  signed with cosign.
- `ghcr.io/meysam81/atlantis:latest`: the newest CI build of `main`, not the newest release.

## Configuration

The image starts `atlantis server`, which exits with an error until you give it a VCS user and
token, so there is nothing to run without your own setup. Configure it with Atlantis's flags or
`ATLANTIS_*` environment variables, as in the
[Atlantis documentation](https://www.runatlantis.io/docs/configuring-atlantis.html).

The image has OpenTofu and no `terraform`, and Atlantis defaults to `terraform`: set
`ATLANTIS_DEFAULT_TF_DISTRIBUTION=opentofu` (`--default-tf-distribution=opentofu`) to make it use
`tofu`. Atlantis only runs Terragrunt through a
[custom workflow](https://www.runatlantis.io/docs/custom-workflows.html) that calls it.

## Verify the image

Release images are signed with cosign through GitHub Actions:

```shell
cosign verify ghcr.io/meysam81/atlantis-docker:v<version> \
  --certificate-identity-regexp "https://github\.com/meysam81/.+" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com"
```

## Contributing and license

To build the image or change a tool version, see [CONTRIBUTING.md](CONTRIBUTING.md). Report
vulnerabilities privately, as [SECURITY.md](SECURITY.md) describes. The project is licensed under
the [Apache License, Version 2.0](LICENSE).

---

If this image saved you from building your own, a [star](https://github.com/meysam81/atlantis-docker)
helps other people find it.
