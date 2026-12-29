## Why

The scheduled `audit` run of Monday 2026-12-28 (run 52323528566) failed on all three lines, `main`,
`dev/v18` and `dev/v19`, with the same finding:

> Vulnerable package: UBookIt.Tests (net10.0 / net11.0): YamlDotNet 18.1.0 - High -
> https://github.com/advisories/GHSA-r5w3-c3gf-w53h

GHSA-r5w3-c3gf-w53h (**high**, published 2026-12-02): *recursive node hashing can cause stack
exhaustion*. It affects every version `< 18.1.2`, and YamlDotNet 18.1.2 (published on nuget.org
2026-12-20) fixes it. The audit was green on 2026-12-15 and 2026-12-21 (13:54Z). GitHub reviewed the
advisory at 2026-12-21T23:22Z, after that run, and only a reviewed advisory reaches the database NuGet
reads. So the first run that could see it was 2026-12-28.

`UBookIt.Tests` is the only project that references YamlDotNet. The publishing-workflow and
Node-engine guards (`PublishingWorkflowTests`, `NodeEngineGuardTests`) use it to parse
`.github/workflows`. It is test-only and not packable, so **no shipped package is affected and no site
is exposed**. But the audit fails on any advisory, packable or not, unless the project suppresses
it. The fix exists, so suppressing it would be wrong. The audit stays red on all three lines until
the pin moves.

## What Changes

**All three lines** (`main` first, then the same commit cherry-picked to `dev/v18` and `dev/v19`):

- `Directory.Packages.props`: `YamlDotNet` `18.1.0` → `18.1.2`. Nothing else changes.

No release follows. Nothing in a packed nuspec changes, and `CHANGELOG.md` records what a release
asks of a site, which here is nothing. So there is no changelog entry and no version bump.

## Capabilities

### New Capabilities

_None._

### Modified Capabilities

_None._ No spec names the YamlDotNet version, and the audit's behaviour (*fail on any advisory in
the graph*) is exactly what made this visible. That behaviour is unchanged. The change sets
`skip_specs: true`.

## Impact

- **Dependencies**, each line: `Directory.Packages.props` (one `PackageVersion`).
- **Tests**: no edits expected. 18.1.1, which 18.1.2 includes, changed parts of the scanner (block
  scalar chomping with CRLF, leading empty lines in block scalars, empty keys in nested block
  mappings, end-of-input detection). Those are exactly the YAML forms the workflow guards were built
  to read correctly, so the full unit suite must pass on each line, and the YAML-reading guards are
  checked in their own right (design D2).
- **Packages / nuspecs**: none. `UBookIt.Tests` is not packable.
- **Documentation**: none. No page names the YamlDotNet version, and `docs/docs.json` is unchanged.
- **CI**: the line parity check compares only `.github`, `global.json`, `scripts/ci` and
  `Directory.Build.props`, so each line can merge on its own. After the merges, an on-demand
  `audit` run must be green on all three lines.
