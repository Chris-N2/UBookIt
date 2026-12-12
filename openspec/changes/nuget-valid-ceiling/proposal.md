## Why

nuget.org refused uBookIt `19.0.0` on 2026-12-12. The publish run's first push,
`UBookIt.Backoffice`, came back `400`: "The package manifest contains an invalid Version:
'20.0.0-0'". Nothing was published, the tag was deleted, and 19.0.0 is still an unused version
number.

The ceiling `{next}.0.0-0` came from `umbraco-floor-2026-12` (its design D2). It is on all three
lines, so `18.7.0` and `17.8.0` would be refused the same way. They are merged but not tagged.

nuget.org applies a rule that nothing in this repository applies. It is in NuGetGallery's
`ManifestValidator`: the package version and every dependency bound go through
`ValidateVersionForLegacyClients`. A version that is not SemVer 2 (no metadata, and a single
prerelease label) must match `^\d+(\s*\.\s*\d+){0,3}(-[a-z][0-9a-z-]*)?$`, case-insensitive, which NuGet
2.x clients can read. `20.0.0-0` has one label and it starts with a digit, so it fails.
`dotnet pack`, the suites, the audit, CI and three QA rounds all use the NuGet client's rules,
which accept it. An open item from the floor change, "check how nuget.org handles the `-0` range",
was never done.

## What Changes

- **The ceiling becomes `{next}.0.0-0.0`** on every `Umbraco.Cms.*` range, on each line:
  - `[17.8.3,18.0.0-0.0)`;
  - `[18.3.3,19.0.0-0.0)`;
  - `[19.0.0,20.0.0-0.0)`.

  `0.0` has two labels, so it is SemVer 2, and nuget.org accepts any SemVer 2 version. It sorts
  below every prerelease of the next major nuget.org can hold but one:
  - a single-label prerelease has to start with a letter there, unless it carries build metadata;
  - `0.0` is the lowest label with more than one part.

  So the range excludes every Umbraco beta and release candidate, as the floor change intended.
- **A deliberate narrowing (QA round 1).** `-0.0` admits one prerelease that `-0` excluded:
  `{next}.0.0-0` with build metadata, such as `20.0.0-0+abc`. Metadata makes it SemVer 2, so
  nuget.org would hold it, and it sorts below `-0.0`. No exclusive ceiling at the next major that
  nuget.org accepts can exclude it, because `-0` is refused and a bound may not carry metadata. An
  inclusive maximum at the top of this major could, and design D1 rejects it (QA round 2).
  Umbraco has never published a
  prerelease whose label starts with a digit. The packaging requirement's "excludes the next
  major's prereleases" is restated with this exception, rather than left claiming more than it
  can.
- **What it costs.** A dependency bound that is SemVer 2 makes nuget.org treat the package as
  SemVer 2. Such packages are hidden from NuGet clients older than 4.3 (2017). No .NET 10 or 11
  SDK, Visual Studio or `dotnet` CLI is that old. The changelog entries say so.
- **A new guard applies nuget.org's version rule to the packed nuspecs.** It checks the package
  version and every dependency bound against the gallery's rule, read from its source and
  reimplemented: no metadata on a dependency bound, and either SemVer 2 or the legacy-client
  pattern. Before the fix it fails on `-0`.
- **The ceiling guard and its explanation move to `-0.0`.**
  - `ExpectedCeiling` returns `{major+1}.0.0-0.0`.
  - `CeilingFault` gains a branch for `{next}.0.0-0`: "nuget.org refuses it". Before, it called
    that the right ceiling spelled differently.
- **The packaging spec's ceiling requirement is restated** with the new ceiling and why `-0` is
  not it. All of its existing scenarios are carried forward. A new requirement says every version
  a packed nuspec names must be one nuget.org accepts.
- **The undated `CHANGELOG.md` entries** (17.8.0, 18.7.0, 19.0.0) name the new ceiling and the
  SemVer 2 consequence. The `Directory.Packages.props` comments explain `-0.0`.
- **`docs/publishing.md` gains *When nuget.org refuses a package*.** It covers how to tell
  whether anything was published, and what to do in each case: delete the tag and re-tag the fix's
  merge commit, or spend the next patch. The runbook did not cover this, and it was needed on
  2026-12-12.
- **The open release changes** `release-17-8-0`, `release-18-7-0` and `release-19-0-0` get a note
  in their tasks recording the refusal. Their proposals' ceiling literals move to `-0.0`. Each
  release is then tagged on this change's merge commit, not on its own.

No runtime behaviour changes. No `.cs` file under `src/` changes.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `packaging`:
  - *The package declares which Umbraco majors it accepts* is restated with the ceiling
    `{next}.0.0-0.0` and the reason. Every scenario is carried forward, and a scenario is added:
    the ceiling must be a version nuget.org accepts.
  - New requirement: *Every version a packed nuspec names is one nuget.org accepts*.

## Impact

- `Directory.Packages.props`: seven `Umbraco.Cms.*` ranges and their comment.
- `tests/UBookIt.Tests/PackageCompositionTests.cs`: `ExpectedCeiling`, `CeilingFault`, its theory
  data and the `Bounds` theory data, plus the new guard and its theory over the rule.
- `openspec/specs/packaging/spec.md`, through the delta at archive.
- **Documentation:**
  - `CHANGELOG.md` (the undated entry);
  - `docs/publishing.md` (a new subsection in *Publishing a release*).

  No other page names the ceiling. README and *Getting started* describe it only in words, and
  those words stay true.
- `openspec/changes/release-<v>/` on each line: the records described above.
- Release order is unchanged: 19.0.0 first, 18.7.0 no earlier, 17.8.0 any time. Each is tagged on
  this change's merge commit on its line.
- Ported to `dev/v18` and `dev/v19` in the same sitting. On each, the line's own ceiling is the
  only difference. v19's guard also runs on a prerelease version, which is SemVer 2 when it has a
  dot (`19.0.0-rc.1`). The rule allows that.
