# Shared Workflows — Mission Reassessment

## Discovery — December 31, 2026

The current repository largely reproduces configurations and workflows that already exist elsewhere. It lists individual workflows without sufficiently expressing the accumulated operational knowledge of our environment.

This is not the intended value of the repository.

## Mission

Establish a persistent, inspectable and executable workspace that preserves proven configurations and useful compositions of existing capabilities for our engineering environment.

Use disposable execution environments to discover, experiment, diagnose, refine and verify methods before applying them elsewhere.

## What is worth preserving

- Proven environment-specific configurations.
- Interesting compositions of existing GitHub Actions, libraries and tools.
- Experimental methods and their executable sequences.
- Solutions to integration and configuration problems.
- Observable execution boundaries and verification methods.
- Successful methods that can be transferred across agents, conversations and environments.

## What is not worth recreating

- Generic GitHub Actions.
- Standard workflows already maintained elsewhere.
- Existing capabilities that can be consumed directly.
- Generic configurations without a meaningful environment-specific contribution.
- Custom implementations of already available functionality.

## Economic value

Preserve the intelligence invested in solving a problem so subsequent agents do not repeatedly incur the same reasoning and token costs.

A proven workflow allows less expensive models to perform sophisticated engineering work by consuming established operational knowledge rather than rediscovering it.

Experience suggests approximately 95% success when transferring workflow-proven methods to the local environment. This is an experiential estimate, not a formally measured statistic.

## Governing principles

- Discover before creating.
- Consume before recreating.
- Compose before inventing.
- Execute to discover.
- Preserve what works.
- Make failures and interventions observable.
- Transfer verified methods without unnecessary reinvention.

## Disposition

Reassess the existing repository against this mission.

Retain useful environment-specific configurations and meaningful compositions. Reference externally maintained capabilities rather than duplicating them. Preserve executable experiments and their associated evidence where useful.

Do not measure the repository's value by the number of workflows it contains.

Measure its value by the engineering knowledge that does not need to be rediscovered.

## GitHub Actions discovery references

Consult existing capabilities before designing CI, release or production workflows. These are discovery starting points, not approved dependencies or verified drop-in replacements. Inspect upstream maintenance, inputs, permissions, compatibility and actual execution before adoption.

### Collections and discovery
- [GitHub Starter Workflows](https://github.com/actions/starter-workflows)
- [GitHub Reusable Workflows](https://github.com/actions/reusable-workflows)
- [GitHub Marketplace — Actions](https://github.com/marketplace?type=actions)
- [Awesome Actions](https://github.com/sdras/awesome-actions)
- [Useful Actions](https://github.com/GuillaumeFalourd/useful-actions)
- [Bret Fisher GitHub Actions Templates](https://github.com/BretFisher/github-actions-templates)
- [Workflow Templates](https://github.com/Nick2bad4u/workflow-templates)
- [Awesome Pipeline as Code](https://github.com/doeac/awesome-pipeline-as-code)

### Capability starting points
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

### Apply
Identify the desired CI or production outcome; inspect existing successful workflows and upstream collections; discover complete workflows before individual actions; compose only missing capabilities; execute and verify; preserve the proven composition and evidence. Do not duplicate upstream libraries here. Links collected during the December 31 discussion and supplemented with official action repositories; not all links or capabilities have been freshly validated.
