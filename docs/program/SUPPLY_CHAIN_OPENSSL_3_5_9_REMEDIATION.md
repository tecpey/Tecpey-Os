# Supply-chain freshness remediation — November 2026

## Problem

The production Alpine runtime first used `libcrypto3/libssl3=3.5.8-r0`; PR #745 moved the pin to `3.5.9-r0`. Alpine v3.24 later advanced its x86_64 repository to `3.5.9-r1` (published November 18, 2026). The November 23 scheduled recovery run therefore failed because the pinned `3.5.9-r0` packages no longer matched the repository, stopping the image build before PostgreSQL/Redis recovery evidence could be produced.

## Additional dependency-security finding

The repository remained on Next.js `16.3.8` after the October 8 merge. Subsequent October and November 2026 advisories affect versions in that range; upgrade the exact `next` runtime dependency and lockfile to `16.4.6`, which includes the November 3 security fixes and the November 9 stable follow-up release. Keep Node.js 22, React 19, the lockfile integrity values, and the musl-specific SWC binary aligned.

## Remediation contract

- Preserve the digest-pinned Node Alpine base image.
- Preserve exact package-version pinning; do not fall back to mutable package names.
- Pin both OpenSSL runtime packages to `3.5.9-r1` consistently across Dockerfile and supply-chain policy guards.
- Pin Next.js to `16.4.6` in `package.json` and `package-lock.json`, including `@next/env` and all optional SWC platform packages with npm registry integrity hashes.
- Keep negative tests that reject unpinned OpenSSL installs and runtime-stage bypasses.
- In scheduled recovery, validate required evidence after a successful restore and preserve a small failure-context artifact after earlier failures; do not let a missing-artifact upload create a second, misleading failure when the build itself has already failed.
- Require exact-head container build, minimal rootless runtime verification, SPDX SBOM generation, HIGH/CRITICAL vulnerability rejection, rollback/volume-restore proof and immutable artifact upload.
- Do not weaken upload failures or evidence checks to make CI pass.

## Scope

This remediation is repository-wide supply-chain maintenance and must remain independent of product-feature PRs such as Mentor Rive v2.
