## Context

See proposal.md, *Why*. The current state that shapes the approach:

- `Directory.Packages.props` pins `YamlDotNet` at exactly `18.1.0` on all three lines, under the
  comment explaining why the workflow guards parse YAML rather than scanning lines. It is referenced
  only by `tests/UBookIt.Tests/UBookIt.Tests.csproj`.
- The audit script (`scripts/ci/Assert-NoVulnerablePackages.ps1`) fails on any advisory. A
  non-packable project may accept one with `NuGetAuditSuppress`, but only where no reachable
  version fixes it.

## Goals / Non-Goals

**Goals:**
- On each line, the restored graph holds YamlDotNet 18.1.2 and no other version, and the audit
  script exits 0 with zero accepted findings.
- The YAML-reading guards still parse the real workflows the way they did on 18.1.0, and they can
  still fail.

**Non-Goals:**
- Any other dependency movement. Anything else the audit finds belongs to its own change.
- A release. Nothing that ships changes.

## Decisions

**D1 — Raise the pin; do not suppress.** `NuGetAuditSuppress` is for an advisory that no reachable
version can fix. Here 18.1.2 fixes it, so a suppression would be both against the audit's rule and
pointless. The pin stays exact, at `18.1.2`, the version the advisory names as first patched. It is
not a floating range: the repo pins test dependencies exactly, and a float would let a later YamlDotNet
change what the guards read without a commit showing it.

**D2 — Check the guards' readings, not only that they pass.** The 18.1.1 scanner fixes touch block
scalars and nested keys. A guard that now parses a workflow differently could still pass, if it
reads less than it did. So, on `main`, and with absolute paths only:
- the full unit suite passes, and its count is unchanged from the base;
- `PublishingWorkflowTests` and `NodeEngineGuardTests` pass, and their test counts are recorded;
- one reverted mutation of a guarded workflow value (for example the publish job's
  `environment` or a pinned Node version) still turns the matching guard red under 18.1.2.

`dev/v18` and `dev/v19` run the full unit suite. Their workflow files are identical in the guarded
respects, which the parity check already enforces for `.github`.

**D3 — One commit, cherry-picked.** The edit is the same single line on all three lines, so the
`main` commit is cherry-picked to `dev/v18` and `dev/v19` (per the branching rule: `dev/v*` is never
merged). Each line gets its own PR, and they merge independently.

## Risks / Trade-offs

- [18.1.1's parser changes alter a guard's reading] → D2's count check and mutation check.
- [A further YamlDotNet advisory lands before merge] → the post-merge on-demand audit run is the
  proof, not the local listing alone.
