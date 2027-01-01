# Shared workflow plan

## Purpose
Preserve proven, environment-specific configurations and compositions of existing capabilities, not duplicate upstream implementations. Applies to desktop, cloud, containers, CI and other execution environments.

## Operating method
1. Discover existing official, upstream and community workflows and actions. Inspect their actual steps and capabilities.
2. Select capabilities against the owner-defined architectural checklist, independent of implementation.
3. Configure and compose. Adopt whole workflows, remove unnecessary steps, insert required existing actions, or combine portions of multiple workflows. Preserve dependencies, ordering, permissions and provenance. Configuration is the default; custom implementation requires demonstrated unmet capability and owner approval.
4. Check every applicable checklist item before submission. Record evidence, gaps and justified exceptions. Unknown is not pass.
5. Execute the smallest meaningful reviewed run. Observe actual behavior, retain evidence and reuse existing verified artifacts. Do not repeatedly submit speculative changes.
6. Preserve the proven configuration, upstream references, modifications, checklist results and execution evidence for future adoption.

The checklist is the owner's contract. Discovery, selection and reuse are the implementer's responsibility. A workflow is not sacred: prune, extend or combine it to meet the contract rather than recreate its capabilities.

## Architectural checklists and configurations
- [Mandatory build reuse checklist](BUILD-REUSE-CHECKLIST.md): applies to every build environment.
- [Rust branch promotion standard](RUST-BRANCH-PROMOTION.md): build once, promote compatible verified artifacts across development, factory, packaging and release branches.
- [Rust cache-first configuration](workflows/rust-cache-first.yml): candidate configuration, runtime verification pending.
- [Rust artifact promotion](.github/workflows/rust-promote-build.yml): candidate composition, runtime verification pending.

## Admission rule
Distinguish candidate configurations from proven configurations. Do not label a candidate proven until execution evidence supports it. Preserve only useful configurations and evidence; link upstream generic workflows rather than copying them without purpose.


## Universal execution boundary verification

Make every execution stage, transformation and output branch independently observable, trackable and verifiable. Capture actual boundary inputs and outputs; compare against expected results using existing hash, byte comparison, diff, schema validation or other appropriate verification capabilities. Verify unchanged information remains unchanged and transformed information matches its expected transformation. On failure, move backward boundary by boundary until the last passing boundary is identified; isolate the defect between that boundary and the first failing boundary. Preserve evidence for each boundary and each parallel branch. Do not equate end-to-end success with transformation correctness. This is architecture- and domain-independent; tracing means observable evidence, not mandatory new instrumentation. Compose existing tools and Actions rather than inventing verification machinery.
