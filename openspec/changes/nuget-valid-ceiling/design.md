## Context

`umbraco-floor-2026-12` design D2 moved every `Umbraco.Cms.*` ceiling from `{next}.0.0` to
`{next}.0.0-0`. A ceiling written as the release admits every prerelease of it, and `-0` sorts
lowest in NuGet's order. nuget.org refuses `-0` for a reason the client does not share: the
gallery's legacy-client check (*Why* in the proposal). This design records the replacement and the
guard. It does not revisit D2's aim, which stands.

## Decisions

### D1. The ceiling is `{next}.0.0-0.0`

The new ceiling has to:
- be accepted by nuget.org;
- sort below every prerelease of the next major nuget.org can hold, as far as an exclusive
  ceiling written at the next major (`{next}.0.0-…`) can;
- sort above every version of this major.

`-0.0` meets all three:
- **Accepted:** two labels make it SemVer 2 (`IsSemVer2` is "has metadata or more than one
  release label"), and the gallery's check passes any SemVer 2 version.
- **Lowest:** without metadata, a single-label prerelease must start with a letter on nuget.org
  (the legacy pattern), and every letter sorts above a numeric identifier. Among labels of more
  than one part, `0.0` is the lowest. Umbraco's actual prereleases (`-beta…`, `-rc1`, `-rc.1`) all
  start with a letter.
- **The one exception (QA round 1):** `{next}.0.0-0+metadata` is SemVer 2 through its metadata,
  so nuget.org holds it, and it sorts below `-0.0`. No exclusive ceiling at the next major that
  nuget.org accepts excludes it: NuGet ignores metadata when it compares versions, so only an
  exclusive `-0` would, and `-0` is refused. A bound may not carry metadata either. A ceiling of
  another form can exclude it, and is rejected below (QA round 2). It is admitted deliberately,
  and the spec says so. Umbraco has never published a digit-led label.
- **Above this major:** every `{this}.x` sorts below anything `{next}.0.0`.

Rejected:
- **`{next}.0.0-a`.** It is not SemVer 2 and keeps legacy clients, but it admits any prerelease
  whose label sorts below `a`. Any SemVer 2 label starting with a digit does, `20.0.0-0.1` for
  example. That is a whole class of labels, where `-0.0` admits one version (`-0+metadata`).
- **`{next}.0.0`,** the pre-D2 ceiling. It re-admits the RCs that D2 was made to exclude.
- **Dropping the ceiling.** Excluded by the packaging requirement.
- **An inclusive maximum at the top of this major,** such as
  `[17.8.3, 17.2147483647.2147483647.2147483647]` (QA round 2). It excludes `{next}.0.0-0+metadata`
  as well as every other version of the next major, and it is not SemVer 2. It is rejected:
  - the bound is a meaningless number to anyone reading the dependency on the package page;
  - the one version it would also exclude is a form Umbraco has never published;
  - it abandons the next-major ceiling form that the packaging requirement, its guard and the
    documentation all describe.

**Cost:** nuget.org classifies a package as SemVer 2 when any dependency bound is
(`SemVerLevelKey.ForPackage`), and hides SemVer 2 packages from clients older than NuGet 4.3. That
is accepted: the oldest supported host is .NET 10.

### D2. A guard that asks nuget.org's question

What failed was a guard asking the wrong validator. So the new test applies the gallery's own
rule, read from `ManifestValidator.cs` and `NuGetVersionExtensions.cs`, to every packed nuspec:
- **the package version** must be SemVer 2, or match the legacy pattern;
- **each dependency's minimum and maximum** must carry no `+metadata`, and must be SemVer 2 or
  match the legacy pattern.

It is reimplemented with no NuGet package, because the suite deliberately takes no
`NuGet.Versioning` dependency (see `CeilingFault`'s remarks). A theory pins the rule to inputs
whose verdicts the gallery source fixes: `20.0.0-0` refused, `20.0.0-0.0` accepted, `1.0.0-rc1`
accepted, `1.0.0-1rc` refused, `1.0.0+abc` refused as a dependency bound, and so on.

It does not claim to be all of nuget.org's validation. It is the one rule that has refused a
release, plus the dependency-metadata rule beside it in the same method. Any other refusal still
surfaces at the push.

### D3. `CeilingFault` names nuget.org's refusal

`{next}.0.0-0` was "the ceiling spelled differently", and it is now its own fault: nuget.org
refuses it. Each branch's text stays exclusive to that branch, as before.

### D4. Re-tag, don't renumber

19.0.0, 18.7.0 and 17.8.0 were never published, so they keep their numbers. The undated entries
are corrected in place, which is allowed while they are undated. Each tag goes on this change's
merge commit. The runbook gains this procedure, for the case where no package was published.
