## 1. Guards first

- [x] 1.1 Add `Every_version_a_packed_nuspec_names_is_one_nuget_org_accepts` and a theory pinning
      the rule (`NuGetOrgAccepts`) to the gallery's verdicts. Verify: with the ceiling still `-0`,
      the guard fails, naming every `Umbraco.Cms.*` dependency and `18.0.0-0`, and the theory
      passes.
- [x] 1.2 `ExpectedCeiling` → `{major+1}.0.0-0.0`. Add `CeilingFault`'s nuget.org branch for
      `{next}.0.0-0`, and move the theory data and the `Bounds` data to the new ceiling. Verify:
      with the ceiling still `-0`, `The_bound_admits_this_major_and_excludes_the_next` fails with
      the nuget.org text, and every `CeilingFault` case passes with its branch's text only.

- [x] 1.3 Diff the guarantees of *The package declares which Umbraco majors it accepts*
      (packaging), which the delta replaces wholesale. The delta was generated from the live
      requirement, with one paragraph replaced and one scenario added, and the diff below was read
      off the generated file.
      *(Every SHALL carried forward verbatim:
      - the upper bound excluding the next major, its prereleases included;
      - the bound present in the packed nuspec;
      - no prerelease required by a stable package, and the suite's check of that;
      - the restriction accepted deliberately;
      - the bound binding releases from here on.
      All 7 scenarios carried verbatim. SUPERSEDED, deliberately: "the ceiling that excludes them is
      … `19.0.0-0`" becomes `19.0.0-0.0`, with a new paragraph saying why not `-0` and what `-0.0`
      costs (SemVer 2). ADDED: *The ceiling is one nuget.org accepts*. Nothing dropped.)*

## 2. The ceiling

- [x] 2.1 `Directory.Packages.props`: the seven `Umbraco.Cms.*` ranges → `[17.8.3,18.0.0-0.0)`, and
      the comment explains `-0.0`. Verify: both guards from section 1 pass. A restore still
      resolves Umbraco.Cms 17.8.3.

## 3. Documentation and records

- [x] 3.1 `CHANGELOG.md`, the undated `17.8.0` entry: the ceiling is `18.0.0-0.0`, plus the SemVer 2
      consequence in one sentence.
- [x] 3.2 `docs/publishing.md`: a *When nuget.org refuses a package* subsection under *Publishing a
      release*.
- [x] 3.3 `openspec/changes/release-17-8-0/`: the proposal's ceiling literals → `-0.0`, and a tasks
      note recording the 19.0.0 refusal and that 17.8.0 is tagged on this change's merge.

## 4. Verify

- [x] 4.1 No TestSite running. Client build, then `CI=true dotnet build UBookIt.slnx -c Release
      --no-incremental`: 0 warnings, 0 errors.
- [x] 4.2 Suites, 0 skipped: client 391, integration 222, rendering 1211. Unit 2575 plus the new
      tests, with the count stated.
- [x] 4.3 The audit exits 0. Pack with `CI=true`, and compare the nuspecs to the `release-17-8-0`
      pack. Verify: the only differences are the `Umbraco.Cms.*` ceilings, `-0` → `-0.0`.
- [x] 4.4 `openspec validate --all --strict` after the last commit.

      *(Sections 1–4, done 2026-12-12 at `0323f43` (plus the registration below), SDK 10.0.405, with
      `CI=true`. No TestSite was listening.
      - **1.1/1.2:** with the ceiling still `-0`, the new guard failed naming 7 bounds `18.0.0-0` (Backoffice 4, matching the 4 errors nuget.org returned for 19.0.0; Persistence 1; Web 2) while its 16 rule cases passed, and the ceiling guard failed with the nuget.org text.
      - **2.1:** the packaging tests pass with the `-0.0` ceiling; restore resolves
        `Umbraco.Cms.Web.Website/17.8.3`.
      - **4.1:** client build, then `--no-incremental` Release build: **0 warnings, 0 errors**.
      - **4.2:** client **391**, integration **222**, rendering **1211**. The first unit run found
        two repository guards failing, and both were right:
        - `Every_mention_of_the_feed_is_accounted_for`: the new nuget.org mentions were
          unregistered. Registered: CHANGELOG 3 → 4 and publishing 21 → 28, each with why.
        - `Every_modified_requirement_is_named_in_its_change_tasks`: the replaced requirement was
          not named. Task 1.3 added.

        Then unit **2598** (2575 + 23 new: the guard, 16 rule cases, 5 `CeilingFault`
        cases and 1 `Bounds` case). 0 failed, 0 skipped.
      - **4.3:** the audit: 10 projects, 0 accepted, "No known advisories in the graph", exit 0.
        Pack exit 0. `nuspec-local-diff.py` against the `release-17-8-0` pack: `UBookIt` and
        `UBookIt.Core` are the same. Backoffice (4), Persistence (1) and Web (2) differ only in the
        `Umbraco.Cms.*` ceiling `18.0.0-0` → `18.0.0-0.0`. Files are the same in all five.
      - **4.4:** `openspec validate --all --strict`, re-run after the last commit.)*

## 5. The other lines

- [ ] 5.1 `dev/v18` (`nuget-valid-ceiling-v18`): sections 1–4 with `19.0.0-0.0` and the `18.7.0`
      entry. Unit 2569 plus the new tests.
- [ ] 5.2 `dev/v19` (`nuget-valid-ceiling-v19`): sections 1–4 with `20.0.0-0.0` and the `19.0.0`
      entry. Unit 2582 plus the new tests. Every package must still be stable.

## 6. Review and merge

- [ ] 6.1 QA (`qa-review`): one subagent for all three lines, reused across rounds. Verify:
      APPROVE.
- [ ] 6.2 Push the three branches and open the PRs. Verify: CI green.
- [ ] 6.3 Merge each with a merge commit, without `--delete-branch`. Verify: the push runs are
      green. Record the three merge SHAs: they are the ones to tag.
