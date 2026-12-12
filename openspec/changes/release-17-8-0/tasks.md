## 1. The version and the entry

- [x] 1.1 Branch `release-17-8-0` from `origin/main` at `c527edf`, with no upstream. Bump every row
      of `docs/publishing.md`'s *Before any push* table from `17.7.1` to `17.8.0`, by exact
      substring. Verify: the count of each replacement is recorded, and every `17.7.1` left over is
      accounted for.
      *(Done 2026-12-12 with the same exact-substring script as `release-19-0-0`:
      - `<Version>`: 1;
      - README: 20 documentation links, 4 screenshot URLs, and 1 *is at* sentence;
      - runbook: 1 *is at* sentence, 2 copies of the `booking-flow.png` URL, `git tag` 1, and
        `git push origin` 1.
      Left over: README `:186`, "`17.1.2` to `17.7.1`", which is history.)*
- [x] 1.2 Write the undated `17.8.0` entry (proposal item 2). Check every claim against the code, the
      packed nuspecs and the advisory records. Verify: `ChangelogTests`, `VersionTruthTests`, the
      documentation guards and `PackageCompositionTests` pass.
      *(Advisory ranges were read from GitHub on 2026-12-12:
      - hc7g, mh26 and 25pj: `>= 14.0.0, <= 17.8.2`, patched in 17.8.3;
      - 348f: `>= 17.4.0, <= 17.8.1`, patched in 17.8.2;
      - xgmw and jhxf: runtime `<= 10.0.15` → 10.0.16.
      "Going back works": the `17.7.1` entry says it declares the same third-party versions as
      17.7.0, and `umbraco-floor-2026-12` task 4.3's nuspec diff shows them unchanged apart from the
      Umbraco range and the new `Bcl.Cryptography` declaration. Guards: see 2.2.)*

## 2. Clean build and suites

- [ ] 2.1 Make sure no TestSite is running. Build the client, then
      `CI=true dotnet build UBookIt.slnx -c Release --no-incremental`. Verify: 0 warnings, 0 errors.
- [ ] 2.2 Run the suites per project, one after another, in Release. Verify, each with 0 skipped:
      client **391**, unit **2575**, integration **222**, rendering **1211**. Then
      `openspec validate --all --strict` after the last commit.
- [ ] 2.3 Run the audit as `audit.yml` does. Pack with `CI=true`, and diff each nuspec against the
      `umbraco-floor-2026-12` pack (task 4.3). Verify:
      - the audit exits 0, with 0 accepted;
      - the pack exits 0;
      - the only nuspec difference is the version, `17.7.1` → `17.8.0`.

## 3. Review and merge

- [ ] 3.1 QA (`qa-review`) in one subagent, reused across rounds, covering `release-19-0-0`,
      `release-18-7-0` and `release-17-8-0`. Verify: APPROVE.
- [ ] 3.2 Push this branch and open the PR into `main`. Verify: the PR's CI is green.
- [ ] 3.3 Merge with a merge commit, without `--delete-branch`. Verify: the merge's push run is green.
      Record the merge SHA: it is the one to tag.

## 4. Publish

- [ ] 4.1 Chris pushes the tag `17.8.0` on the merge commit, by explicit SHA, and runs the `curl` from
      *Tag the release* before approving. Verify: the `publish` run starts, and the `curl` returns
      `200`.
- [ ] 4.2 Before approving, check the run's `packages` artifact (in `artifacts\packages-v17`): five
      `17.8.0` packages, with the nuspecs as in 2.3.
- [ ] 4.3 Chris approves, with both Trusted Publishing policies left enabled. Verify: the publish job
      succeeds.
- [ ] 4.4 Confirm `17.8.0` per package on the flat container, and how nuget.org's package page shows
      the `[17.8.3, 18.0.0-0)` range.

## 5. Close

- [ ] 5.1 Stamp the entry's date.
- [ ] 5.2 Archive last, after the unit suite and `openspec validate --all --strict`.
