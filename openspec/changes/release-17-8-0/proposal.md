## Why

`umbraco-floor-2026-12` merged on `main` (PR #86, `aba4544`; archived in #89, `c527edf`). It:
- raised the 17 line's floor to Umbraco **17.8.3**, the first release with the fixes for Umbraco's
  advisories GHSA-hc7g-c67f-wc4c, GHSA-mh26-8rwf-43rv, GHSA-25pj-q9w9-69px and
  GHSA-348f-9mg8-rhv4, all of which affect the old floor 17.8.0;
- bounded the line at `18.0.0-0.0`;
- declared `Microsoft.Bcl.Cryptography` 10.0.16.

None of that is published: nuget.org's newest 17 is `17.7.1`, which still installs on a vulnerable
Umbraco.

A floor raise asks a site to change its host, so it ships as a **minor**, `17.8.0`. It is one of three
release changes, alongside `19.0.0` on `dev/v19` and `18.7.0` on `dev/v18`. This line has no ordering
constraint of its own.


> **Amended by `nuget-valid-ceiling` (2026-12-12).** The ceiling was first written here as `18.0.0-0`.
> nuget.org refuses that form, and refused `19.0.0` for `20.0.0-0`, so this release ships
> `18.0.0-0.0`. Its tag goes on `nuget-valid-ceiling`'s merge commit, not this change's.

## What Changes

1. **The version is bumped to `17.8.0`.** `<Version>`, and every row of `docs/publishing.md`'s
   *Before any push* table:
   - the README's *is at* sentence and its 24 pinned URLs (20 documentation links and 4 screenshots);
   - the runbook's *is at* sentence and its *Tag the release* literals.

   README `:186` stays: "`17.1.2` to `17.7.1`" is history.
2. **A `17.8.0` changelog entry, undated until live.** It leads with what a site must do:
   - Umbraco 17.8.3 or later, with the four advisories, their 17 ranges and their fix versions;
   - rebuild the Members index after upgrading, as GHSA-348f-9mg8-rhv4 says;
   - upgrade `Umbraco.Cms` first;
   - run .NET runtime 10.0.16 or later: GHSA-xgmw-vgg5-rr4v (critical) and GHSA-jhxf-6qff-p2jg
     (high);
   - going back to `17.7.x` works, but brings back `Bcl.Cryptography` 10.0.2 unless the site declares
     10.0.16 itself.

   *What changed* covers the `18.0.0-0.0` ceiling, the `Bcl.Cryptography` declaration and the
   shared-framework reference. *For contributors* covers the 10.0.4xx SDK pin.
3. **The tag.** Chris pushes `17.8.0` on the merge commit, by explicit SHA.

## Non-goals

- `19.0.0` and `18.7.0`: their own changes.
- No code change.

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

(none; `skip_specs: true`). The release binds no new requirement.

## Impact

- `Directory.Build.props` (`<Version>`), `README.md`, `docs/publishing.md` and `CHANGELOG.md`, as in
  item 1 and item 2.
- `docs/getting-started.md` `:30`: a bare install's failure is no longer called "a version
  conflict". Once `19.0.0` is the newest stable, the restore fails with NU1202, "not compatible"
  (QA round 1).
- nuget.org: the five uBookIt packages at `17.8.0`.
