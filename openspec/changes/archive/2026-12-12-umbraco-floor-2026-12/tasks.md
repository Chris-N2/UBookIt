## 1. Toolchain and dependencies on `main` (branch `umbraco-floor-2026-12`)

- [x] 1.1 `global.json`: `sdk.version` `10.0.300` → `10.0.400`, keeping `rollForward: latestPatch`
      (design D5). Verify:
      - `dotnet --version` in the repo root prints a 10.0.4xx SDK;
      - `Assert-LineParity.ps1`'s own tests (`LineParityScriptTests`) are green.
      *(2026-12-12: `dotnet --version` in the root prints **10.0.405**. Before the change it
      failed with "SDK not found" (exit 155). The parity tests are run with the unit suite in 4.1.)*
- [x] 1.2 `Directory.Packages.props`: every `Umbraco.Cms*` range → `[17.8.3,18.0.0-0)`, with the
      comments updated. Add `Microsoft.Bcl.Cryptography` 10.0.16 with a comment giving the advisory,
      the path (`Microsoft.IdentityModel.Tokens`) and the EXIT (design D4). EF Core stays 10.0.12.
      Verify: restore is clean (no NU1605); every `project.assets.json` holds exactly one
      `Umbraco.Cms*` version, 17.8.3.
      *(Restore exit 0, no NU1605. Every project that reaches Umbraco holds exactly 17.8.3; EF Core
      SqlServer is 10.0.12 wherever it appears. **Instrument note:** the first edit of this file was a
      multi-line string replace that silently matched nothing (CRLF against LF), so the
      `Bcl.Cryptography` entry was missing. Restore caught it with NU1010, and the entry was then
      added with the Edit tool and confirmed with `git diff`.)*
- [x] 1.3 `UBookIt.Persistence.csproj`: add the `Microsoft.Bcl.Cryptography` reference and
      `<FrameworkReference Include="Microsoft.AspNetCore.App" />`. `UBookIt.Web.csproj`: add the
      `Microsoft.Bcl.Cryptography` reference. Verify (design D4):
      - in every packable and test project's restored graph, `Microsoft.Bcl.Cryptography` resolves to
        10.0.16 wherever it appears (record the projects);
      - Persistence's `packagesToPrune` contains `Microsoft.Extensions.Identity.Core`, and its graph
        no longer holds that package;
      - the audit (`scripts/ci/Assert-NoVulnerablePackages.ps1`) exits 0 with **0 accepted** findings
        (record the summary line).
      *(From each `project.assets.json`: `Bcl.Cryptography` **10.0.16** in UBookIt, Backoffice,
      Persistence, Web, the TestSite and all four test projects; Core has none. `Identity.Core` is
      in no graph, and it is in every one of those projects' `packagesToPrune`.
      **Found at apply, beyond the design:** `UBookIt.Tests.Integration` still restored
      `Identity.Core` 10.0.12 (GHSA-47j5, and the high GHSA-fq9x), because it references only Core
      and Persistence and had no shared framework of its own. A framework reference does not make a
      referencing project prune. It got `<FrameworkReference Include="Microsoft.AspNetCore.App" />`,
      the same reasoning as Persistence, since it hosts Persistence as a site does. Design D4 is
      amended to say so.
      Audit: `audited 10 project(s) in UBookIt.slnx (Debug, Release); 0 finding(s) accepted by a
      suppression` / `No known advisories in the graph.`, exit 0.)*
- [x] 1.4 `<NoWarn>$(NoWarn);NU5104</NoWarn>` in `UBookIt.Backoffice.csproj`,
      `UBookIt.Persistence.csproj` and `UBookIt.Web.csproj`, each with a comment naming the
      `-0` ceiling and the replacement guard (design D3). Verify: `dotnet pack -c Release` with
      `CI=true` succeeds, and the packed nuspecs carry `[17.8.3, 18.0.0-0)`.
      *(Client built first, then `dotnet pack UBookIt.slnx -c Release` with `CI=true`: exit 0, no
      warnings, five packages. Every Umbraco dependency in Backoffice, Persistence and Web reads
      `[17.8.3, 18.0.0-0)`. The full comparison with 17.7.1 is in 4.3.)*

## 2. Guards on `main`

- [x] 2.1 `PackageCompositionTests.The_bound_admits_this_major_and_excludes_the_next` expects
      `{major+1}.0.0-0`. Rewrite `CeilingFault` and `A_wrong_ceiling_is_explained_in_the_direction_it_is_wrong`
      per design D2's table, with a new "release" branch. Each case asserts its own text and the
      absence of every other branch's text. Correct the remarks that describe a prerelease ceiling as
      a fault. Verify:
      - green against the packed 1.4 output;
      - packing with one range's ceiling put back to `18.0.0` turns the guard red, with the
        release-ceiling explanation; then revert.      *(`PackageCompositionTests`: **47 passed** (the theory grew from 11 to 16 cases, and
      `A_dependency_version_is_read_as_its_bounds` adds 6). Mutation A, with Persistence's EFCore range
      back at `[17.8.3,18.0.0)`: exactly 1 red, `The_bound_admits_this_major_and_excludes_the_next`:
      "`…stops at '18.0.0', not '18.0.0-0'. A release ceiling admits every Umbraco 18.0.0 prerelease,
      because a prerelease comes before its release in version order…`". Reverted; `git diff` of the
      file is empty.)*
- [x] 2.2 Add the stable-package guard (design D3, spec scenario *A stable package requires no
      prerelease*) to `PackageCompositionTests`. Verify:
      - green;
      - a floor changed to a prerelease (e.g. `[17.8.3-rc,18.0.0-0)` in `Directory.Packages.props`)
        turns it red, naming the package and dependency; then revert;
      - a prerelease upper bound on a non-Umbraco dependency (e.g. `Microsoft.Bcl.Cryptography`
        `[10.0.16,11.0.0-0)`) turns it red; then revert. Confirm each revert by comparing the file.
      *(Green. The mutations ran **without `CI=true`**. QA round 1 found that under `CI=true`
      mutation B fails the restore first: NU1603 becomes an error, because no `17.8.3-rc` exists. The
      failed pack then gives 3 or more reds. A prerelease floor that does exist (e.g. `17.9.0-rc`)
      restores under CI, and then this guard is what catches it. Mutation B, with EFCore at `[17.8.3-rc,18.0.0-0)`: exactly 1 red,
      `A_stable_package_requires_no_prerelease`: "`UBookIt.Persistence -> Umbraco.Cms.Persistence.EFCore
      '[17.8.3-rc, 18.0.0-0)' requires at least '17.8.3-rc', a prerelease.`" Mutation C, with
      `Bcl.Cryptography` at `[10.0.16,11.0.0-0)`: exactly 1 red, naming Persistence and Web: "`…is
      bounded by '11.0.0-0', a prerelease that is not the next Umbraco major's ceiling…`". Each was
      applied through a script that refuses to run if the file did not change, and each was reverted
      with `git checkout` and confirmed by `git diff --quiet`. **Design change at apply:** on a line
      whose declared version is a prerelease (v19 until its release change), the guard asserts that
      every packed package is a prerelease instead of passing over nothing. D3 is amended.)*

## 3. Documentation on `main`

- [x] 3.1 `README.md` and `docs/getting-started.md`: the floor is 17.8.3 in every phrasing. The
      *Requirements* rows no longer say a prerelease of Umbraco 18 is not refused; they say the
      packages refuse Umbraco 18, its prereleases included (design D6). Verify:
      - `UmbracoFloorDocumentationTests` is green;
      - a grep of README and `docs/` finds no `17.8.0` stated as the floor and no "is not refused" /
        "do not refuse" about prereleases;
      - `DocumentationLinkTests` is green.
      *(Both test classes are in the full unit run, which passed 2575/2575 (4.1). Grep for
      `17\.8\.0|is not refused|do not refuse|does not refuse|not yet refuse` over README and `docs/`:
      one hit, `publishing.md:156`, "when Umbraco 17.8.0 and 18.3.0 moved to ImageSharp 3.2.0". That is
      history, not a floor, and stays.)*
- [x] 3.2 `docs/publishing.md`: the SDK band is 10.0.4xx on `main` and `dev/v18` (design D5). Verify:
      the publishing-runbook guards are green.
      *(In the same 2575/2575 run. The sentence added states what was observed on the maintainer's
      machine (only a 10.0.4xx SDK, and no 10.0.3xx SDK carrying runtime 10.0.16), not a claim about
      why.)*

- [x] 3.3 Guarantee diff for the MODIFIED requirement *The package declares which Umbraco majors it
      accepts* (`packaging`), against `openspec/specs/packaging/spec.md`, per CLAUDE.md's rule for a
      wholesale replacement. Verify: every SHALL and scenario is classified.
      *(Added at apply, after `ChangeDeltaIntegrityTests.Every_modified_requirement_is_named_in_its_change_tasks`
      failed because no task named the requirement. Diffed with `diff` over the two blocks, CR
      stripped. The result:
      - **SHALL 1**, "every `Umbraco.Cms.*` dependency … SHALL carry an upper bound excluding the
        next Umbraco major": **superseded by a stronger claim**, "…, its prereleases included".
        Everything it admitted before, it still admits.
      - **SHALL 2**, "that bound SHALL be present in the packed nuspec": **carried**, word for word.
      - **Scenarios carried word for word:** *An unbounded Umbraco dependency fails*; *The bound is
        read from the packed nuspec*; *The bound excludes the next major and admits its own*; *A
        uBookIt package's own dependencies are not bounded by this*; *The newest version of each line
        tells a resolver which line it is*.
      - **The prose carried word for word:** the minimum paragraph, the two-lines paragraph, the
        past-tense paragraph, the restriction paragraph and the retrofit paragraph.
      - **Added:** the prerelease-ordering paragraph; the NU5104 paragraph with two new SHALLs (a
        stable package SHALL NOT require a prerelease; the suite SHALL check it); and the scenarios
        *The bound excludes the next major's prereleases* and *A stable package requires no
        prerelease*.
      - **Dropped:** nothing.)*

## 4. Verify `main`

- [x] 4.1 The floor-raise checklist:
      - build the client first, then a clean `--no-incremental` Release build on SDK 10.0.405: 0
        warnings, 0 errors;
      - the four suites, separately and in order: client, unit, integration, rendering, against the
        baselines (client 391, unit 2563, integration 222, rendering 1211) plus this change's delta;
      - the TestSite on Umbraco 17.8.3: `npm run generate-client` against it, read the diff (expected
        empty ignoring CR), and restore the working copy;
      - `dotnet ef migrations has-pending-model-changes`: none;
      - the audit exits 0 with 0 accepted findings.

      Verify: each result recorded here.
      *(2026-12-12, SDK 10.0.405:
      - client build, then `dotnet build UBookIt.slnx -c Release --no-incremental` with `CI=true`:
        0 warnings, 0 errors.
      - Suites: client **391** passed (19 files); unit **2575** passed, 0 skipped (2563 + 12: the
        ceiling theory's new cases, `A_stable_package_requires_no_prerelease`, and the `Bounds` theory).
        The first unit run failed one test, `ChangeDeltaIntegrityTests.Every_modified_requirement_is_named_in_its_change_tasks`,
        which 3.3 answers; the rerun was 2575/2575. Integration **222**, rendering **1211**, both
        unchanged.
      - TestSite: `Umbraco.Core.dll` ProductVersion `17.8.3+fd9db39`. It booted with no upgrade step
        and no ERR/FTL lines. `/` → 200; the backoffice swagger document → 200.
        `npm run generate-client` rewrote 16 files; `git diff --ignore-cr-at-eol --quiet` over
        `src/api` exited 0, so they are identical ignoring CR. Working copy restored.
      - `dotnet ef migrations has-pending-model-changes`: "No changes have been made to the model
        since the last migration."
      - Audit (`-Target UBookIt.slnx`): 10 projects, Debug and Release; 0 findings accepted by a
        suppression; "No known advisories in the graph"; exit 0.)*
- [x] 4.2 Live pass on the TestSite, running 17.8.3, in Chrome: the section and all its views load;
      a booking is placed on the front end and found on the Bookings screen; no uBookIt console
      errors. Verify: the observations recorded, with the booking reference.
      *(Completed 2026-12-12, 12:27–12:29, Chrome connected, Chris signed in. The uBookIt section
      opened. Resources, Services, Closures, Settings and Bookings each rendered their content.
      Find `F8S3VRSV` returned 1 of 1: Dec 21 2026, 10:00–11:00 AM, Floor Check 17, DBO Granted,
      Booked directly, Confirmed. Console tracking was on from before the sign-in page loaded, and
      nothing came from uBookIt. The page logged:
      - `[UmbAuthClient] Token request failed: 400` (Umbraco's auth code, before sign-in: the tab
        still held the previous site's session);
      - a UUI warning that the sign-in page's `forgot-password` button has no `label`;
      - SignalR connection info lines.)*
      *(Earlier, partial, 2026-12-12. **Done:** on the 17.8.3 TestSite, the delivery API answered discovery
      (`GET resources`, 35 items) and slots (`DBO Granted`, 2026-12-21), and
      `POST /umbraco/ubookit/api/v1/bookings` placed reference **`F8S3VRSV`** (HTTP 200,
      `Confirmed`, 10:00–11:00 UTC). **Not done:** the backoffice half. The Chrome extension was not
      connected, so neither the section's views nor the Bookings screen were opened, and no console
      was read. Finding `F8S3VRSV` on the Bookings screen is outstanding.)*
- [x] 4.3 Pack Release with `CI=true` and compare each nuspec with nuget.org's `17.7.1` one, parsed as
      XML. Verify: the only differences are the Umbraco ranges (both ends),
      `Microsoft.Bcl.Cryptography` 10.0.16 on Persistence and Web, and the framework reference on
      Persistence (record the diff).
      *(Packed with `CI=true`: exit 0, no warnings. `nuspec-diff.py` (it parses the XML and compares
      `(kind, tfm, id, range, exclude)` tuples) against the published 17.7.1:
      - `UBookIt`, `UBookIt.Core`: no difference.
      - `UBookIt.Backoffice`: the 4 `Umbraco.Cms.*` dependencies `[17.8.0, 18.0.0)` → `[17.8.3, 18.0.0-0)`.
      - `UBookIt.Persistence`: `Umbraco.Cms.Persistence.EFCore` likewise; **added**
        `Microsoft.Bcl.Cryptography` `10.0.16` and framework reference `Microsoft.AspNetCore.App`.
      - `UBookIt.Web`: its 2 `Umbraco.Cms.*` dependencies likewise; **added** `Microsoft.Bcl.Cryptography` `10.0.16`.
      Nothing else differs.)*
- [x] 4.4 `openspec validate --all --strict` after the last commit. Verify: all pass.
      *(Run on each of the three branches after the commit that records 5.x and 6.x (main
      `37be3a6`, v18 `0ab049a`, v19 `9d8b20d`): "Totals: 28 passed, 0 failed (28 items)" on each.
      QA round 1 measured the same. Rerun after the round-1 fix commit: see 7.1.)*

## 5. Port to `dev/v18` (branch `umbraco-floor-2026-12-v18`, worktree `..\uBookIt-v18`)

- [x] 5.1 Branch from `dev/v18` with no upstream. Cherry-pick the change folder and the guard,
      NU5104, csproj and `global.json` commits. Redo by hand:
      - the ranges `[18.3.3,19.0.0-0)`; `Bcl.Cryptography` 10.0.16; EF Core and OpenApi stay 10.0.12;
      - README and *Getting started* in v18's wording: floor 18.3.3; the packages now refuse Umbraco 19
        and its release candidates, while 18.6.1 and earlier do not; the bare-install sentences say
        that without the version a 19.x is chosen and the restore fails, because it requires .NET 11
        (design D6).

      Verify: as 1.1–1.4, 2.1–2.2 and 3.1, at 18.3.3.
      *(Restore on SDK 10.0.405: exit 0. Per-project assets: every project except Core on
      Umbraco 18.3.3 and Bcl 10.0.16; `Identity.Core` pruned everywhere; EF 10.0.12. The guards are
      green in the unit run (5.2). Docs grep for `18\.3\.0|is not refused|do not refuse|does not refuse|not yet refuse|10\.0\.3`:
      `getting-started.md:14` is the intended "18.6.1 and earlier do not refuse" caveat;
      `publishing.md:156` is the ImageSharp history; `publishing.md:171` is the new SDK-band sentence.
      The guard mutations were run on `main` only. The guard code is the same cherry-pick, and
      `ExpectedCeiling` derives the major from the declared version.)*
- [x] 5.2 Run 4.1–4.4 on v18, at v18's baselines (unit 2557) plus the delta, against nuget.org's
      `18.6.1` nuspecs (OpenApi unchanged). The live pass uses an 18.3.3 TestSite. Verify: each
      result recorded.
      *(2026-12-12:
      - Client build, then a clean Release build with `CI=true`: 0 warnings, 0 errors.
      - Suites: client **391**; unit **2569** (2557 + 12); integration **222**; rendering **1211**.
        All passed, 0 skipped.
      - Audit: 10 projects, 0 suppressed, "No known advisories in the graph", exit 0.
      - Pack: exit 0. The nuspec diff against the published 18.6.1 has the same shape as 4.3:
        - every `Umbraco.Cms.*` range goes from `[18.3.0, 19.0.0)` to `[18.3.3, 19.0.0-0)`;
        - Persistence and Web add `Microsoft.Bcl.Cryptography` `10.0.16`, and Persistence adds the
          `Microsoft.AspNetCore.App` framework reference;
        - `UBookIt` and `UBookIt.Core` are unchanged; nothing else differs.
      - TestSite: `Umbraco.Core` is `18.3.3+0936927`, with 0 ERR/FTL lines; `/` returns 200.
        `generate-client` matches ignoring CR (diff exit 0), and the copy was restored. No pending
        model changes.
      - Delivery placement: **`8RZ6RCHV`**, Confirmed.
      - Backoffice half (12:22–12:27, Chris signed in): all five views rendered. Find `8RZ6RCHV`
        returned 1 of 1 (Dec 21 2026, 12:00–1:00 PM, Floor Check 18, Confirmed). No uBookIt console
        messages; the only error was the same pre-sign-in `[UmbAuthClient] Token request failed: 400`.
      4.4: see 4.4.)*

## 6. Port to `dev/v19` (branch `umbraco-floor-2026-12-v19`, worktree `..\uBookIt-v19`)

- [x] 6.1 Branch from `dev/v19` with no upstream. Cherry-pick the change folder and the guard,
      NU5104 and csproj commits; **not** `global.json` (11.0.100 stays). Redo by hand:
      - the ranges `[19.0.0,20.0.0-0)`; `Bcl.Cryptography` 11.0.1; EF Core (`SqlServer`, `Design`) and
        `Microsoft.AspNetCore.OpenApi` 11.0.0 → 11.0.1;
      - README and *Getting started*: floor 19.0.0; `--version "19.*"`; the prerelease explanations and
        the release-candidate bare-install warnings removed; the ceiling caveat as on the other lines;
        the comment in `PackageCompositionTests` about 19 becoming the newest stable checked against
        the new state (design D6).

      Verify: as 1.2–1.4, 2.1–2.2 and 3.1 at 19.0.0. `UmbracoFloorDocumentationTests` now expects
      `19.*`, and its prerelease-floor cases still pass. `Identity.Core` resolves to 11.0.1 or is
      pruned. The guard from 2.2 takes its prerelease branch on v19, because the declared version stays
      `19.0.0-rc1` until the release change: it asserts that every packed package is a prerelease
      (design D3, as amended at apply). Its stable branch reaches v19 with the `19.0.0` bump.
      *(Restore on SDK 11.0.101: exit 0. Every project except Core is on Umbraco 19.0.0, Bcl 11.0.1
      and EF 11.0.1, with `Identity.Core` pruned everywhere. README and *Getting started* rewritten:
      floor 19.0.0, `--version "19.*"`, and the rc explanations removed. The tag-pinned
      `blob/19.0.0-rc1/` links are kept, and the release change moves them.
      Docs grep for `19\.0\.0-rc1 or later|below 19\.0\.0-rc1|19\.\*-\*|not yet refuse|do not refuse|release candidate`
      finds:
      - the two new refusal rows;
      - `publishing.md:253`, `19.*-*` in the prerelease-publishing section, which is conditional
        ("while a line's floor is a prerelease") and stays true;
      - `publishing.md:419`, a different sense of "release candidate".
      The `PackageCompositionTests` comment ("Once 19 is the newest stable, every bare install on an
      Umbraco 18 site would do that") justifies the placeholder `lib/` folder. It is still true, and
      unchanged.)*
- [x] 6.2 Run 4.1–4.4 on v19, at v19's baselines (unit 2570) plus the delta, against nuget.org's
      `19.0.0-rc1` nuspecs. The live pass uses a 19.0.0 TestSite, on the v19 TestSite's own secrets id
      and database. Verify: each result recorded.
      *(2026-12-12:
      - Clean Release build with `CI=true`: 0 warnings, 0 errors.
      - Suites: client **391**; unit **2582** (2570 + 12); integration **222**; rendering **1211**.
        All passed, 0 skipped.
      - Audit: 10 projects, 0 suppressed, no advisories, exit 0.
      - Pack: exit 0. The nuspec diff against the published 19.0.0-rc1:
        - every `Umbraco.Cms.*` range goes from `[19.0.0-rc1, 20.0.0)` to `[19.0.0, 20.0.0-0)`;
        - `Microsoft.AspNetCore.OpenApi` goes from 11.0.0 to 11.0.1 (Backoffice, Web), and
          `Microsoft.EntityFrameworkCore.SqlServer` likewise (Persistence);
        - `Microsoft.Bcl.Cryptography` `11.0.1` is added (Persistence, Web), and the
          `Microsoft.AspNetCore.App` framework reference (Persistence);
        - `UBookIt` and `UBookIt.Core` are unchanged; nothing else differs.
      - TestSite (`UserSecretsId` `80f44b82-…`, its own): `Umbraco.Core` is `19.0.0+06aa5d9`. Umbraco's
        unattended upgrade from rc1 logged "Upgrade completed!", with 0 ERR/FTL lines; `/` returns 200.
        `generate-client` matches ignoring CR, and the copy was restored. No pending model changes.
      - Delivery placement: **`CPT3JGJ5`**, Confirmed.
      - Backoffice half (12:18–12:21, Chris signed in, Umbraco 19.0.0, with the client compiled
        against `^19.0.0-rc1`): all five views rendered, both on the first pass and again on a pass
        after a reload with console tracking on. Find `CPT3JGJ5` returned 1 of 1 (Dec 21 2026,
        2:00–3:00 PM, Floor Check 19, Confirmed). The console held SignalR info lines only: no
        errors, no warnings.)*

## 7. QA, merge, archive

- [x] 7.1 QA in a fresh subagent: one reviewer covering all three branches, reused across rounds.
      Hand over the claims (builds, test counts, audit output, nuspec diffs, guard mutations, live
      observations) for it to verify, not trust. Allow reverted mutations. Treat each round's fixes as
      new code. Verify: APPROVE.
      *(Round 1: REJECT.
      - #1 MAJOR: the backoffice live pass was missing.
      - #2: v19 had dropped D6's ceiling caveat.
      - #3: main's "only the newest" wording would go stale.
      - #4: a v19 comment was carried from main.
      - #5, #6: record nits.
      #2–#6 were fixed in main `440916b`/`f67f57b`, v18 `3896b4b` and v19 `81ec08d`.

      Round 2: REJECT, held only by #1. All the round-1 fixes were accepted. QA measured an unpruned
      v19 restore: `Identity.Core` 11.0.1, which is not vulnerable. QA also proved by mutation that
      the audit fires when the framework reference is missing.
      Folded in: "does not work" → "not built for that Umbraco and not supported there" on main and
      v19 (unobserved cases), and GHSA-fq9x named in the Persistence comment. Commits: main
      `3166170`/`e05520f`, v18 `28279ff`, v19 `9f1330b`. After that: main and v19 rebuilt at 0/0; unit
      2575 and 2582; validate 28/28 on all three.
      #1 is answered by 4.2, 5.2 and 6.2.

      Round 3: **APPROVE**, at main `95a5d29`, v18 `544f5e1`, v19 `49b9193`.
      - QA accepted the backoffice pass on the record. On main's running 17.8.3 site it confirmed
        `F8S3VRSV` server-side: the DBO Granted slots on 2026-12-21 have a gap from 09:15 to 10:45.
      - Re-verified: builds at 0/0 on main and v19; unit 2575, 2569 and 2582; audit clean; validate
        28/28.
      - One optional cosmetic nit: `GHSA-fq9x` is not spelled in full. Left as it is.)*
- [x] 7.2 Push the three branches and open PRs; merge each once its CI is green and QA has approved.
      Verify: PR numbers, run IDs and merge SHAs recorded.
      *(2026-12-12. Each PR ran two `verify` jobs, and all passed:
      - **#86 → `main`:** runs 48974966131 and 48974969683; merged as `aba4544`.
      - **#87 → `dev/v18`:** runs 48974972794 and 48974977221; merged as `a7ada75`.
      - **#88 → `dev/v19`:** runs 48974978272 and 48974981886; merged as `318cd89`.
      Merge commits, without `--delete-branch`, because the heads were checked out in worktrees.)*
- [x] 7.3 Run the `audit` workflow on demand after all three merge. Verify: green on every line, with
      no `Accepted advisory` notices; run ID recorded.
      *(Run 48975431096 (workflow_dispatch on `main`): `lines`, `audit (main)`, `audit (dev/v18)` and
      `audit (dev/v19)` all succeeded. Each line's local audit had already reported 0 findings
      accepted by a suppression.)*
- [x] 7.4 Archive on each line, after an outward search of `openspec/specs`, README and `docs/` for
      any sentence the change falsifies (`17.8.0`, `18.3.0`, `19.0.0-rc1` as floors; "not refused";
      `19.*-*`; `10.0.3`). Verify: `openspec validate --all --strict` passes on each line, and the
      search result is recorded.
      *(Searched on `main` with the patterns above, plus `20.0.0)`, `19.0.0)`, `18.0.0)`, and a second
      pass for version literals, `.0.0-0`, `sdk.version` and "feature band" in `openspec/specs`. Every
      hit is one of:
      - an example: `release-publishing`'s `19.0.0-rc1` tag scenarios; `publishing.md` 178/186/244/248;
      - history: `publishing.md:156`, ImageSharp;
      - this change's own text: `publishing.md:171`; `packaging` 1010–1041, the modified
        requirement's carried paragraphs;
      - an unrelated sense of the words: `delivery-api`'s "absent, not refused"; `bookings`' "after
        17.0.0".
      The continuous-integration toolchain requirement names no band value. Nothing outside the
      change is falsified. README and `docs/` were already searched in 3.1, 5.1 and 6.1. Each line
      is archived on its own closeout branch.)*
- [ ] 7.5 Then the release changes, **17.8.0 / 18.7.0 / 19.0.0**, with 19.0.0 published no later than
      18.7.0. Their changelogs owe: the four Umbraco advisories and the new floors; the
      `Bcl.Cryptography` declaration; that sites must run .NET runtime **10.0.16 / 11.0.1** or later
      (GHSA-xgmw-vgg5-rr4v, critical, and the pruned-package advisories); the ceiling and what it now
      refuses. Check how nuget.org displays the `-0` range.
