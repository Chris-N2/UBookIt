## Context

See proposal.md, *Why*, for the motivation. The facts that shape the approach (all measured or read
on 2026-12-12):

- **Ranges today:** `[17.8.0,18.0.0)` on `main`, `[18.3.0,19.0.0)` on `dev/v18`, and
  `[19.0.0-rc1,20.0.0)` on `dev/v19`. EF Core and v18's `Microsoft.AspNetCore.OpenApi` are pinned
  exactly at 10.0.12; v19 pins EF Core and OpenApi at 11.0.0.
- **What Umbraco's nuspecs require:**
  - 17.8.3 and 18.3.3 require EF Core SqlServer 10.0.12, and 18.3.3 requires OpenApi 10.0.12. So
    the 17 and 18 pins do not move.
  - 19.0.0 requires EF Core and OpenApi **11.0.1**, so v19's pins must move, or restore fails with
    NU1605.
- **The project graph:** `UBookIt → UBookIt.Backoffice → UBookIt.Persistence → UBookIt.Core`, and
  `UBookIt → UBookIt.Web → UBookIt.Core`.
  - `UBookIt`, Backoffice and Web reference `Microsoft.AspNetCore.App`; Persistence and Core do not.
  - Only Backoffice, Persistence and Web declare `Umbraco.Cms*` packages.
- **Where the advisories are**, from `dotnet list package --vulnerable --include-transitive` in
  scratch worktrees, at today's floors and at the proposed ones:
  - `Microsoft.Bcl.Cryptography` 10.0.2 (high) is in `UBookIt`, Backoffice, Persistence, Web and the
    TestSite, on every line. It comes through `Microsoft.IdentityModel.Tokens`, it is not in the
    SDK's prune list, and no IdentityModel release asks for a fixed version. Core is clean.
  - `Microsoft.Extensions.Identity.Core` (moderate) is in Persistence only: 10.0.12 on 17 / 18 and
    11.0.0 on v19 today, and 11.0.1, which is fixed, at Umbraco 19.0.0. The other projects prune it.
- **NU5104 refuses a prerelease upper bound.** A stable package packed with `[17.8.3,18.0.0-0)`
  fails with `error NU5104: Warning As Error: A stable release of a package should not have a
  prerelease dependency`. With NU5104 suppressed, the nuspec carries `[17.8.3, 18.0.0-0)`. CI sets
  `TreatWarningsAsErrors` (`Directory.Build.props`, when `CI` or `TF_BUILD` is true), so `ci.yml`
  and `publish.yml` would both fail.
- **The SDK:** the machine has 10.0.405 and 11.0.101. .NET 10.0.16 (2026-12-08) ships SDKs 10.0.405
  and 10.0.116, and no 10.0.3xx. `global.json` pins `10.0.300` with `latestPatch` on `main` and
  `dev/v18`, and `11.0.100` with `latestPatch` on `dev/v19`. `actions/setup-dotnet`, at the pinned
  SHA, turns `latestPatch` into `10.0.3xx`.
- **Line parity** compares `.github`, `scripts/ci`, `global.json` minus `sdk.version`, and
  `Directory.Build.props` minus `<Version>`.

## Goals / Non-Goals

**Goals:**
- Each line's packed nuspecs: the new floor and the `-0` ceiling on every Umbraco range;
  `Microsoft.Bcl.Cryptography` on Persistence and Web; a `Microsoft.AspNetCore.App` framework
  reference on Persistence; on v19, EF Core and OpenApi 11.0.1. Nothing else differs from the last
  release's artifacts.
- The audit exits 0 with no accepted findings on every line, proved from each line's own restore
  graph.
- A stable package still cannot require a prerelease, now guarded by the suite instead of by NU5104.
- `main` and `dev/v18` build on a machine that has only the 10.0.4xx SDK.

**Non-Goals:**
- Changing the audit script or the parity script.
- The version bumps and changelogs (the release changes).

## Decisions

### D1. Floors 17.8.3 / 18.3.3 / 19.0.0

Chris chose 17.8.3 / 18.3.3 over 17.9.0 / 18.4.0 on 2026-12-12. They are the lowest releases that
fix all four Umbraco advisories, and a site should not have to take an Umbraco minor because of
uBookIt. Neither changes our EF Core or OpenApi pins.

19.0.0 is the only choice on the 19 line: stable, and carrying the fixes from rc4.

### D2. The ceiling is `{major+1}.0.0-0`, and the guard expects exactly that

`-0` is the lowest prerelease label SemVer allows, since a numeric identifier sorts before any
alphanumeric one. So `X.0.0-0` sorts below every prerelease of `X.0.0`, and an exclusive bound there
excludes them all while admitting every `X-1` version.

`The_bound_admits_this_major_and_excludes_the_next` keeps its shape: string equality against an
expected ceiling, now `$"{major + 1}.0.0-0"`. `CeilingFault`, which only chooses the explanation,
is rewritten around that expected value. Its cases are:

| Ceiling (line 17) | Explanation |
|---|---|
| `18.0.0`, `18.0`, `18.0.0.0` | the release ceiling: it admits every Umbraco 18.0.0 prerelease, which sort below it. The last release's form, and the defect this change fixes. |
| `18.0.0-rc`, `18.0.0-beta.1` | another prerelease of 18.0.0: it admits the 18.0.0 prereleases that sort below it. |
| `18.0-0`, `18.0.0.0-0` | `18.0.0-0` spelled differently. |
| `17.7.0`, `17.7.0-rc`, `16.0.0` | below: refuses Umbraco 17 releases this line supports. |
| `19.0.0`, `18.0.1`, `18.0.0.1` | above: admits Umbraco 18 or later. |
| `eighteen`, `18.x` | not comparable. |

The theory keeps its discipline: each case asserts its own text **and the absence of every other
branch's text**. A "release" branch is new, because the release ceiling was the expected value until
now and so never needed an explanation.

*Alternative rejected:* a numeric ceiling such as `[17.8.3,17.999999]`. It avoids NU5104, but it
puts an invented version on nuget.org and the Marketplace, and it means less than `18.0.0-0`.

### D3. NU5104 is suppressed in the three projects with Umbraco ranges, and the suite checks what it checked

`<NoWarn>$(NoWarn);NU5104</NoWarn>` goes in Backoffice, Persistence and Web, each with a comment
naming the ceiling and the replacement guard. It follows the existing `NU5128` suppression in
`UBookIt.csproj`.

- **Not in `Directory.Build.props`.** That file is parity-checked, so a change there would have to
  land on all three lines in step. It would also suppress the check for `UBookIt` and Core, which
  have no reason to.
- **Not `WarningsNotAsErrors`.** NU5104 would still print a warning on every CI pack, against a
  ceiling that is deliberate, and the zero-warning baseline would end.

**The replacement guard**, in `PackageCompositionTests` (spec scenario *A stable package requires no
prerelease*). For each packed package whose own version has no `-`, and for every dependency:
- its lower bound has no `-`;
- its upper bound, if any, has no `-`, unless it is an `Umbraco.Cms*` dependency whose upper bound
  is exactly the expected ceiling (D2).

It fails naming the package and the dependency. It runs over every packed package, so `UBookIt` and
Core are covered too, although they keep NU5104.

**Amended at apply: on a prerelease line.** `dev/v19` declares `19.0.0-rc1` until its release change, and a
prerelease package may depend on prereleases, so there is no stable package to check. Rather than
pass over nothing, the guard then asserts that every packed package is a prerelease. The full check
takes over when the declared version is stable.

*Can it fire?* At apply, change one floor to a prerelease (for example `[17.8.3-rc,18.0.0-0)`), see
the guard go red, then revert. Separately, a stable pack with a hand-written prerelease ceiling on a
non-Umbraco dependency should go red as well.

### D4. `Microsoft.Bcl.Cryptography` is declared by Persistence and Web; Persistence gains the shared framework

Per *A shipped package declares the fix for an advisory its host cannot yet supply*:
- **Persistence and Web** each reach the package through their own Umbraco dependencies.
  Backoffice and `UBookIt` reach it through them, so they do not declare it again (no repeat along
  a path).
- **Versions:** 10.0.16 on 17 / 18, 11.0.1 on 19. On v19 that matches the .NET 11 family the line
  targets; both are fixed versions.
- The `PackageVersion` entry's comment carries an **EXIT**: remove it once an Umbraco release within
  the line's range depends on a fixed version. Today none does, because `Microsoft.IdentityModel.Tokens`
  8.25.0 still asks for 10.0.2.

**Persistence gains `<FrameworkReference Include="Microsoft.AspNetCore.App" />` on all three lines.**
On 17 / 18 that is what the requirement's prune clause demands for `Identity.Core`. On v19 nothing
vulnerable reaches it at 19.0.0, but the reference is added there too:
- the source then reads the same on every line;
- every Umbraco site references that framework, so the reference costs a site nothing;
- it means the next pruned-package advisory needs no change here.

Like the earlier framework references (`crypto-advisories-2026-10` D6), it is permanent. Core stays
framework-free.

**Amended at apply: `UBookIt.Tests.Integration` gets the same reference.** It references only Core
and Persistence, and a referenced project's framework reference does not make the referencing
project prune. So after Persistence was fixed, this test project still restored `Identity.Core`
10.0.12, and the audit, which covers test projects, failed on it. The project hosts Persistence as a
site does, so it now restores as one does. `UBookIt.Tests`, the Rendering suite and the ThemeFixture
already had the reference.

*Proof at apply* comes from each project's restore graph (`project.assets.json` or `dotnet list`),
not from the nuspecs:
- `Bcl.Cryptography` resolves to the fixed version wherever it appears;
- Persistence's prune list contains `Microsoft.Extensions.Identity.Core`;
- the audit exits 0 with no accepted findings.

### D5. `global.json`: move the band to 10.0.4xx and keep `latestPatch`

`sdk.version` becomes `10.0.400` on `main` and `dev/v18`. `rollForward` stays `latestPatch`, and
`dev/v19` is untouched. `sdk.version` is the one value line parity exempts, so each line can merge
on its own.

**Why not `latestFeature`** (considered, because it would survive the next band being removed from
the machine): *The toolchain is pinned* (`continuous-integration`) requires that **CI and a local
build use an SDK from the same pinned feature band**. With `latestFeature`, CI installs the newest
band and a local build uses whichever band is installed, so a new band's analyzers could fail CI and
not a local build. That is exactly the drift the requirement exists to stop. Keeping the band pinned
fails loudly when the band is missing ("the build refuses to start"), which the scenario accepts.
Changing it would be a spec change and a three-line parity change; this is neither.

**What it changes:** CI installs 10.0.4xx (today 10.0.405, with runtime 10.0.16). So CI now runs on
the patched runtime, which settles the deferred observation that CI tested on an older runtime than
the one the changelogs ask sites to use. `docs/publishing.md` names the band ("10.0.3xx on `main`")
and is corrected.

*Risk:* a new band can bring new analyzer warnings, and CI treats them as errors. The clean
`--no-incremental` Release build at apply is run on 10.0.405, which is the check.

### D6. The documentation

- **Floors:** each line's README and *Getting started* state the new floor in every phrasing the
  floor guard matches. `UmbracoFloorDocumentationTests` reads the floor from
  `Directory.Packages.props`, so it should pass without an edit.
- **Ceiling caveats (all lines):**
  - remove the sentences saying a prerelease of the next major is not refused;
  - say instead that the packages refuse the next major, its prereleases included;
  - on 18 and 19, keep the warning that versions **before** this release admit the next major's
    prereleases. That stays true for 18.6.1 and earlier, and a site can still be given one of
    those.
- **v18's bare-install sentences** (README and *Getting started*): written so they are true once
  uBookIt 19.0.0 is published. Without the version, the newest stable uBookIt is a 19.x, built for
  .NET 11, and the restore fails. The release changes publish 19.0.0 no later than 18.7.0.
- **v19:**
  - the commands read `--version "19.*"`;
  - the prerelease explanations go;
  - *Requirements* states 19.0.0;
  - the "bare install on a release candidate gets an 18.x" warning is replaced by the plain reason
    the version is needed: without it the newest uBookIt is chosen, which in time is for a later
    Umbraco. The README's tag-pinned links still say `19.0.0-rc1` until the release change moves
    them.
- **The floor guard's trap:** it reads every "below X.Y.Z" as a stated floor. Write "comes before
  the X.Y.Z release in version order" instead, as the 17.7.1 entries did.

### D7. Order: `main`, then ports to `dev/v18` and `dev/v19`

Same as `umbraco-floor-17-8`:
- apply and verify on `main` (branch `umbraco-floor-2026-12`);
- branch `umbraco-floor-2026-12-v18` and `umbraco-floor-2026-12-v19` from their lines, in their
  worktrees, with no upstream;
- cherry-pick the change folder, the guard and NU5104 commits, and the csproj declarations;
- redo by hand the ranges, the `Bcl.Cryptography` version and the docs, which differ per line.

One QA reviewer covers all three branches and is reused across rounds. No parity-checked path
changes on v19, and `global.json`'s change on 17 / 18 is to the exempt value, so the PRs may merge
in any order.

## Risks / Trade-offs

- **[The suppressed NU5104 hides a real prerelease dependency]** → D3's replacement guard, which
  must be seen to fire.
- **[`18.0.0-0` is misread by a tool other than NuGet]** → The nuspec is read by NuGet, by
  nuget.org's UI and by the Marketplace. The release changes check how nuget.org displays the
  range, and that a restore on an Umbraco 17.8.3 site resolves. *Accepted:* the Marketplace's
  "supports" summary may show the range literally.
- **[Umbraco 17.8.3 / 18.3.3 / 19.0.0 change the management API or migrations]** → The checklist
  regenerates the backoffice client against the running TestSite and reads the diff, checks for
  pending model changes, and does a live pass on each line.
- **[EF Core 11.0.1 on v19 changes generated migrations' model snapshot]** →
  `has-pending-model-changes` must report none.
- **[The 10.0.4xx band brings new warnings]** → D5; the clean Release build on 10.0.405.
- **[The v18 bare-install wording is false between the 18.7.0 and 19.0.0 publishes]** → The release
  changes publish 19.0.0 first, or on the same day.

## Migration Plan

No schema or data migration. A site gets the change by updating uBookIt, and NuGet raises its Umbraco
packages to the new floor. The README and *Getting started* say to upgrade `Umbraco.Cms` itself first.
Rollback is installing the previous uBookIt version, which brings back the lower floor and the
advisories.
