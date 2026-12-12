## Why

Umbraco released 17.8.3 / 18.3.3 on 2026-12-08, and 17.9.0 / 18.4.0 / **19.0.0** on 2026-12-10. Four
things since uBookIt's last releases (17.7.1 / 18.6.1 / 19.0.0-rc1, 2026-11-16) make a change on all
three lines necessary now:

- **Umbraco's own advisories cover our floors.** Our floors are 17.8.0 / 18.3.0, and four advisories
  published since then are vulnerable there:
  - GHSA-hc7g-c67f-wc4c (**high**): the Delivery API can return content protected with Public
    Access after protection is added to an ancestor. Vulnerable `<= 17.8.2`, `<= 18.3.2`.
  - GHSA-mh26-8rwf-43rv (**high**): external login auto-linking keeps a user or member whose
    sign-in `OnExternalLogin` refused. Same ranges.
  - GHSA-25pj-q9w9-69px (medium): output caching can serve Delivery API and website responses to
    callers who don't pass access checks. Same ranges.
  - GHSA-348f-9mg8-rhv4 (medium, 2026-11-17): sensitive member property values exposed through the
    Examine members index. Vulnerable `<= 17.8.1`, `<= 18.3.1`.

  17.8.3 / 18.3.3 fix all four (Umbraco's release notes, read 2026-12-12). The 19 line's floor is
  `19.0.0-rc1`; the 8 December fixes shipped in `19.0.0-rc4`, so they are in 19.0.0. As before, NuGet
  audit had not seen any of the four: they are on Umbraco's repository and had not reached the
  database it reads.
- **A high advisory is in every shipped package's graph, on every line, and no Umbraco release
  fixes it.** `Microsoft.Bcl.Cryptography` 10.0.2 (GHSA-jhxf-6qff-p2jg, high, 2026-12-10) arrives
  through `Microsoft.IdentityModel.Tokens`. Even that package's newest version (8.25.0) still asks for
  10.0.2. The fix is 10.0.16 / 11.0.1. The SDK does not prune it, and measured restores (2026-12-12)
  show it in `UBookIt`, `UBookIt.Backoffice`, `UBookIt.Persistence` and `UBookIt.Web` on all three
  lines, at today's floors and at 17.9.0 / 18.4.0 / 19.0.0 alike. *A shipped package declares the
  fix for an advisory its host cannot yet supply* therefore requires a declaration.
- **A moderate advisory reaches `UBookIt.Persistence` only because it lacks the shared framework.**
  `Microsoft.Extensions.Identity.Core` (GHSA-47j5-f64q-w7xc) is pruned from every project that
  references `Microsoft.AspNetCore.App`. `UBookIt.Persistence` is the one shipped project that does
  not, so its restore keeps 10.0.12 (17 / 18) where a site's would not. The same requirement says
  such a project declares the framework reference.
- **The scheduled audit will go red.** It last ran on 2026-12-07, before these advisories were
  published. Its next run is Monday 2026-12-14, and it will fail on all three lines until this
  merges.

Two earlier obligations are due now as well:

- **The ceiling admits the next major's prereleases** (QA, release-17-7-1 round 1). NuGet orders
  `19.0.0-rc1` before `19.0.0`, so `[18.3.0,19.0.0)` admits Umbraco 19's release candidates. A bare
  install on an Umbraco 19 RC site got an 18.x, which installed without complaint and did not work.
  The correct ceiling is `X.0.0-0`, and the guard that requires exactly `X.0.0` has to change with it.
  A changed range changes what a site resolves, so 17 and 18 need a minor anyway, and this is that
  minor.
- **The 19 line leaves its release candidate** now that Umbraco 19.0.0 is stable.

Also forced: this machine now has only SDK 10.0.405, and `global.json` on `main` and `dev/v18` pins
`10.0.300` with `latestPatch`, so **neither line builds locally**. CI installs 10.0.3xx, and no SDK
in that band carries the 10.0.16 runtime.

## What Changes

**All three lines** (`main` first, then ported to `dev/v18` and `dev/v19`):

- **Raise the Umbraco floor and exclude the next major's prereleases.** Every `Umbraco.Cms*` range
  becomes `[17.8.3,18.0.0-0)` / `[18.3.3,19.0.0-0)` / `[19.0.0,20.0.0-0)`.
- **Declare `Microsoft.Bcl.Cryptography`** at 10.0.16 (17 / 18) or 11.0.1 (19), from
  `UBookIt.Persistence` and `UBookIt.Web`. Those two are the uBookIt packages that bring it, and
  `UBookIt` and `UBookIt.Backoffice` reach it through them, so it is not repeated along a path.
- **Add `<FrameworkReference Include="Microsoft.AspNetCore.App" />` to `UBookIt.Persistence`**, so
  its restore prunes `Identity.Core` as a site's does.
- **Fix the ceiling guard.** `The_bound_admits_this_major_and_excludes_the_next` expects
  `{major+1}.0.0-0`. `CeilingFault`'s explanations, and the theory that checks them, are rewritten
  around that ceiling. Today's "prerelease" branch says a prerelease ceiling *admits* the next major's
  earlier prereleases, which is backwards for `-0`.
- **Turn off NU5104 in the three projects that declare Umbraco ranges, and guard what it guarded.**
  NuGet's pack check that a stable package names no prerelease dependency also reads upper bounds,
  so it refuses `X.0.0-0`; a spike on 2026-12-12 confirmed it. With warnings as errors in CI, every
  pack would fail. A new suite check, run on the packed nuspecs, keeps the guarantee: a stable
  package has no prerelease lower bound, and its only prerelease upper bound is the next-major
  ceiling.
- **Reword the caveats the ceiling fix makes false**, in the README and *Getting started* on each
  line: "a prerelease of Umbraco N+1 … is not refused", and its variants.
- **Raise the floors stated in the docs** (README, *Getting started*); the floor guard reads them
  against `Directory.Packages.props`.

**`main` and `dev/v18`:**

- **`global.json`'s `sdk.version` moves to `10.0.400`**, keeping `rollForward: latestPatch`. That is
  the only `global.json` value line parity exempts. `docs/publishing.md` names the band.
- EF Core and `Microsoft.AspNetCore.OpenApi` stay at 10.0.12, because 17.8.3 / 18.3.3 require
  nothing newer.

**`dev/v18` only:** the README and *Getting started* say a bare install gets an 18.x "today" and
fails "once" uBookIt 19.0.0 is released. Once uBookIt 19.0.0 is published, that has happened. Reword
them to state it as fact.

**`dev/v19` only, the 19.0.0-final obligations:**

- EF Core (`SqlServer`, `Design`) and `Microsoft.AspNetCore.OpenApi` 11.0.0 → **11.0.1**, which
  Umbraco 19.0.0 requires (NU1605 otherwise).
- The install command becomes `--version "19.*"` (the floor guard switches automatically when the
  floor has no `-`). The README's and *Getting started*'s prerelease explanations go, and so do the
  sentences about a bare install on an Umbraco 19 release candidate.

**Not breaking.** No public API change and no schema change. The higher floor raises a site's
Umbraco packages on install or update, which the advisories call for. The lower ceiling refuses
only prereleases of the next major, which this line never supported.

**No release is cut by this change.** Release changes follow, proposed as **17.8.0 / 18.7.0 /
19.0.0**: minors on 17 and 18, because the range a site resolves changes. Their changelogs owe:

- the four Umbraco advisories and the new floors;
- the `Bcl.Cryptography` declaration;
- that sites must run **.NET runtime 10.0.16 / 11.0.1** or later. Only the runtime fixes the
  pruned-package advisories, including the critical QUIC remote-code-execution advisory
  GHSA-xgmw-vgg5-rr4v (2026-12-11);
- the ceiling, and what it now refuses.

19.0.0 should be published no later than 18.7.0, because 18.7.0's reworded docs describe it as
published. Chris also still owes making the nuget.org organisation co-own the library packages.

## Non-goals

- **Raising the floors to 17.9.0 / 18.4.0** (Chris, 2026-12-12). 17.8.3 / 18.3.3 carry every security
  fix, and a site should not have to take an Umbraco minor for uBookIt's sake.
- **Changing `global.json`'s `rollForward`** to `latestFeature`. It would stop a removed band from
  breaking the local build, but it gives up *The toolchain is pinned*'s guarantee that CI and a local
  build use the same feature band. See design D5.
- **A `lib` placeholder in the 17 / 18 meta-packages.** The 19 meta-package needed one because a .NET
  10 site could otherwise install it empty. A 17 or 18 meta-package on a .NET 11 site is already
  refused by its Umbraco range.
- `scripts/verify-install.ps1` (deferred obligation, item 4), the `DocumentationAssert` matcher tidy,
  and the other open tidy items.
- The releases themselves, including the version bumps and the README's tag-pinned links.

## Capabilities

### New Capabilities

_None._

### Modified Capabilities

- `packaging`: *The package declares which Umbraco majors it accepts* now states that the upper
  bound excludes the next major's **prereleases** too. Because that ceiling is a prerelease version,
  it also states that a stable package requires no other prerelease, which is the guarantee NU5104
  gave. Each gets a new scenario, and every existing scenario is carried forward unchanged. The floor raise, the `Bcl.Cryptography` declaration and the
  framework reference are what the existing advisory requirement already prescribes, so they need no
  requirement change.

## Impact

- **Dependencies:**
  - `Directory.Packages.props` on each line: the Umbraco ranges, a new `Microsoft.Bcl.Cryptography`
    entry, and on v19 EF Core / OpenApi;
  - `src/UBookIt.Persistence/UBookIt.Persistence.csproj` (the package reference and the framework
    reference);
  - `src/UBookIt.Web/UBookIt.Web.csproj` (the package reference);
  - those two and `src/UBookIt.Backoffice/UBookIt.Backoffice.csproj` (`NoWarn` NU5104).
- **Packed nuspecs:**
  - every Umbraco range changes at both ends;
  - Persistence and Web gain `Microsoft.Bcl.Cryptography`;
  - Persistence gains a `Microsoft.AspNetCore.App` framework reference;
  - on v19, EF Core / OpenApi 11.0.1.
- **Toolchain:** `global.json` on `main` and `dev/v18`.
- **Tests:**
  - `PackageCompositionTests`: the ceiling guard and the `CeilingFault` theory on each line, plus
    the new check that a stable package requires no prerelease;
  - `UmbracoFloorDocumentationTests` (expected to pass unedited, because it reads the floor);
  - anything that pins the old caveat sentences.
- **Documentation**, on each line:
  - `README.md` (the opening floor sentence, *Requirements*, and the install caveats);
  - `docs/getting-started.md` (*Requirements*, the upgrade-first sentence, and *Install the
    package*);
  - `docs/publishing.md` (the SDK band, on `main` and `dev/v18`).

  No page is added, so `docs/docs.json` is unchanged.
- **Spec:** `openspec/specs/packaging/spec.md` (one requirement modified).
