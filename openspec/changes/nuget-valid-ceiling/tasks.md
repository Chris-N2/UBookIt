## 1. Guards first

- [ ] 1.1 Add `Every_version_a_packed_nuspec_names_is_one_nuget_org_accepts` and a theory pinning
      the rule (`NuGetOrgAccepts`) to the gallery's verdicts. Verify: with the ceiling still `-0`,
      the guard fails, naming every `Umbraco.Cms.*` dependency and `18.0.0-0`, and the theory
      passes.
- [ ] 1.2 `ExpectedCeiling` → `{major+1}.0.0-0.0`. Add `CeilingFault`'s nuget.org branch for
      `{next}.0.0-0`, and move the theory data and the `Bounds` data to the new ceiling. Verify:
      with the ceiling still `-0`, `The_bound_admits_this_major_and_excludes_the_next` fails with
      the nuget.org text, and every `CeilingFault` case passes with its branch's text only.

## 2. The ceiling

- [ ] 2.1 `Directory.Packages.props`: the seven `Umbraco.Cms.*` ranges → `[17.8.3,18.0.0-0.0)`, and
      the comment explains `-0.0`. Verify: both guards from section 1 pass. A restore still
      resolves Umbraco.Cms 17.8.3.

## 3. Documentation and records

- [ ] 3.1 `CHANGELOG.md`, the undated `17.8.0` entry: the ceiling is `18.0.0-0.0`, plus the SemVer 2
      consequence in one sentence.
- [ ] 3.2 `docs/publishing.md`: a *When nuget.org refuses a package* subsection under *Publishing a
      release*.
- [ ] 3.3 `openspec/changes/release-17-8-0/`: the proposal's ceiling literals → `-0.0`, and a tasks
      note recording the 19.0.0 refusal and that 17.8.0 is tagged on this change's merge.

## 4. Verify

- [ ] 4.1 No TestSite running. Client build, then `CI=true dotnet build UBookIt.slnx -c Release
      --no-incremental`: 0 warnings, 0 errors.
- [ ] 4.2 Suites, 0 skipped: client 391, integration 222, rendering 1211. Unit 2575 plus the new
      tests, with the count stated.
- [ ] 4.3 The audit exits 0. Pack with `CI=true`, and compare the nuspecs to the `release-17-8-0`
      pack. Verify: the only differences are the `Umbraco.Cms.*` ceilings, `-0` → `-0.0`.
- [ ] 4.4 `openspec validate --all --strict` after the last commit.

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
