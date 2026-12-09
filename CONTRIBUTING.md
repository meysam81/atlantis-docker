# Contributing

## Build the image

```shell
docker build -t atlantis-docker .
docker run --rm atlantis-docker terragrunt --version
```

The build downloads Atlantis, Terragrunt, terragrunt-atlantis-config and OpenTofu for the host
architecture (`amd64` or `arm64`) with `main.sh`, and checks each against the SHA-256 checksums
published with its release. A `*_SHA256_SUM` build argument overrides the published checksum.

## Change a tool version

The versions are the `ATLANTIS_VERSION`, `TG_VERSION`, `TAC_VERSION` and `TOFU_VERSION` arguments
at the top of the `Dockerfile`. Each has a `# renovate: github=<owner>/<repo>` comment above it,
which is how Renovate finds it. Edit the argument, rebuild, and run the version commands from the
README.

## Commits

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/); the
`commitlint` hook in `.pre-commit-config.yaml` checks them, and release-please builds the changelog
and the next version from them. Install the hooks with
`pre-commit install --hook-type pre-commit --hook-type commit-msg`.

Open an issue or a pull request on [GitHub](https://github.com/meysam81/atlantis-docker).
