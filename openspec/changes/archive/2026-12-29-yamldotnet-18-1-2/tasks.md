## 1. `main` (branch `yamldotnet-18-1-2`)

- [x] 1.1 Record the base: on `origin/main`, the unit-test count, and the counts of
      `PublishingWorkflowTests` and `NodeEngineGuardTests`.
      *(2026-12-29, base `aa265c0`, Debug: 2600 passed, 0 failed, 0 skipped.
      `PublishingWorkflowTests` 5, `NodeEngineGuardTests` 26, counted from the trx.)*
- [x] 1.2 In `Directory.Packages.props`, change `YamlDotNet` from `18.1.0` to `18.1.2`. Verify:
      `UBookIt.Tests`'s `project.assets.json` holds YamlDotNet 18.1.2 and no other version.
      *(The diff is the one line. `project.assets.json` names only `YamlDotNet/18.1.2`, and the built
      `YamlDotNet.dll` reports product version 18.1.2.)*
- [x] 1.3 Run `scripts/ci/Assert-NoVulnerablePackages.ps1` against the solution. Verify: it exits 0,
      reports 0 accepted findings, and lists no YamlDotNet advisory. Record its summary line.
      *(`audited 10 project(s) in UBookIt.slnx (Debug, Release); 0 finding(s) accepted by a
      suppression` / `No known advisories in the graph.`, exit 0. **The audit can fire:** with the
      pin stashed back to 18.1.0, the same script printed `Vulnerable package: UBookIt.Tests (net10.0):
      YamlDotNet 18.1.0 - High - GHSA-r5w3-c3gf-w53h` and exited 1.)*
- [x] 1.4 Run the full unit suite. Verify: all pass, and the counts match 1.1 (design D2).
      *(2600 passed, 0 failed, 0 skipped. `PublishingWorkflowTests` 5, `NodeEngineGuardTests` 26.)*
- [x] 1.5 Make one reverted mutation of a value a YAML guard checks, using absolute paths. Verify: the
      matching guard fails under 18.1.2. Then revert, and confirm with `git status` that the file is
      clean.
      *(`.github/workflows/publish.yml` `environment: release` → `staging`, confirmed by `git diff`.
      The first attempt matched nothing because the file is CRLF, and its green run was discarded.
      Under 18.1.2, `The_publish_job_runs_no_repository_code_and_waits_for_approval` and
      `The_runbook_records_what_the_nuget_org_policy_must_match` failed, 2 of 5. Reverted, and
      `git status` shows only `Directory.Packages.props` and the change folder.)*

## 2. `dev/v18` (branch `yamldotnet-18-1-2-v18`, from `origin/dev/v18`)

- [x] 2.1 Cherry-pick the 1.2 commit. Verify: the diff is the one `PackageVersion` line.
      *(`1f3c5b1` → `21710aa`, clean. Its `Directory.Packages.props` diff is the one line.)*
- [x] 2.2 Repeat 1.3 and run the full unit suite. Record the summary line and the count.
      *(`project.assets.json` names only `YamlDotNet/18.1.2`. Audit: `audited 10 project(s) in
      UBookIt.slnx (Debug, Release); 0 finding(s) accepted by a suppression` / `No known advisories in
      the graph.`, exit 0. Unit (net10.0): 2594 passed, 0 failed, 0 skipped.)*

## 3. `dev/v19` (branch `yamldotnet-18-1-2-v19`, from `origin/dev/v19`)

- [x] 3.1 Cherry-pick the 1.2 commit. Verify: the diff is the one `PackageVersion` line.
      *(`1f3c5b1` → `11dca33`, clean. Its `Directory.Packages.props` diff is the one line.)*
- [x] 3.2 Repeat 1.3 and run the full unit suite. Record the summary line and the count.
      *(`project.assets.json` names only `YamlDotNet/18.1.2`. Audit, with SDK 11 per `global.json`:
      the same two lines, exit 0. Unit (net11.0): 2607 passed, 0 failed, 0 skipped.)*

## 4. Review, merge, prove

- [x] 4.1 Run `openspec validate --all --strict` on each line after its last commit.
      *(30 passed, 0 failed on each line, after 2.1-3.2; rerun after the QA-nit commit.)*
- [x] 4.2 QA review (a subagent that did not do the work) until it APPROVEs.
      *(Round 1, 2026-12-29: APPROVE WITH NITS, none blocking. QA dumped every workflow on all three lines
      under YamlDotNet 18.1.0 and 18.1.2, as LF and as CRLF: the trees are byte-identical. A second reverted
      mutation (`ci.yml` `node-version: 24` → `22`) turned a `NodeEngineGuardTests` test red. Both nits are
      fixed: this task and 4.1 are ticked, and the proposal says when GitHub reviewed the advisory.)*
- [x] 4.3 Push the three branches, open one PR per line, and merge each once CI is green.
      *(2026-12-29: #98 → main `9443d2c6`, #99 → dev/v18 `71e4b974`, #100 → dev/v19 `55b5ac15`. PR CI
      was green on each, and so was the push run on each line after the merge.)*
- [x] 4.4 Trigger an on-demand `audit` run after the merges. Verify: green on all three lines.
      Record the run id.
      *(Run 52532539335, workflow_dispatch: `audit (main)`, `audit (dev/v18)` and `audit (dev/v19)` all
      success.)*
- [x] 4.5 Archive the change on each line.
      *(Closeout PRs, one per line; skip_specs, so no spec sync.)*
