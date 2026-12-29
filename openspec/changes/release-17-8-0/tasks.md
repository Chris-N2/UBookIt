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

- [x] 2.1 Make sure no TestSite is running. Build the client, then
      `CI=true dotnet build UBookIt.slnx -c Release --no-incremental`. Verify: 0 warnings, 0 errors.
- [x] 2.2 Run the suites per project, one after another, in Release. Verify, each with 0 skipped:
      client **391**, unit **2575**, integration **222**, rendering **1211**. Then
      `openspec validate --all --strict` after the last commit.
- [x] 2.3 Run the audit as `audit.yml` does. Pack with `CI=true`, and diff each nuspec against the
      `umbraco-floor-2026-12` pack (task 4.3). Verify:
      - the audit exits 0, with 0 accepted;
      - the pack exits 0;
      - the only nuspec difference is the version, `17.7.1` → `17.8.0`.

      *(Sections 2.1–2.3, done 2026-12-12 at `88cfd66`, SDK 10.0.405, with `CI=true`. No TestSite was listening.
      - Client build, then `--no-incremental` Release build: **0 warnings, 0 errors**.
      - Suites, one after another, 0 skipped and 0 failed: client **391**, unit **2575**, integration **222**, rendering **1211**.
      - Audit: 10 projects, 0 findings accepted by a suppression, "No known advisories in the graph", exit 0.
      - Pack: exit 0. `nuspec-local-diff.py` (scratchpad) against the `umbraco-floor-2026-12` pack (its task 4.3). It compares every metadata element, the dependencies, the framework references and the file lists, with the version normalised. All five packages show "metadata+deps same; files same": the only difference is `17.7.1` → `17.8.0`. The tool was shown able to fire: the 17 pack against the 18 pack reports the description and every Umbraco range.
      - `openspec validate --all --strict`: 28 passed. The worktree is clean.)*

## 3. Review and merge

- [x] 3.1 QA (`qa-review`) in one subagent, reused across rounds, covering `release-19-0-0`,
      `release-18-7-0` and `release-17-8-0`. Verify: APPROVE.
      *(3.1: APPROVE at QA round 3, 2026-12-12; one reviewer for all three release changes.
      Round 1 REJECT: #1 the GHSA-348f fix versions (17.8.2 / 18.3.2); #2 the unobserved sign-in
      claim on a 19 RC; #3 GHSA-xgmw is Windows-only; #4 the Members-index rebuild; #5 main
      Getting started's "version conflict"; #6 a record gap. Round 2 REJECT: #7 the 19.0.0 rebuild
      advice was conditional; #8 records. One NIT left unchanged by choice: "That includes" could
      be read as assuming the index survives a major upgrade; the instruction is unconditional.)*

      *(2026-12-12: the merge below was made, but it is NOT the commit to tag. The 19.0.0 publish
      was refused by nuget.org for the ceiling `20.0.0-0`. Nothing was published and the 19.0.0 tag
      was deleted. Every line had the same `-0` ceiling, so `17.8.0` is tagged on the merge commit of
      `nuget-valid-ceiling`, which moves it to `18.0.0-0.0`. 3.2 and 3.3 below record this
      change's own PR; 4.1 uses that change's merge SHA.)*

- [x] 3.2 Push this branch and open the PR into `main`. Verify: the PR's CI is green.
      *(PR #94 into `main`; CI green.)*
- [x] 3.3 Merge with a merge commit, without `--delete-branch`. Verify: the merge's push run is green.
      *(Merged at `6dc2a4c4`; the push run was green. **This is NOT the commit to tag**: it carries
      the `-0` ceiling, for which nuget.org refused `19.0.0` from `dev/v19`'s matching merge. Tag
      `nuget-valid-ceiling`'s merge on this line, recorded in its task 6.3.)*

## 4. Publish

- [x] 4.1 Chris pushes the tag `17.8.0` on `nuget-valid-ceiling`'s merge commit on this line
      (its task 6.3), by explicit SHA, and runs the `curl` from
      *Tag the release* before approving. Verify: the `publish` run starts, and the `curl` returns
      `200`.
      *(Recorded 2026-12-29, after the fact. `git ls-remote` shows the tag `17.8.0` on `aa265c04`, which is
      `nuget-valid-ceiling`'s merge on this line (#97). Publish run 48993767294 started at 15:49:44Z on 2026-12-12.
      The run started after `19.0.0`'s publish run had finished (15:48:36Z). Nobody recorded the `curl`'s `200` at the time, so this record does not claim it.)*
- [x] 4.2 Before approving, check the run's `packages` artifact (in `artifacts\packages-v17`): five
      `17.8.0` packages, with the nuspecs as in 2.3 except
      the `Umbraco.Cms.*` ceilings, which are `18.0.0-0.0` (`nuget-valid-ceiling` task 4.3).
      *(`artifacts\packages-v17\packages.zip` was downloaded at 15:52:06Z, before the publish job started at
      15:55:10Z, which is the job approval releases. It holds five `17.8.0` packages. On 2026-12-29, each nuspec in it was compared, whitespace-normalised,
      with the nuspec nuget.org serves for that package: all five are identical. Every `Umbraco.Cms.*` dependency is
      `[17.8.3, 18.0.0-0.0)`. `Microsoft.Bcl.Cryptography` is 10.0.16, and EF Core SqlServer is 10.0.12. That comparison was
      against the published packages, not against 2.3's pack. The record of the pre-approval check itself was not
      kept.)*
- [x] 4.3 Chris approves, with both Trusted Publishing policies left enabled. Verify: the publish job
      succeeds.
      *(Run 48993767294: success, finished 15:55:45Z. nuget.org registration `published` times 15:55:36Z-15:55:42Z, truncated to the second.)*
- [x] 4.4 Confirm `17.8.0` per package on the flat container, and how nuget.org's package page shows
      the `[17.8.3, 18.0.0-0.0)` range.
      *(2026-12-29: the flat container lists `17.8.0` for `UBookIt`, `UBookIt.Core`, `UBookIt.Persistence`,
      `UBookIt.Backoffice` and `UBookIt.Web`. nuget.org's `UBookIt.Persistence` page shows the range as `(>= 17.8.3 && < 18.0.0-0.0)`.)*

## 5. Close

- [x] 5.1 Stamp the entry's date.
      *(`## 17.8.0 — 2026-12-12`, the publish date.)*
- [x] 5.2 Archive last, after the unit suite and `openspec validate --all --strict`.
      *(2026-12-29, run on the final tree, after the archive and the allow-list fix below: unit 2600 passed, 0 failed, 0 skipped. Validate is strict and clean. Archived
      together with `nuget-valid-ceiling`, in one closeout PR per line. **At QA round 1 the archive was red.** The
      suite had been run before the archive. Syncing `nuget-valid-ceiling` took the packaging spec's `nuget.org`
      mentions from 8 to 23, and `VersionTruthTests.Every_mention_of_the_feed_is_accounted_for` failed. Each new
      mention was judged, and the allowance was raised with its reasons in `VersionTruthTests.cs`.)*
