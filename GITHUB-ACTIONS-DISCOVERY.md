# GitHub Actions discovery references

Consult existing capabilities before designing CI, release or production workflows. These are discovery starting points, not approved dependencies or verified drop-in replacements. Inspect upstream maintenance, inputs, permissions, compatibility and actual execution before adoption.

## Collections and discovery
- [GitHub Starter Workflows](https://github.com/actions/starter-workflows)
- [GitHub Reusable Workflows](https://github.com/actions/reusable-workflows)
- [GitHub Marketplace — Actions](https://github.com/marketplace?type=actions)
- [Awesome Actions](https://github.com/sdras/awesome-actions)
- [Useful Actions](https://github.com/GuillaumeFalourd/useful-actions)
- [Bret Fisher GitHub Actions Templates](https://github.com/BretFisher/github-actions-templates)
- [Workflow Templates](https://github.com/Nick2bad4u/workflow-templates)
- [Awesome Pipeline as Code](https://github.com/doeac/awesome-pipeline-as-code)

## Capability starting points
- Source checkout: https://github.com/actions/checkout
- Runtime setup: https://github.com/actions/setup-node and https://github.com/actions/setup-python
- Artifacts: https://github.com/actions/upload-artifact and https://github.com/actions/download-artifact
- Caching: https://github.com/actions/cache and https://github.com/Swatinem/rust-cache
- Rust toolchain: https://github.com/dtolnay/rust-toolchain
- Rust testing: https://github.com/nextest-rs/nextest
- Rust binary packaging: https://github.com/taiki-e/upload-rust-binary-action
- Multi-language lint: https://github.com/super-linter/super-linter
- Ruff: https://github.com/astral-sh/ruff-action
- Secrets: https://github.com/gitleaks/gitleaks-action
- Dependency review: https://github.com/actions/dependency-review-action
- Benchmarking: https://github.com/benchmark-action/github-action-benchmark
- Docker build and publish: https://github.com/docker/build-push-action
- Docker Buildx: https://github.com/docker/setup-buildx-action

## Apply
Identify the desired CI or production outcome; inspect existing successful workflows and upstream collections; discover complete workflows before individual actions; compose only missing capabilities; execute and verify; preserve the proven composition and evidence. Do not duplicate upstream libraries here. Links collected during the December 31 discussion and supplemented with official action repositories; not all links or capabilities have been freshly validated.
