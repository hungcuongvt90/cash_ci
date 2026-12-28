# cash_ci image builds

`build-proxy-gateway.yml` is the private, workflow-dispatch image builder for
`hungcuongvt90/codex-gateway`. Jenkins selects the Rust or Python runtime and
an image tag, then waits for the workflow to push
`ghcr.io/hungcuongvt90/proxy-gateway-<runtime>:<tag>`.

Configure `SOURCE_REPO_READ_TOKEN` with read access to the private source
repository. The workflow uses the repository `GITHUB_TOKEN` with package-write
permission unless `REGISTRY_USERNAME` and `REGISTRY_PASSWORD` are configured.

## JX6 training verification

The repository owner can dispatch `verify-jx6-training.yml` from `master`.
Supply the full commit ID and select `x64` or `candidate`. A candidate must
be the tip of `ci/training-<first 12 characters of the commit ID>` in the
private source repository. A moved branch fails the pin check.

Choose `training` for the focused cross-stack regressions, `paired` for
deterministic simulation, `full` for the full paired verifier, `workspace`
for Rust tests, or `quality` for formatting, Clippy and rustdoc. Choose
`all` to run every suite. No suite publishes images or contacts a live game.

Use a non-sensitive request ID. Generate an age identity locally with
`age-keygen -pq=false -o reports.key` on age 1.4 and send only the public
recipient from `age-keygen -y reports.key`. Keep the private key outside
the checkout. Reports are encrypted before upload and expire in two days.
After downloading an artifact, check it in a fresh private directory.

```sh
mkdir -m 700 reports
age -d -i /private/path/reports.key report.tar.gz.age | tar -xzf - -C reports
(cd reports && shasum -a 256 -c SHA256SUMS && cat revision exit-code)
```
