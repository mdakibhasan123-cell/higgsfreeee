# Higgsfree source audit and execution report

**Audit date:** 29 December 2026  
**Source:** `higgsfree-main.zip` supplied for this review  
**Project version:** 0.2.0  
**Review status:** Static source review completed; runtime verification blocked by package-registry network access.

## Executive summary

The source is a substantial browser-first Next.js application with 13 page components, three server pass-through routes, provider-specific client adapters, IndexedDB-backed media storage, archive import/export, and a broad automated test suite. The ZIP archive is valid and extracted successfully.

The project is **not approved for production deployment in its supplied dependency state**. The checked-in lockfile pins Next.js 16.4.6. Next.js published a December 2026 security release fixing multiple vulnerabilities affecting versions through 16.5.1; the patched line is 16.5.2. The repository's version is inside the affected range. The exact exploitability of each advisory depends on the route/configuration conditions described by Next.js, but the dependency should be upgraded before public deployment.

A second security concern is the Wivy media proxy's URL validation: it rejects literal IPs and local hostnames, but does not verify the DNS answers for an otherwise public-looking hostname. This leaves a potential DNS-rebinding/private-address SSRF gap if the upstream result URL or its redirect destination is malicious or compromised.

No code or dependency changes were made during this pass. This is deliberate: package installation could not be completed because the environment could not resolve `registry.npmjs.org`, so editing the lockfile or claiming a verified patch would be unsafe.

## Stage 1 — Archive and source inventory

- ZIP integrity: **PASS** (`unzip -t` reported no errors).
- Extraction: **PASS**.
- Runtime present: Node.js 22.16.0.
- Declared package manager: pnpm 11.24.0 via `packageManager`.
- Direct `pnpm` executable: unavailable.
- Corepack bootstrap: attempted; failed while fetching pnpm from `registry.npmjs.org` (`EAI_AGAIN`).
- Source inventory: 13 `page.tsx` files; 30 files under `src/app`; three API route handlers.
- Tests discovered: 51 test files and 592 `it`/`test` declarations by static search. These counts are not test results.

## Stage 2 — Security findings

### S1 — Upgrade Next.js before deployment

**Severity: High / production blocker**  
**Evidence:** `package.json` declares `next: ^16.4.6`; `pnpm-lock.yaml` resolves `next@16.4.6`.

The Next.js December 2026 security release says 16.5.2 contains fixes for high- and moderate-severity issues and lists affected versions through 16.5.1. The source lockfile's 16.4.6 is within that affected range. Relevant advisories include streaming Route Handler HEAD denial of service and cross-origin App Router prefetch XSS under specific conditions. The app has GET route handlers, including Wivy media handling that returns a streamed response, so the HEAD/streaming condition warrants particular attention.

**Required action:** Upgrade to the current patched stable 16.5.x release (the reviewed release feed showed 16.5.3), regenerate `pnpm-lock.yaml` with the declared pnpm version, then run the complete CI workflow. Do not deploy the existing 16.4.6 lockfile publicly.

References:
- https://nextjs.org/blog/december-2026-security-release
- https://github.com/vercel/next.js/security/advisories/GHSA-88fg-wmqf-r2vf
- https://github.com/vercel/next.js/security/advisories/GHSA-v7pf-f7p7-pj9g

### S2 — Wivy media proxy DNS rebinding / SSRF hardening

**Severity: Medium-High / hardening required**  
**Evidence:** `src/shared/wivy-proxy.ts` validates scheme, port, credentials, IP literals and local-looking hostnames in `isWivyOutputUrl`; `src/server/wivy-proxy.ts` then fetches the URL and up to three redirects.

The check does not resolve the hostname and reject private, loopback, link-local, multicast, reserved or otherwise non-public DNS answers. A public-looking hostname can resolve to a private address, and DNS can change between validation and fetch. This is not proof of an exploitable SSRF in the current Wivy service, but the hostname-only test is not a complete network boundary.

**Required action:** Prefer a documented Wivy media-host allowlist if the provider can supply one. Otherwise resolve and validate every A/AAAA answer and pin the validated address for the actual connection (including redirects), or use an outbound egress policy that blocks private and metadata ranges. Add tests for IPv4/IPv6 private, loopback, link-local, IPv4-mapped IPv6 and rebinding cases.

### S3 — Third-party session recording and localStorage keys

**Severity: Medium / privacy and threat-model issue**  
**Evidence:** `src/app/layout.tsx` loads Google Analytics and Clarity in production. `SECURITY.md` documents that Clarity can record unmasked prompt text displayed in the UI. API keys are stored in localStorage, so any script executing on the app origin can read them.

This behavior is disclosed in the repository's security documentation, but it remains a meaningful trust and privacy trade-off for a browser app that stores provider credentials.

**Recommended action:** For a privacy-first deployment, disable Google Analytics and Clarity by default or make telemetry an explicit opt-in. If retaining Clarity, configure masking/blocking for prompt text, saved-generation text and key previews; verify the configuration in a production browser session. Keep CSP and third-party script permissions as narrow as possible.

### S4 — CSP includes unsafe-inline

**Severity: Medium / defense-in-depth limitation**  
**Evidence:** `src/app/layout.tsx` sets `script-src 'self' 'unsafe-inline'` plus analytics hosts. The security documentation explicitly notes this weakens CSP's ability to block script injection and positions the policy primarily as an exfiltration restriction.

**Recommended action:** Evaluate a nonce- or hash-based CSP compatible with the deployed Next.js version and static prerendering approach. Do not remove `unsafe-inline` without validating Next's bootstrap and hydration scripts in a production build. Keep the existing `frame-ancestors 'none'` response header (Vercel and standalone Docker configuration) because `frame-ancestors` is not enforced from a CSP meta element.

### Positive controls observed

- The three provider proxies route to fixed upstream API origins and restrict accepted paths/methods.
- Provider keys are validated as a single printable bearer token and are not intentionally logged or persisted by the proxy code.
- Request body sizes and upstream timeouts are bounded.
- Redirects from the provider APIs are not followed when they could forward credentials.
- ByteDance media redirects are checked against an exact host allowlist.
- Replicate output URLs are constrained to HTTPS `replicate.delivery` hosts.
- Wivy result downloads do not forward the Wivy key to the media host.
- Proxy responses use `Cache-Control: no-store`; streamed media responses set `nosniff` and a restrictive sandbox CSP.
- Imported archive/media handling has dedicated validation tests and source code paths.
- No `dangerouslySetInnerHTML`, `eval`, `new Function` or `use server` declaration was found in the searched application source.

## Stage 3 — Build, lint, typecheck and tests

**Status: NOT RUN — environment blocker.**

The repository has no `node_modules` directory and pnpm is not installed. `corepack pnpm --version` attempted to download pnpm 11.24.0 but failed with DNS resolution error `EAI_AGAIN registry.npmjs.org`. Therefore it was not possible to run:

- `pnpm install --frozen-lockfile`
- `pnpm typecheck`
- `pnpm lint`
- `pnpm test`
- `pnpm build`
- `pnpm start` smoke tests
- Docker image build/run

Do not interpret the 592 statically discovered test declarations as passing tests.

## Stage 4 — CI and deployment configuration review

- GitHub Actions already runs Node 22 and 24, frozen-lockfile install, typecheck, lint, Vitest, Next build and server smoke tests.
- The Dockerfile uses a Node 22 slim build/runtime, standalone Next output, and the unprivileged `node` runtime user.
- Docker Compose publishes host port 3000 by default to container port 80 and does not mount a data volume, consistent with the browser-local storage design.
- Vercel configuration adds `X-Content-Type-Options: nosniff` and `Content-Security-Policy: frame-ancestors 'none'`.
- `next.config.ts` mirrors those response headers for standalone Docker output.
- The build-time OpenRouter catalog loader catches network failures and returns an undefined catalog, matching the documented fallback behavior.

**Recommended CI addition:** add a dependency security audit (for example `pnpm audit --audit-level high`) and an explicit production smoke test for Wivy's GET media route with `HEAD`, plus Docker runtime smoke testing rather than image-build-only testing.

## Stage 5 — Provider integration review

Static review confirms dedicated client modules, payload modules and test files exist for OpenRouter, fal, Kie.ai, APIMart, Revana, ByteDance, Replicate and Wivy. Server-side pass-throughs exist for ByteDance, Replicate and Wivy only, consistent with the documented browser/CORS design.

**Not verified:** live provider authentication, billing, current provider schemas, real model generation, result polling, real media downloads or provider-side rate limits. Those require provider credentials and live network access. No credentials were supplied or used.

## Stage 6 — UI, performance and storage review

The source contains separate image/video composers, model picker, generation feed, favorites, settings, IndexedDB stores, cross-tab coordination, job resumption and archive import/export modules. Dedicated tests cover multiple areas including engine, providers, archive, storage and model catalog logic.

**Not verified:** browser rendering, responsive breakpoints, keyboard/screen-reader behavior, actual quota exhaustion, Safari eviction behavior, multi-tab race conditions, or end-to-end generation. These require a running browser build and should be covered in the next execution pass.

## Required next execution sequence

1. Restore registry access and install pnpm 11.24.0 using Corepack.
2. Upgrade Next.js to patched 16.5.x and regenerate the lockfile; inspect the resulting React Server Components dependency tree and audit all advisories.
3. Implement and test Wivy media DNS/egress hardening.
4. Decide whether production analytics and session recording should be opt-in; update UI/docs and CSP accordingly.
5. Run typecheck, lint, all 592+ tests, build, server smoke tests and Docker build/run.
6. Exercise provider integrations with test keys and low spend limits; record real results without inventing successful calls.
7. Perform browser-based responsive, accessibility, storage quota, import/export and multi-tab testing.
8. Rebuild the release ZIP and attach a final test/deployment report.

## Overall decision

**Current source:** promising architecture and meaningful automated coverage.  
**Production status:** HOLD until Next.js is upgraded and the full build/test pipeline passes.  
**Current changes:** audit report only; application source and dependency lockfile remain unchanged because dependency retrieval was blocked.
