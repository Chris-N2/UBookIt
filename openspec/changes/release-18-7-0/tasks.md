## 1. The version and the entry

- [x] 1.1 Branch `release-18-7-0` from `origin/dev/v18` at `95eae59`, with no upstream. Bump every row
      of `docs/publishing.md`'s *Before any push* table from `18.6.1` to `18.7.0`, by exact substring.
      Verify: the count of each replacement is recorded, and every `18.6.1` left over is accounted
      for.
      *(Done 2026-12-12 with the same exact-substring script as `release-19-0-0`:
      - `<Version>`: 1;
      - README: 20 documentation links, 4 screenshot URLs, and 1 *is at* sentence;
      - runbook: 1 *is at* sentence, 2 copies of the `booking-flow.png` URL, `git tag` 1, and
        `git push origin` 1.
      Left over, both history: README `:187` and *Getting started* `:14`, "`18.6.1` and earlier".)*
- [x] 1.2 Write the undated `18.7.0` entry (proposal item 2). Check every claim against the code, the
      packed nuspecs and the advisory records. Verify: `ChangelogTests`, `VersionTruthTests`, the
      documentation guards and `PackageCompositionTests` pass.
      *(Advisory ranges were read from GitHub on 2026-12-12:
      - hc7g, mh26 and 25pj: `>= 18.0.0, <= 18.3.2`, patched in 18.3.3;
      - 348f: `<= 18.3.1`, patched in 18.3.2;
      - xgmw: critical; runtime `<= 10.0.15` → 10.0.16;
      - jhxf: high; runtime and `Bcl.Cryptography` `<= 10.0.15` → 10.0.16.
      Other claims:
      - **"going back works"**: the `18.6.1` entry says 18.6.0 and 18.6.1 declare the same
        third-party versions, and `umbraco-floor-2026-12` task 5.2's nuspec diff shows them unchanged
        apart from the Umbraco range and the new `Bcl.Cryptography` declaration;
      - **the RC observation**: QA round 1 found that `release-17-7-1` round 1 observed only a
        restore, not the sign-in prompt. The clause was replaced with "not built for that Umbraco and
        not supported there", in the entry, README `:187` and *Getting started* `:14`;
      - **"no 10.0.3xx SDK carries runtime 10.0.16"**: .NET 10.0.16 shipped SDKs 10.0.405 and
        10.0.116, as `umbraco-floor-2026-12` QA round 1 verified.
      Guards: see 2.2.)*

## 2. Clean build and suites

- [x] 2.1 Make sure no TestSite is running. Build the client, then
      `CI=true dotnet build UBookIt.slnx -c Release --no-incremental`. Verify: 0 warnings, 0 errors.
- [x] 2.2 Run the suites per project, one after another, in Release. Verify, each with 0 skipped:
      client **391**, unit **2569**, integration **222**, rendering **1211**. Then
      `openspec validate --all --strict` after the last commit.
- [x] 2.3 Run the audit as `audit.yml` does. Pack with `CI=true`, and diff each nuspec against the
      `umbraco-floor-2026-12` pack (task 5.2). Verify:
      - the audit exits 0, with 0 accepted;
      - the pack exits 0;
      - the only nuspec difference is the version, `18.6.1` → `18.7.0`.

      *(Sections 2.1–2.3, done 2026-12-12 at `ad5cea8`, SDK 10.0.405, with `CI=true`. No TestSite was listening.
      - Client build, then `--no-incremental` Release build: **0 warnings, 0 errors**.
      - Suites, one after another, 0 skipped and 0 failed: client **391**, unit **2569**, integration **222**, rendering **1211**.
      - Audit: 10 projects, 0 findings accepted by a suppression, "No known advisories in the graph", exit 0.
      - Pack: exit 0. `nuspec-local-diff.py` (scratchpad) against the `umbraco-floor-2026-12` pack (its task 5.2). It compares every metadata element, the dependencies, the framework references and the file lists, with the version normalised. All five packages show "metadata+deps same; files same": the only difference is `18.6.1` → `18.7.0`. The tool was shown able to fire: the 17 pack against the 18 pack reports the description and every Umbraco range.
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
      was deleted. Every line had the same `-0` ceiling, so `18.7.0` is tagged on the merge commit of
      `nuget-valid-ceiling`, which moves it to `19.0.0-0.0`. 3.2 and 3.3 below record this
      change's own PR; 4.1 uses that change's merge SHA.)*

- [x] 3.2 Push this branch and open the PR into `dev/v18`. Verify: the PR's CI is green.
      *(PR #93 into `dev/v18`; CI green.)*
- [x] 3.3 Merge with a merge commit, without `--delete-branch`. Verify: the merge's push run is green.
      *(Merged at `7425715e`; the push run was green. **This is NOT the commit to tag**: it carries
      the `-0` ceiling, for which nuget.org refused `19.0.0` from `dev/v19`'s matching merge. Tag
      `nuget-valid-ceiling`'s merge on this line, recorded in its task 6.3.)*

## 4. Publish

- [x] 4.1 **Only once `19.0.0` is live** (`release-19-0-0` task 4.4). Chris pushes the tag `18.7.0`
      on `nuget-valid-ceiling`'s merge commit on this line
      (its task 6.3), by explicit SHA, and runs the `curl` from *Tag the release* before
      approving. Verify: the `publish` run starts, and the `curl` returns `200`.
      *(Recorded 2026-12-29, after the fact. `git ls-remote` shows the tag `18.7.0` on `c7ca7505`, which is
      `nuget-valid-ceiling`'s merge on this line (#96). Publish run 48994472404 started at 15:56:49Z on 2026-12-12.
      **`19.0.0` was live first:** nuget.org accepted all five at 15:48:30Z-15:48:34Z, and its catalog had all five by
      15:55:37Z (`UBookIt.Core` was last, at 15:55:36Z). The `18.7.0` run started at 15:56:49Z. Nobody recorded when the
      flat container first listed `19.0.0`, which is what `release-19-0-0` task 4.4 checks, so this record does not
      claim that time. Nobody recorded the `curl`'s `200` at the time, so this record does not claim it.)*
- [x] 4.2 Before approving, check the run's `packages` artifact (in `artifacts\packages-v18`): five
      `18.7.0` packages, with the nuspecs as in 2.3 except
      the `Umbraco.Cms.*` ceilings, which are `19.0.0-0.0` (`nuget-valid-ceiling` task 4.3).
      *(`artifacts\packages-v18\packages.zip` was downloaded at 15:59:34Z, before the publish job started at
      16:01:23Z, which is the job approval releases. It holds five `18.7.0` packages. On 2026-12-29, each nuspec in it was compared, whitespace-normalised,
      with the nuspec nuget.org serves for that package: all five are identical. Every `Umbraco.Cms.*` dependency is
      `[18.3.3, 19.0.0-0.0)`. `Microsoft.Bcl.Cryptography` is 10.0.16, and EF Core SqlServer is 10.0.12. That comparison was
      against the published packages, not against 2.3's pack. The record of the pre-approval check itself was not
      kept.)*
- [x] 4.3 Chris approves, with both Trusted Publishing policies left enabled. Verify: the publish job
      succeeds.
      *(Run 48994472404: success, finished 16:01:59Z. nuget.org registration `published` times 16:01:51Z-16:01:56Z, truncated to the second.)*
- [x] 4.4 Confirm `18.7.0` per package on the flat container.
      *(2026-12-29: the flat container lists `18.7.0` for `UBookIt`, `UBookIt.Core`, `UBookIt.Persistence`,
      `UBookIt.Backoffice` and `UBookIt.Web`.)*

## 5. Close

- [x] 5.1 Stamp the entry's date.
      *(`## 18.7.0 — 2026-12-12`, the publish date.)*
- [x] 5.2 Archive last, after the unit suite and `openspec validate --all --strict`.
      *(2026-12-29, run on the final tree, after the archive and the allow-list fix below: unit 2594 passed, 0 failed, 0 skipped. Validate is strict and clean. Archived
      together with `nuget-valid-ceiling`, in one closeout PR per line. **At QA round 1 the archive was red.** The
      suite had been run before the archive. Syncing `nuget-valid-ceiling` took the packaging spec's `nuget.org`
      mentions from 8 to 23, and `VersionTruthTests.Every_mention_of_the_feed_is_accounted_for` failed. Each new
      mention was judged, and the allowance was raised with its reasons in `VersionTruthTests.cs`.)*
