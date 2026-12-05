# What this repository is

A mirror of an upstream open source project, kept by Enterprise Data Labs. We build the
upstream release from source, add a small documented patch series where needed, run the
upstream tests, and publish signed builds with an SBOM and provenance. No feature work
happens here. Fixes that upstream should have are offered upstream.

## Branches and refs
- `refs/tags/upstream/*`: upstream tags, pushed unchanged. Never write, move or delete them.
- `main`: this repository's own files only.
- `release/<upstream version>`: the upstream tag plus our layer (`.buildspec`, `patches/`, `vex/`,
  `seed-keys-map.list`, `trusted-checksums/`, `release-parts.txt` when needed, `SECURITY.md`,
  `CLAUDE.md`, `.github/`). One per version.
- Never edit an upstream file directly. Every source change is a patch file in `patches/`,
  listed in `patches/series`, with DEP-3 headers (`patches/README.md`). CI fails a release
  branch whose diff from the upstream tag touches anything outside our layer.

## Build and test
- `.buildspec` (Reproducible Central format) names the upstream tag, the JDK and the build command.
- Locally, on a release branch:
  1. `git worktree add ../src upstream/<tag>` (the tag in `.buildspec`).
  2. Apply the series in order: for each non comment line `p` of `patches/series`,
     `git -C ../src apply ../<this repo>/patches/<p>`.
  3. Run `command` from `.buildspec` inside `../src` with the JDK it names.
- Tests are the full upstream suite. A skipped test is listed in `tests-skip.txt`, public, with a
  comment line above each pattern: `# reason: <why> issue: <link>`. CI refuses a pattern without
  one. Maven lines use surefire's exclude syntax, Gradle lines a test filter pattern.
- CI builds twice on fresh runners and compares SHA-256 of every output. A mismatch fails the
  build unless the file is in `reproducible-exceptions.txt` with an issue link.

## Versions
- A release is `<upstream version>-0.edl.<N>`, for example `3.1.0-0.edl.1`. N goes up by one for
  each release from the same upstream version. Coordinates (groupId, artifactId) stay upstream's.
- A security fix: the latest upstream version that has the fix comes first, on its own release
  branch. Only when that version causes a problem, make it compatible or backport the fix to the
  version that works. Decided case by case.
- When a library needs a newer JDK or platform, a newer compatible upstream version comes first.
  A patch of our own is the last resort, its header says why, and it is submitted upstream.

## Releases
- A signed tag `edl/<version>` on the release branch starts `.github/workflows/release.yml`.
- Build, tests, scans, SBOM and provenance run without secrets. Signing and publishing wait for
  a maintainer to approve the `release` environment.
- Each file is released with its `.asc`, its `.sigstore.json` and its `.md5`, `.sha1`, `.sha256`
  and `.sha512`, which the release job makes; the repository's verifier checks every one.
- The release job uploads every file to the artefact repository's staging store through one-off
  links the repository hands out, and never holds a storage key; the owner promotes the release
  after the verifier passed it. The GitHub release carries no file, only GitHub's source download.
- One publish takes at most 5,000 files with their signatures and checksum files. A larger
  project lists its parts in `release-parts.txt` (lines `<n> <glob>`, n from 2, the glob over the
  Maven layout path, each version directory whole in one part) and gets one more signed tag per
  part, `edl/<version>/part-<n>`, at the same commit. The repository maps the parts to one
  release set.

## Security
- Report vulnerabilities privately as described in `SECURITY.md`. Never discuss an unfixed
  vulnerability in an issue, pull request or commit message.
- VEX statements in `vex/<upstream version>.openvex.json`, written by hand. Each release also
  publishes CSAF VEX and CycloneDX VEX generated from it and validated by CI.
  `not_affected` carries a standard
  justification AND an `impact_statement` with the evidence, `affected` an `action_statement`.
  CI refuses a file without them. A maintainer decides each statement by merging its pull request.
  When reachability cannot be shown, the status is `under_investigation` or `affected`, never
  `not_affected`.
- Fixes for embargoed issues are prepared in the temporary private fork of a draft security
  advisory, then merged and released when the advisory is published.

## Working rules
- Pull requests only. Signed commits, linear history, no force push, code owner review.
- Exact versions only, never a range or a floating tag. A build that resolves a dynamic version fails.
- Every dependency must carry the organisation's signature. CI fails otherwise. The only
  exceptions are listed by exact version and key in `seed-keys-map.list`, each with a `# source:`
  comment: `google` (a Google Assured OSS build), `unbuilt` (with its bug issue link),
  `bootstrap-once` (only on a build or check tool's own mirror), `deferred-tool` (a Maven plugin
  or what only a plugin needs, built last) or `test-only` (what only the tests need). Nothing a
  released jar needs to compile or run is ever an exception: CI checks each deferred-tool and
  test-only line against the project's classpaths. Maven builds also check every artefact
  against `trusted-checksums/`, recorded on the first run and reviewed.
- One logical change per patch. Prefer the upstream commit, unchanged, over our own code.
