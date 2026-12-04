# Security policy

## Reporting a vulnerability
- Use **Report a vulnerability** in this repository's Security tab (GitHub private
  vulnerability reporting). Do not open a public issue.
- If the problem is in upstream's code, please also report it to upstream through their own
  policy. We coordinate with them and do not publish before they agree or their embargo ends.

## What happens next
1. We confirm receipt and start triage. The triage result is a VEX statement for each affected
   release: `affected`, `not_affected` (with a justification), `fixed` or `under_investigation`.
2. A fix is prepared in the temporary private fork of a draft GitHub security advisory. When
   upstream has fixed it, the default is the latest upstream version with the fix. Only when that
   version causes a problem is the fix backported as a patch with DEP-3 headers. A fix we write is
   submitted upstream.
3. When the fix is released, as `<upstream version>-0.edl.<N+1>`, we publish the advisory here
   (with a CVE when one is assigned). It is the source of a CSAF advisory and an OSV record on our
   artefact repository's advisory feed. The VEX statement is in `vex/` (OpenVEX), and each release
   carries it also as CSAF VEX and CycloneDX VEX.

## Supported versions
Every `release/<version>` branch that is still pinned by a supported consumer. Older release
branches stay readable but receive no new releases.

## Verifying a release
Each release carries its SBOM in CycloneDX and SPDX, SLSA provenance and SBOM attestations
(GitHub artifact attestations, check with `gh attestation verify <file> --owner
Enterprisedatalab`), and per file a detached OpenPGP
signature (`gpg --verify <file>.asc <file>`), SHA-256 and SHA-512 checksums, and a cosign bundle
logged in the public Rekor transparency log (`cosign verify-blob --key cosign.pub --bundle
<file>.sigstore.json <file>`). `KEYS.txt` in each release names the keys. Current releases are
signed with development keys and are not for production.
