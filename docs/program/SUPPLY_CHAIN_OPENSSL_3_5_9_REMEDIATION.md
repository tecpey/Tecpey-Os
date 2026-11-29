# Supply-chain freshness remediation — November 2026

## Problem

The production Alpine runtime first used `libcrypto3/libssl3=3.5.8-r0`; PR #745 moved the pin to `3.5.9-r0`. Alpine v3.24 later advanced its x86_64 repository to `3.5.9-r1` (published November 18, 2026). The November 23 scheduled recovery run therefore failed because the pinned `3.5.9-r0` packages no longer matched the repository, stopping the image build before PostgreSQL/Redis recovery evidence could be produced.

## Additional dependency-security finding

The repository remained on Next.js `16.3.8` after the October 8 merge. The October 14 advisories include a critical Cache Components RCE (requires a `use cache` function returning multiple typed arrays), a critical Image Optimization RCE (glibc-based Linux; mitigated by `sharp >= 0.35.5`, already present in this lockfile), and a high Server Actions DoS (requires at least one exposed Server Action). Targeted source search found no `use cache`/`cacheComponents` use. Three module-level `use server` files exist, but their current import graph points to server-only profile/layout code; public client-reachable Server Action exposure is not confirmed and requires runtime verification. The November 3 SVG-rejection-bypass advisory is a credible exposure path: TecPey is self-hosted, uses `next/image` in multiple UI components, ships public SVG assets, and relies on the default `dangerouslyAllowSVG: false`; the advisory says self-hosted `/_next/image` can still process attacker-supplied SVG through Next.js `16.4.2`. The custom proxy matcher explicitly excludes `/_next/image`, so this route is handled directly by Next.js. We have not yet proven that an untrusted actor can supply an SVG URL accepted by the current image source policy; classify this as a potential exposure requiring the patch, not a confirmed exploit. The app has no Edge runtime declaration, and targeted source search found no direct upstream `Response` forwarding. Upgrade the exact `next` runtime dependency and lockfile to `16.4.6`, outside the affected ranges and including the November 3 security fixes, for patched 16.x Active LTS currency. Keep Node.js 22, React 19, lockfile integrity values, and musl-specific SWC binary aligned.

## Secret-scanning resilience finding

The November 8 scheduled full-history scan failed before Gitleaks started: GitHub returned HTTP 504 while serving the checksum-pinned Gitleaks 8.30.1 release archive. The scanner had no bounded retry policy, and the unconditional artifact upload then emitted a second failure because the scan had not produced files.

The scanner now retries both immutable downloads with bounded timeouts and retry windows, preserves only a small non-secret failure-context record when no scan result exists, verifies required redacted result files on successful completion, and uploads evidence only when evidence exists. The exact Gitleaks version, release commit, archive/config SHA-256 checks, redaction, full-history scope and exact-head binding remain unchanged.

## Recurring vulnerability and package-freshness detection

The operational recovery drill runs weekly on Monday and caught the Alpine pin drift, but it does not perform the Trivy runtime-library vulnerability gate. The container supply-chain workflow previously ran only on pull requests and pushes, so new CVEs disclosed after a successful release could remain unscanned until another code change. The workflow now runs a separate weekly scan on Tuesday; its publish job remains restricted to `push` events, so scheduled scans build, generate SBOM, scan and exercise rollback without publishing or signing a new release image.

## Repository merge-governance gap

The active `Protect main` ruleset currently requires only the `Quality Checks` status context and sets `required_approving_review_count: 0` with no named required reviewers. The supply-chain, secret-scanning, recovery, tenant-RLS and browser/security workflows are therefore not mandatory merge gates under the repository ruleset, even though they are valuable CI signals. This PR does not mutate repository settings. Until the owner explicitly approves a ruleset change, this remediation is held to the stricter operational bar: every exact-head workflow must pass and an independent reviewer must approve the same head before any merge.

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
