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
      6 of the 7 scenarios carried verbatim. NARROWED, deliberately, at QA round 1: the opening
      SHALL and *The bound excludes the next major's prereleases* now name the one exception,
      `{next}.0.0-0+metadata`, which no exclusive ceiling at the next major that nuget.org
      accepts can exclude (narrowed at QA round 2: an inclusive maximum at the top of this major
      could, and design D1 rejects it). Recorded in the
      proposal as a narrowing. SUPERSEDED, deliberately: "the ceiling that excludes them is
      … `19.0.0-0`" becomes `19.0.0-0.0`, with a new paragraph saying why not `-0` and what `-0.0`
      costs (SemVer 2). ADDED: *The ceiling is one nuget.org accepts*. Nothing else
      dropped.)*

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

- [x] 4.5 QA round 1 (REJECT) fixes, treated as new code:
      - **#1:** "sorts below every prerelease nuget.org can hold" was false for
        `{next}.0.0-0+metadata`. Corrected wherever it was said: the spec delta (with the
        exception stated in the SHALL and the scenario), the proposal, design D1, the
        `Directory.Packages.props` comment, `CeilingFault`'s message and the XML remarks.
      - **#2:** the release changes' 3.2–4.2 now name the commit to tag.
      - **#3:** "every Visual Studio" became "every Visual Studio that can build for .NET N".
      - **#4:** the meta-package cannot be installed by a pre-4.3 client either; said in the delta.
      - **#5:** the runbook handles a transient refusal (re-run, no change).
      - **#6:** the quoted pattern includes `\s*`.
      - **#7:** `CeilingFault` has a metadata branch (2 cases).
      - **#8:** the registration is re-classed.
      Unit now **2600**: 2575 + 25 new, the 23 above plus the 2 metadata cases.

- [x] 4.6 QA round 2 (REJECT) fixes, treated as new code:
      - **#9:** round 1's "no ceiling nuget.org accepts can exclude `-0+metadata`" was false. An
        inclusive maximum at the top of this major can. Narrowed to exclusive ceilings at the next
        major, everywhere it was said: the spec delta, design D1 (with the inclusive maximum added to
        Rejected, with reasons), the proposal, task 1.3, the props comment and the XML remarks.
      - **#10:** "sorts above `-0.0`" became "at or above".
      - **#11:** `CeilingFault` now says "every Umbraco {next} prerelease".
      - **#12:** wrapping.

## 5. The other lines

- [x] 5.1 `dev/v18` (`nuget-valid-ceiling-v18`): sections 1–4 with `19.0.0-0.0` and the `18.7.0`
      entry. Unit 2569 plus the new tests.
      *(Done: `77e145b` on `nuget-valid-ceiling-v18`, now `a5f30dd`; unit 2594. Same evidence as sections 1-4, recorded in that line's tasks.)*
- [x] 5.2 `dev/v19` (`nuget-valid-ceiling-v19`): sections 1–4 with `20.0.0-0.0` and the `19.0.0`
      entry. Unit 2582 plus the new tests. Every package must still be stable.
      *(Done: `9b47f08` on `nuget-valid-ceiling-v19`, now `b88b2cc`; unit 2607, every package stable. Same evidence as sections 1-4, recorded in that line's tasks.)*

## 6. Review and merge

- [x] 6.1 QA (`qa-review`): one subagent for all three lines, reused across rounds. Verify:
      APPROVE.
      *(QA: APPROVE WITH NITS at round 3, 2026-12-12; one reviewer for all three lines. Round 1
      REJECT (#1-#8), round 2 REJECT (#9, introduced by the round-1 fix; #10-#12). Two NITs left
      unchanged by choice: #13 the Rejected entry could say "a bound at the top of this major" to
      cover an exclusive one too; #14 uneven wrapping in the props comment. The reviewer's
      brute force: 3,256 accepted exclusive `{next}.0.0-…` ceilings, none excludes `-0+metadata`.)*
- [x] 6.2 Push the three branches and open the PRs. Verify: CI green.
      *(PRs #95 → `dev/v19`, #96 → `dev/v18`, #97 → `main`, 2026-12-12. CI green on each.)*
- [x] 6.3 Merge each with a merge commit, without `--delete-branch`. Verify: the push runs are
      green. Record the three merge SHAs: they are the ones to tag.
      *(Merged 2026-12-12 at 15:39Z: #97 → `main` `aa265c04`, #96 → `dev/v18` `c7ca7505`, #95 → `dev/v19`
      `d24d9516`. Push runs 48992709443 / 48992715407 / 48992722171: success. Tags `17.8.0`, `18.7.0` and
      `19.0.0` are on these three SHAs (`git ls-remote`, 2026-12-29).)*
