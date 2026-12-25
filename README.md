# cash_ci image builds

`build-proxy-gateway.yml` is the private, workflow-dispatch image builder for
`hungcuongvt90/codex-gateway`. Jenkins selects the Rust or Python runtime and
an image tag, then waits for the workflow to push
`ghcr.io/hungcuongvt90/proxy-gateway-<runtime>:<tag>`.

Configure `SOURCE_REPO_READ_TOKEN` with read access to the private source
repository. The workflow uses the repository `GITHUB_TOKEN` with package-write
permission unless `REGISTRY_USERNAME` and `REGISTRY_PASSWORD` are configured.
