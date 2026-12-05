# Patches

Every change to upstream source on a release branch is a patch file in this directory, applied
in the order given by `series` (one file name per line, `#` starts a comment). This is the quilt
layout Debian uses. Make patches with `git format-patch` so they keep authorship.

Each patch starts with a DEP-3 header (https://dep-team.pages.debian.net/deps/dep3/). CI fails a
patch that has no `Description`, no `Origin`, or neither `Forwarded` nor `Applied-Upstream`, and
a patch with `Origin: vendor` whose `Forwarded` is not a link to the upstream submission.

```
From: Name <address>
Subject: [PATCH] Fix out of bounds read in decompressor
Description: Backport of the upstream fix for CVE-2025-00000, the bounds check in
 the safe decompressor. Applies cleanly to 1.10.1.
Origin: backport, https://github.com/example/project/commit/<sha>
Bug: https://github.com/example/project/security/advisories/GHSA-xxxx-xxxx-xxxx
Applied-Upstream: 1.10.2, https://github.com/example/project/commit/<sha>
Forwarded: not-needed
Reason: security
Last-Update: 2026-11-25
---
```

One field we add beyond DEP-3 (checked by CI):
- `Reason`: one of `security`, `compatibility`, `build`, `reproducibility`. A `compatibility` patch
  also names the JDK or platform it is for, and why no newer upstream version was used instead.

Origin values follow DEP-3: `upstream` (taken from upstream), `backport` (upstream change adapted
to this version), `vendor` (written by us). Prefer `upstream`, then `backport`. A `vendor` patch
is the last resort and is always submitted upstream (`Forwarded: <URL>`). For an embargoed fix
the link is the private report to upstream.

A security fix normally needs no patch here: the default route is the latest upstream version
that has the fix, built on its own release branch. A patch is used only when that version causes
a problem, to make the library compatible or to backport the fix to the version that works.
