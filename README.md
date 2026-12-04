# Mirror with release branches

This repository mirrors an upstream open source project for Enterprise Data Labs.

- Upstream tags are under `upstream/` and are never changed.
- Each `release/<version>` branch holds the upstream tag plus our release layer: the build
  description (`.buildspec`), any patches (`patches/`, DEP-3 format) and the CI that builds,
  tests, scans, signs and publishes it.
- Releases are tagged `edl/<upstream version>-0.edl.<N>`, published to
  `https://maven.enterprisedatalabs.org/maven2/` (a token is needed to download), with an
  immutable GitHub release that carries no file.
- Security reports: see `SECURITY.md`.

The code is upstream's and keeps upstream's licence. We are not affiliated with upstream.
