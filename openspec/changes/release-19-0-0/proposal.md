## Why

`umbraco-floor-2026-12` merged on `dev/v19` (PR #88, `318cd89`; archived in #91, `440bec8`). It
raised the 19 line's floor to Umbraco **19.0.0**, released by Umbraco on 2026-12-10, and so ended the
line's prerelease period. It also bounded the line at `20.0.0-0.0`, declared
`Microsoft.Bcl.Cryptography` 11.0.1, and moved EF Core and `Microsoft.AspNetCore.OpenApi` to 11.0.1.
None of that is published: nuget.org's newest 19 is still `19.0.0-rc1`. That release accepts Umbraco's
release candidates, which lack Umbraco's 8 December security fixes (in 19 from `19.0.0-rc4`), and it
admits Umbraco 20's prereleases.

This is the first of three release changes that follow the floor raise: `19.0.0` here, `18.7.0` on
`dev/v18` and `17.8.0` on `main`. **19.0.0 is published no later than 18.7.0**, because v18's README
now says a bare install picks a `19.x`. That is false until a stable 19 exists, since a bare install
does not select a prerelease.


> **Amended by `nuget-valid-ceiling` (2026-12-12).** The ceiling was first written here as `20.0.0-0`.
> nuget.org refuses that form, and refused `19.0.0` for `20.0.0-0`, so this release ships
> `20.0.0-0.0`. Its tag goes on `nuget-valid-ceiling`'s merge commit, not this change's.

## What Changes

1. **The version is bumped to `19.0.0`.** `<Version>` in `Directory.Build.props`, and every row of
   `docs/publishing.md`'s *Before any push* table:
   - the README's *is at* sentence and its 24 pinned URLs (20 documentation links and 4 screenshots);
   - the runbook's *is at* sentence and its *Tag the release* literals.

   Statements about history stay: the README's caveat that `19.0.0-rc1` refuses only a released
   Umbraco 20, and the runbook's prerelease-label examples.
2. **A `19.0.0` changelog entry, undated until live.** It leads with what a site must do:
   - Umbraco 19.0.0 or later, and why;
   - the fix for GHSA-348f-9mg8-rhv4 is in Umbraco 19 from `19.0.0-rc2`, per Umbraco's release
     notes, and the Members index must be rebuilt after upgrading. The rebuild is unconditional, as
     in the advisory (QA rounds 1 and 2);
   - upgrade `Umbraco.Cms` first;
   - run .NET runtime 11.0.1 or later: GHSA-xgmw-vgg5-rr4v (critical, QUIC remote code execution)
     and GHSA-jhxf-6qff-p2jg (high);
   - install with `"19.*"`;
   - going back to `19.0.0-rc1` works, but brings back `Bcl.Cryptography` 10.0.2 unless the site
     declares 11.0.1 itself.

   *What changed* covers the `20.0.0-0.0` ceiling, the `Bcl.Cryptography` declaration, the
   shared-framework reference, and the 11.0.1 minimums. Every advisory claim was checked against
   GitHub's advisory records on 2026-12-12. Umbraco's records list 17 and 18 versions only, so the
   entry cites Umbraco's release notes for the 19 line rather than a vulnerable range.
3. **The first stable tag on the 19 line.** Chris pushes `19.0.0` on the merge commit, by explicit
   SHA. The publish workflow's checks then run on a label-free tag on `dev/v19` for the first time.
   `PackageCompositionTests.A_stable_package_requires_no_prerelease` takes its stable branch here for
   the first time: every packed package is stable, and no dependency is a prerelease except the
   Umbraco ceiling.

## Non-goals

- `18.7.0` and `17.8.0`: their own changes, `release-18-7-0` and `release-17-8-0`.
- No code change. The release publishes what `umbraco-floor-2026-12` merged.
- The marketplace listing and any announcement: Chris's.

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

(none; `skip_specs: true`). The release binds no new requirement.

## Impact

- `Directory.Build.props` (`<Version>`), `README.md` (the version sentence and the 24 pinned URLs),
  `docs/publishing.md` (the *is at* sentence and the *Tag the release* literals), and `CHANGELOG.md`
  (the entry). No documentation page changes otherwise; `docs/docs.json` is untouched.
- nuget.org: `UBookIt`, `UBookIt.Core`, `UBookIt.Persistence`, `UBookIt.Backoffice` and
  `UBookIt.Web` at `19.0.0`.
