# Code tools

Installed at session start by `scripts/session-setup.sh`. Use them before editing:
- **ast** (Python stdlib) and **ast-grep**: find code by structure, not plain text.
- **networkx** and **tree-sitter**: graphs and syntax trees for dependency or structure questions.
- **pyright**, **vtsls**, **rust-analyzer**: definitions, references, types.
- After a change, run the matching check: `ruff`, `ty`, `tsc`, `cargo clippy`, `shellcheck`.

## Mandatory workflow reuse protocol

The checklist is the owner's architectural contract; discovery and reuse are the agent's responsibility. Apply to every workflow, regardless of execution environment or origin.

1. Discover existing official, upstream and community workflows/actions before authoring. Inspect actual implementation and configuration, not just names.
2. Select existing capabilities against the owner's checklist. Prefer mature implementations and existing proven configurations.
3. Configure or compose: adopt entire workflows, remove unnecessary steps, insert required existing actions at the appropriate boundary, and combine useful portions of multiple workflows. Preserve dependencies, permissions, ordering and provenance. Do not recreate existing capabilities.
4. Check the resulting configuration against every applicable checklist item before submitting. Record gaps and resolve them; unknown is not pass. Keep the checklist independent of implementation.
5. Execute the smallest meaningful reviewed run; observe actual behavior, preserve evidence and reuse verified artifacts. Avoid repeated speculative runs.
6. Preserve the proven environment-specific configuration, upstream references, modifications, checklist results and evidence. Do not archive generic upstream workflows merely for possession.

New implementation is an exception: identify the specific unmet capability, document discovery evidence, and obtain owner approval before writing custom code. Configuration and composition are the default. A workflow may be shortened, extended or combined without reinventing its constituent capabilities.
