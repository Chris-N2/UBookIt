## Why

`umbraco-floor-2026-12` merged on `dev/v18` (PR #87, `a7ada75`; archived in #90, `95eae59`). It:
- raised the 18 line's floor to Umbraco **18.3.3**, the first release with the fixes for Umbraco's
  advisories GHSA-hc7g-c67f-wc4c, GHSA-mh26-8rwf-43rv, GHSA-25pj-q9w9-69px and
  GHSA-348f-9mg8-rhv4, all of which affect the old floor 18.3.0;
- bounded the line at `19.0.0-0.0`, so Umbraco 19 release candidates are refused;
- declared `Microsoft.Bcl.Cryptography` 10.0.16.

None of that is published: nuget.org's newest 18 is `18.6.1`, which still installs on a vulnerable
Umbraco.

A floor raise asks a site to change its host, so it ships as a **minor**, `18.7.0`. It is one of
three release changes: `19.0.0` on `dev/v19`, this one, and `17.8.0` on `main`. **It is published no
later than 19.0.0, never before it.** This line's README and *Getting started* say a bare install
picks a `19.x`, and that is true only once a stable 19 exists.


> **Amended by `nuget-valid-ceiling` (2026-12-12).** The ceiling was first written here as `19.0.0-0`.
> nuget.org refuses that form, and refused `19.0.0` for `20.0.0-0`, so this release ships
> `19.0.0-0.0`. Its tag goes on `nuget-valid-ceiling`'s merge commit, not this change's.

## What Changes

1. **The version is bumped to `18.7.0`.** `<Version>`, and every row of `docs/publishing.md`'s
   *Before any push* table:
   - the README's *is at* sentence and its 24 pinned URLs (20 documentation links and 4 screenshots);
   - the runbook's *is at* sentence and its *Tag the release* literals.

   Statements about history stay: README `:187` and *Getting started* `:14`, which say what
   "`18.6.1` and earlier" refuse.
2. **An `18.7.0` changelog entry, undated until live.** It leads with what a site must do:
   - Umbraco 18.3.3 or later, with the four advisories, their ranges and their fix versions;
   - rebuild the Members index after upgrading, as GHSA-348f-9mg8-rhv4 says;
   - upgrade `Umbraco.Cms` first;
   - run .NET runtime 10.0.16 or later: GHSA-xgmw-vgg5-rr4v (critical, QUIC remote code execution)
     and GHSA-jhxf-6qff-p2jg (high);
   - install with `"18.*"`;
   - going back to `18.6.x` works, but brings back `Bcl.Cryptography` 10.0.2 unless the site declares
     10.0.16 itself.

   *What changed* covers the `19.0.0-0.0` ceiling and why it matters (an `18.6.1` installs on an
   Umbraco 19 RC, but is not built for it), the `Bcl.Cryptography` declaration, and the
   shared-framework reference. The README `:187` and *Getting started* `:14` caveats get the same
   wording. Their earlier "does not work" was never observed for a published `18.x` (QA round 1).
   *For contributors* covers the 10.0.4xx SDK pin. Every advisory claim was checked
   against GitHub's advisory records on 2026-12-12.
3. **The tag.** Chris pushes `18.7.0` on the merge commit, by explicit SHA, after `19.0.0` is live.

## Non-goals

- `19.0.0` and `17.8.0`: their own changes, `release-19-0-0` and `release-17-8-0`.
- No code change. The release publishes what `umbraco-floor-2026-12` merged.

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

(none; `skip_specs: true`). The release binds no new requirement.

## Impact

- `docs/getting-started.md` `:14` and README `:187`: the unobserved "does not work" is reworded
  (item 2).
- `Directory.Build.props` (`<Version>`), `README.md` (the version sentence and the 24 pinned URLs),
  `docs/publishing.md` (the *is at* sentence and the *Tag the release* literals), and `CHANGELOG.md`
  (the entry).
- nuget.org: the five uBookIt packages at `18.7.0`.
