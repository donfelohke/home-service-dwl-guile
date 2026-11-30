# Default package source and fork boundary — 2026-11-30

**Status:** source-level audit; no package build, Guix evaluation, Home activation or compositor runtime test is claimed.

## What the current code actually selects

The default `dwl-guile` package in `dwl-guile/packages.scm` fetches:

- Repository: [`engstrand-config/dwl-guile`](https://github.com/engstrand-config/dwl-guile)
- Tag: `v2.0.2`
- Resolved signed commit: `c671e3d17996040447765976f7be58819e9181ec`
- The package definition pins `version` to `2.0.2` and constructs the source URL from that upstream repository and tag.

It does **not** currently fetch the separate WARENA-maintained fork [`donfelohke/dwl-guile`](https://github.com/donfelohke/dwl-guile).

## Relationship to the WARENA fork

At the time of this audit, the WARENA fork's main head is `8a99db82d027b535fb20f94c4157c1934cd2481e`. GitHub's comparison against upstream main reports the fork as 26 commits ahead and zero commits behind, with merge base `3b9eb86637777a8f82211114a9c38d1c1ede03f7`.

The WARENA fork has its own local-source package expression in its root `guix.scm`, currently versioned `2.0.3`. That expression is a separate build entry point; it is not imported by this Home service's `dwl-guile/packages.scm`.

## Current disposition

Keep the Home service's default on the explicitly pinned upstream `v2.0.2` source until a reviewed integration change is ready. This avoids silently switching the service to a different fork and source tree before the package hash, build closure and runtime compatibility have been established.

The Home service's `package` configuration field already permits an operator to supply a custom package. That is an override mechanism, not evidence that the WARENA fork has been packaged or tested through this service.

## Acceptance gates before changing the default

1. Select and record the intended WARENA fork commit (not a moving branch).
2. Produce and verify the Guix source hash using the target Guix revision.
3. Evaluate the package expression in a pinned Guix environment.
4. Build the package and preserve full logs and output provenance.
5. Evaluate a minimal Home configuration with the service and custom package.
6. Build the Home generation without activating it on a production host.
7. Test activation, Shepherd lifecycle, configuration reload, session startup, input/output and REPL behavior in an isolated test environment.
8. Test rollback and recovery.
9. Reconcile upstream notices, local patch provenance and the package's exact license boundary.

A package evaluation is not a package build. A package build is not Home activation. Home activation is not proof of a stable graphical session.

## Channel provenance

The fork's `.guix-channel` and `.guix-authorizations` currently mirror the corresponding upstream files. The README's upstream channel-introduction example and fingerprint are historical upstream provenance, not a verified introduction declaration for this fork. Do not invent a new fingerprint or replace the authorized keys without inspecting the actual channel history and signing-key provenance.

## Evidence references

- [Current WARENA fork package expression](https://github.com/donfelohke/dwl-guile/blob/main/guix.scm)
- [Current Home service package expression](https://github.com/donfelohke/home-service-dwl-guile/blob/main/dwl-guile/packages.scm)
- [Upstream v2.0.2 commit](https://github.com/engstrand-config/dwl-guile/commit/c671e3d17996040447765976f7be58819e9181ec)
- [WARENA fork head](https://github.com/donfelohke/dwl-guile/commit/8a99db82d027b535fb20f94c4157c1934cd2481e)
