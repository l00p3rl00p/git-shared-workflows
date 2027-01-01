# Mandatory build reuse architecture

Permanent configuration guideline: apply to every build and experiment, whether executed on a desktop, local container, remote host, cloud runner, IDE, GitHub Actions or another CI system. Apply before approving every new or adopted workflow, regardless of origin, language, runner or cloud. A failed item blocks submission until corrected or explicitly justified by the owner.

- Discover existing verified executable/package artifacts before invoking any compiler. Reuse compatible artifacts for input-only experiments; never rebuild merely because a runner or workflow changed.
- Identify builds by source/build-input digest, lockfiles, toolchain version, target OS/architecture, profile, features, flags and native dependencies. Verify artifact provenance and checksum. Never substitute a mismatched artifact.
- Restore persistent dependency and compilation caches before building. Use ecosystem-native incremental builds; do not clean or invalidate caches without a demonstrated reason.
- Share caches across compatible execution environments using an approved persistent backend. For Rust use Cargo's native incremental/fingerprint behavior, Swatinem/rust-cache for Actions persistence and Mozilla sccache for compiler-result reuse. GitHub-hosted cache is repository/ref scoped; cross-repository or external runner reuse requires a shared backend, not an assumed cache hit.
- Build only missing or changed components. Preserve verified binaries separately from disposable caches using existing artifact actions or approved artifact storage. Record build identity, checksums, cache hit/miss, compilation elapsed time and test elapsed time separately.
- Separate build and experiment workflows. Require explicit reviewed submission; do not trigger costly builds on test-data or documentation edits. Use existing reusable actions rather than custom caching implementations.
- Review cache scope, retention, trust and compatibility; never expose secrets or accept untrusted executable artifacts. A cache miss is observable, not a silent excuse to rebuild a known compatible artifact.

References: https://doc.rust-lang.org/cargo/reference/build-cache.html ; https://github.com/Swatinem/rust-cache ; https://github.com/mozilla/sccache ; https://github.com/marketplace/actions/sccache-action ; https://docs.github.com/en/actions/using-workflows/storing-workflow-data-as-artifacts ; https://docs.github.com/en/actions/using-workflows/caching-dependencies-to-speed-up-workflows

## Required review evidence

Before execution, record the existing artifact lookup, compatibility identity, cache backend and scope, restore/save configuration, and reason for any compilation. Check the actual workflow or environment configuration against every item above. Record PASS, FAIL or NOT APPLICABLE with evidence and rationale; unknown is not PASS. After execution, inspect actual cache statistics, artifact publication and build timing. Reuse the review for unchanged configuration. Do not submit a costly build merely to check configuration. GitHub Actions is one implementation of this standard, not its scope.
