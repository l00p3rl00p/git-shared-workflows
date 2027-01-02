# Cold-start workflow adoption — human or agent

Start here with no prior conversation, local memory, or knowledge of this repository. The objective is a working configuration on the first reviewed execution, not a newly invented workflow.

## Input contract
Obtain the target repository/environment, intended operation, owner acceptance checklist, authorized execution boundary and existing artifact/run identifiers. Discover missing facts from the target repository, manifests, lockfiles, existing workflows and run history before asking the owner. Do not infer credentials, architecture or acceptance criteria.

## Execute
1. Read [WORKFLOW-PLAN.md](WORKFLOW-PLAN.md), [BUILD-REUSE-CHECKLIST.md](BUILD-REUSE-CHECKLIST.md), and the applicable catalog entries in [README.md](README.md). For Rust read [RUST-BRANCH-PROMOTION.md](RUST-BRANCH-PROMOTION.md).
2. Inspect the target's actual environment, source, existing workflow and successful runs. Discover upstream official actions and inspect their input contracts. Select existing capabilities; compose configuration, not replacement implementations.
3. Apply DFSS (Define, Measure, Analyze, Design, Verify) for new configurations: define the outcome and acceptance gates; measure the baseline and inputs; analyze existing capabilities and gaps; design the smallest composition; verify configuration, permissions, artifact identity, dependencies, paths, triggers, and every applicable gate before submitting.
4. For existing defects apply DMAIC (Define, Measure, Analyze, Improve, Control): capture actual vs expected output at each boundary; trace backward to the first failing transformation; repair only that boundary; rerun the same inputs; retain the passing evidence and regression check. Do not treat a green job as product acceptance.
5. Locate an existing compatible executable before building. Use the proven cross-run artifact mechanism below. If no compatible artifact exists, build once using approved caches, publish identity and checksums, then promote. Do not silently rebuild a failed promotion.
6. Run the smallest reviewed experiment on an isolated branch or authorized environment. Observe actual job steps and outputs. Keep independent product and equipment checks separate. Deliver inspectable output artifacts, not just status. If a gate fails, repeat DMAIC at that gate.
7. Preserve exact configuration, upstream versions, inputs, run links, output evidence, limitations and reuse instructions here. Mark untested configurations as candidates.

## Proven GitHub Actions composition: reuse an executable across runs
Evidence: [producer run 53192906035](https://github.com/l00p3rl00p/barely-passable-ai-stuff/actions/runs/53192906035), [consumer run 53193718585](https://github.com/l00p3rl00p/barely-passable-ai-stuff/actions/runs/53193718585), [consumer configuration](https://github.com/l00p3rl00p/barely-passable-ai-stuff/blob/306552ecafb0449e6f15e38dcc5f9356eb7a80e6/.github/workflows/rc3-writer-reference.yml). Observed: artifact download and restore succeeded, checksum verified, compilation skipped, three reference inputs processed. This proves the equipment mechanism, not KP correctness or cross-repository compatibility.

Producer: archive executable files with tar (preserve modes), record build-key.txt and source-tree.txt, generate SHA256SUMS over archive and manifests, upload together using actions/upload-artifact@v4. Consumer: use actions/download-artifact@v4 with github-token, explicit trusted run-id, artifact name and destination. Compare expected build identity to manifest, run sha256sum -c SHA256SUMS, then extract into the expected workspace. Run existing tests. Fail closed on mismatch; never fall back to compilation in a promotion-only job. Use actions: read and contents: read permissions. For another repository supply authorized token and repository input. Inspect upstream action documentation before adoption.

The demonstrated RC3 key includes Rust subtree, rustc -vV, cargo -V and uname -sm; this is not proof of complete input closure. Extend identity to all applicable build inputs per the checklist before claiming broader compatibility. Producer IDs are evidence, not universal defaults. Artifacts expire; preserve approved long-lived artifacts where required.

## Cold-start instruction to copy
Read this file and its linked operating plan and checklists. Inspect my target repository and its existing execution history. Configure existing capabilities to satisfy my acceptance criteria. Use DFSS for configuration and DMAIC for defects. Reuse verified artifacts before compiling. Validate the actual configuration before the first run, execute it, inspect actual boundary outputs, repair failures, and preserve the working configuration and evidence. Do not create custom implementations without demonstrating a gap and obtaining approval. Do not report completion without observable acceptance evidence.

First-run success is the design objective, not a guarantee for an unknown environment. A cold agent must verify its own target inputs and permissions.
