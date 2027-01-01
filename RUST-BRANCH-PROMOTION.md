# Rust CI: build once, promote across branches

Development branches change source; factory branches inspect or exercise a reviewed candidate; package/release branches consume the verified build. Branch identity is not build identity. Do not rebuild on branch promotion.

1. Apply BUILD-REUSE-CHECKLIST.md. Identify the complete build input closure (source tree, manifests, lockfiles, build scripts, external inputs, native dependencies, toolchain, target, features, profile, flags and runner ABI).
2. Build only on a cache miss or changed build identity. Preserve executable/package files, source-tree.txt, SHA256SUMS and full build environment identity in an immutable Actions artifact. Use Cargo, rust-cache and sccache.
3. Record producing run ID, artifact name, source tree and build identity. Pass these explicitly to downstream branches. Use actions/download-artifact with github-token and run-id for cross-run downloads. Verify source tree, checksums, provenance and full compatibility before executing. Never silently rebuild on a missing or mismatched promotion artifact.
4. Source-only checks do not need a compiler. Runtime checks consume the promoted artifact. Package the same verified executable for the same target; a different target requires its own cached build.
5. Promote reviewed commits manually; no automatic expensive runs on development pushes. Retain evidence and invalidate only affected gates.

Reusable workflow: .github/workflows/rust-promote-build.yml. It verifies source subtree and checksum and republishes the artifact for downstream jobs. Consumer must additionally check complete build identity and target compatibility; do not treat subtree equality alone as sufficient. Use a trusted producing run. Cross-repository artifact access requires explicit authorized credentials. Shared sccache backend is optional for cross-machine compiler cache reuse but mandatory where compatible environments are expected to share compilation results.

Review before submission: artifact lookup, identity closure, cache scope, producer provenance, checksums, executable permissions, target compatibility, manual gate, evidence retention. Runtime validation pending.
