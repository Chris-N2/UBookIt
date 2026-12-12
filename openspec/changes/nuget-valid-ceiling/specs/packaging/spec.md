## MODIFIED Requirements

### Requirement: The package declares which Umbraco majors it accepts

A NuGet dependency version is a **minimum**, so declaring `Umbraco.Cms.Web.Website 18.2.0` says
"18.2.0 or higher" and nothing more. For as long as uBookIt published one line this was merely
imprecise; it is why the Umbraco Marketplace was able to describe uBookIt as running on **v17 and
v18**, with nothing a resolver reads to contradict it.

With two lines published against two different Umbraco majors, an unbounded dependency is not
imprecise but wrong: a resolver asked for uBookIt would have no machine-readable way to tell which
line a site's Umbraco can take, and the constraint would live only in prose — the readme, this
spec and `CLAUDE.md`, none of which a package manager reads.

**That is no longer the state of the feed, and the sentences above are written in the past tense
for that reason.** From `17.1.2` on the 17 line and `18.0.0` on the 18 line, every published
version carries the bound in its packed nuspec, `18.1.0` included — so a resolver *can* now tell
the lines apart, and the requirement below is satisfied rather than merely stated. **What remains
unbounded is `17.0.0`–`17.1.1` and always will**, for the reason the retrofit paragraph gives: a
published version keeps the metadata it shipped with. A claim that uBookIt runs on both majors is
therefore still supportable from those four versions alone, and from nothing newer.

So every `Umbraco.Cms.*` dependency a published uBookIt package declares SHALL carry an **upper
bound excluding the next Umbraco major, its prereleases included** (with the one exception stated
below), and that bound SHALL be present
in the packed nuspec rather than only in the repository, because the nuspec is the only copy a
consumer's resolver ever sees.

**A prerelease of the next major comes before that major's release in version order**, so a
ceiling written as the release (`19.0.0`) still admits every one of its prereleases (`19.0.0-rc1`).
That happened: a site on an Umbraco 19 release candidate that installed uBookIt without naming a
version was given an 18.x, which installed without complaint and did not work. The ceiling that
excludes them is the lowest version of the next major that nuget.org accepts as a
dependency bound, `19.0.0-0.0`. Versions published before this was corrected keep the ceiling
they shipped with, for the reason the retrofit paragraph gives.

**It is `-0.0`, not `-0`, because nuget.org refuses `-0`.** The ceiling was first written
`19.0.0-0`, the lowest prerelease in NuGet's own order, and nuget.org refused the first release
that carried it. Its manifest check requires a version that is not SemVer 2 (no metadata and a
single prerelease label) to be readable by NuGet 2.x clients, and to those a prerelease label
must start with a letter. `-0.0` has two labels, so it is SemVer 2 and accepted.

**`-0.0` admits exactly one prerelease of the next major that `-0` excluded, and that is accepted
deliberately:** `{next}.0.0-0` with build metadata, such as `19.0.0-0+abc`. Metadata makes a
version SemVer 2, so nuget.org would hold it as a package, and it sorts below `-0.0`. No
exclusive ceiling written at the next major that nuget.org accepts can exclude it: `-0` is
refused, and a dependency bound may not carry metadata. An inclusive maximum at the top of this
major could exclude it, and is not used, because it would replace a ceiling a reader can
understand with a meaningless number to exclude a form Umbraco has never published. Every other
prerelease nuget.org can hold sorts at or above `-0.0`, so the exclusive bound excludes it: a
single-label prerelease there must start with a letter, which sorts above any number, and `0.0`
is the lowest label of more than one part.

**The ceiling makes each package that declares it SemVer 2 on nuget.org**, which hides it from
NuGet clients older than 4.3. That is accepted, because no host this package supports is that
old. A package that declares no Umbraco range is not itself SemVer 2, but `UBookIt` depends on
packages that are, so such a client cannot install it either.

**That ceiling is itself a prerelease version**, and NuGet's pack-time check that a stable package
names no prerelease dependency (NU5104) reads upper bounds as well as lower ones, so it refuses the
ceiling. The check cannot be left on, but what it guarded still holds: a stable uBookIt package
SHALL NOT require a prerelease of anything. So the suite SHALL check, on the packed nuspecs, that a
stable package's dependencies have no prerelease lower bound, and that the only prerelease upper
bound is the next Umbraco major's ceiling described above.

**This is a restriction and it can be wrong in a direction an open bound cannot** — a host major
that would in fact have worked is refused. That is accepted deliberately rather than by default:
this project's own evidence is that an Umbraco major costs real work to support, and the failure
direction is right, because a resolver error naming the constraint is a better outcome than a
package that installs and fails inside somebody's site.

**The bound cannot be retrofitted.** Versions already on nuget.org keep the metadata they were
published with, so this requirement binds releases from here on and says nothing about
`17.0.0`–`17.1.1`.

#### Scenario: An unbounded Umbraco dependency fails

- **WHEN** a packed uBookIt package declares a dependency on an `Umbraco.Cms.*` package
- **AND** that dependency carries no upper bound
- **THEN** the suite fails, naming the dependency, because the published package would claim to
  support every future Umbraco major

#### Scenario: The bound is read from the packed nuspec

- **WHEN** the bound is checked
- **THEN** it is read from the produced `.nupkg`'s nuspec rather than from the repository's
  package-management file, because the nuspec is what a consumer's resolver reads and the two can
  disagree

#### Scenario: The bound excludes the next major and admits its own

- **WHEN** a packed dependency's range is inspected
- **THEN** it admits the Umbraco major this line targets, including its later minors and patches,
  and excludes the next major

#### Scenario: The bound excludes the next major's prereleases

- **WHEN** a packed dependency's range is inspected
- **THEN** it excludes every prerelease of the next Umbraco major, such as a beta or release
  candidate, as well as its releases, apart from the one exception stated above
  (`{next}.0.0-0` with build metadata)
- **AND** a ceiling that admits any of them fails the suite, naming the dependency and saying that
  the range admits prereleases of the next major

#### Scenario: The ceiling is one nuget.org accepts

- **WHEN** a packed dependency's range is inspected
- **THEN** its ceiling is `{next}.0.0-0.0`
- **AND** a ceiling of `{next}.0.0-0` fails the suite, saying that nuget.org refuses it, rather than
  being reported as the right ceiling spelled differently

#### Scenario: A stable package requires no prerelease

- **WHEN** a packed package whose own version is not a prerelease declares a dependency whose lower
  bound is a prerelease, or whose upper bound is a prerelease other than the next Umbraco major's
  ceiling
- **THEN** the suite fails, naming the package and the dependency

#### Scenario: A uBookIt package's own dependencies are not bounded by this

- **WHEN** a packed uBookIt package declares a dependency on another uBookIt package
- **THEN** this requirement does not apply to it, because those are versioned in lockstep by this
  repository and are already covered by `The package can be installed`

#### Scenario: The newest version of each line tells a resolver which line it is
- **WHEN** the most recently published version of either line is inspected by a package manager
- **THEN** its `Umbraco.Cms.*` dependencies carry an upper bound, so the major it accepts is machine-readable rather than stated only in prose

## ADDED Requirements

### Requirement: Every version a packed nuspec names is one nuget.org accepts

nuget.org validates a pushed package's manifest with rules the NuGet client does not apply, so a
package that packs, restores and passes every other check can still be refused at the push. That
happened to `19.0.0` on 2026-12-12, when the ceiling `20.0.0-0` was refused. A refusal at the push
is late: by then the release is merged and tagged, and only the maintainer's approval stands
between the tag and the feed.

So the suite SHALL apply, to every packed nuspec, the version rule nuget.org's manifest check
applies. This is NuGetGallery's `ManifestValidator` and its legacy-client check:

- the package's own version SHALL be SemVer 2 (it carries metadata, or its prerelease part has
  more than one dot-separated label), or SHALL match
  `^\d+(\s*\.\s*\d+){0,3}(-[a-z][0-9a-z-]*)?$`, case-insensitive;
- each dependency's minimum and maximum SHALL carry no `+metadata`, and SHALL meet the same rule.

The rule is reimplemented from the gallery's source rather than taken from a NuGet package, and it
covers only these checks. It does not claim to be all of nuget.org's validation, and a refusal of
any other kind is still first seen at the push.

#### Scenario: A dependency bound nuget.org refuses fails the suite

- **WHEN** a packed package declares a dependency whose minimum or maximum is not SemVer 2 and has
  a prerelease label starting with a digit, such as `20.0.0-0`
- **THEN** the suite fails, naming the package, the dependency and the bound

#### Scenario: A SemVer 2 bound passes

- **WHEN** a dependency bound's prerelease part has more than one label, such as `20.0.0-0.0`
- **THEN** the rule accepts it, as nuget.org does

#### Scenario: Metadata on a dependency bound fails

- **WHEN** a dependency's minimum or maximum carries `+metadata`
- **THEN** the suite fails, naming the package and the dependency

#### Scenario: The package version is checked too

- **WHEN** a packed package's own version is not SemVer 2 and its prerelease label starts with a
  digit
- **THEN** the suite fails, naming the package

#### Scenario: The rule is pinned to the gallery's verdicts

- **WHEN** the rule is given versions whose verdict the gallery's source fixes, accepted and
  refused
- **THEN** it returns those verdicts, so a reimplementation that drifts from the gallery fails on
  its own
