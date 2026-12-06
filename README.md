# home-service-dwl-guile

A GNU Guix Home service for configuring the dwl Wayland compositor with GNU Guile Scheme.

**Maintainer:** Felix Lwova · Don Feloh · [@donfelohke](https://github.com/donfelohke)  
**Ecosystem role:** Supporting WARENA integration project.

This repository packages a Guix Home integration for dwl-guile. It is a supporting configuration/service layer, not a separate desktop distribution, commercial service or practice domain.

## Read before installing

Start with the [Org-mode implementation and installation guide](README.org). It describes the service interface, configuration and upstream relationship.

This repository is a WARENA-maintained fork/integration related to [engstrand-config/home-service-dwl-guile](https://github.com/engstrand-config/home-service-dwl-guile). Preserve upstream attribution and licence obligations. The upstream channel example and fingerprint in the notes refer to upstream; they are not this fork's channel declaration. Do not copy them as this fork's fingerprint or invent a replacement.

Inspect the current source, Guix channel history and package definitions before applying the service to a host.

## Validation requirements

A documentation example is not proof of a successful installation. Before reporting a validated setup, record:

- this repository's exact commit and the upstream base/revision;
- Guix version and channel commits, including the source of every channel fingerprint;
- target system architecture and relevant package revisions;
- Guix evaluation/build result and complete logs;
- generated Home configuration and activation result;
- compositor launch, display/input behavior and Guile configuration outcome;
- rollback and recovery behavior;
- known incompatibilities and untested configurations.

Keep evaluation, build, activation and runtime checks as separate results. A successful Guix evaluation does not establish a working compositor session.

## Relationship to dwl-guile and WARENA

- [dwl-guile](https://github.com/donfelohke/dwl-guile) — the related Guile-configurable compositor project.
- [WARENA](https://github.com/donfelohke/WARENA) — CAPABILITY systems engineering, native-first and libre-first policy, reproducibility and technical provenance.
- [FELOH Corpus](https://github.com/donfelohke/feloh-corpus) — shared identity and evidence governance.

This repository is a supporting WARENA engineering artefact, not a parent project or separate practice. **ONLY NAKEBUSEN TRANSACTS.**

## Documentation and stewardship

- [Implementation guide](README.org).
- [Documentation index](docs/README.md).
- [Configuration provenance](docs/ASSET-AND-CONFIGURATION-PROVENANCE-2026-11-24.md).

Prefer small, reviewable configuration changes. Preserve upstream source identity, document the local delta and keep channel provenance explicit.

---

**WARENA · CAPABILITY · GRIT**  
**Freedom Is a System.**

## Canonical alignment · 27 November 2026

See [home-service ecosystem alignment](docs/ECOSYSTEM-ALIGNMENT-2026-11-24.md) for the dated cross-project definitions, evidence boundaries and repository-specific responsibilities.


## Software freedom and licence provenance

The ecosystem's binding software-freedom baseline is recorded in the [FELOH Corpus Software Freedom and GPL Governance Decision](https://github.com/donfelohke/feloh-corpus/blob/main/docs/decisions/DEC-2026-11-29-002-GPL-SOFTWARE-FREEDOM-GOVERNANCE.md). This project must preserve its upstream licence notices, imported component licences and local modification provenance. Do not replace the mixed upstream licence files or assume that the repository-level licence overrides component-level terms. See the decision for compatibility and release checks.


## Default package source and fork boundary

The current default package definition deliberately fetches the upstream `engstrand-config/dwl-guile` v2.0.2 tag; it does not automatically package the separate WARENA-maintained `donfelohke/dwl-guile` fork. The custom `package` field permits an operator override, but the fork has not yet been validated through this Home service. See [the package-source and fork-boundary audit](docs/DEFAULT-PACKAGE-SOURCE-AND-FORK-BOUNDARY-2026-11-30.md) before changing the default.


## Beauty × Movement ecosystem architecture · 2 December 2026

- [Canonical Beauty × Movement — Ecosystem Architecture](https://github.com/donfelohke/feloh-corpus/blob/main/docs/BEAUTY-MOVEMENT-ECOSYSTEM-ARCHITECTURE-2026-12-02.md) — shared domain matrix, practice responsibilities, research and business boundaries, content/events, governance and R&D roadmap.

## Portfolio-wide quality and navigation

Use the [FELOH GitHub Portfolio — Experience, Documentation and Assurance Standard](https://github.com/donfelohke/feloh-corpus/blob/main/docs/FELOH-GITHUB-PORTFOLIO-QUALITY-AND-ASSURANCE-STANDARD-2026-12-02.md) for shared requirements covering navigation, design, copy, accessibility, working interactions, links, engagement, security and evidence-based release claims. This standard complements this repository's specialist README and documentation; it does not override the owning project's technical or commercial authority.

## Project-specific quality and assurance

- [Quality, documentation and release assurance review](docs/QUALITY-AND-ASSURANCE-2026-12-03.md) — current project-specific standards, priorities and evidence required for trustworthy publication or release.

## Portfolio technology and tooling · 6 December 2026

See the [FELOH Technology & Tooling Execution Register](https://github.com/donfelohke/feloh-corpus/blob/main/docs/FELOH-TECHNOLOGY-AND-TOOLING-EXECUTION-REGISTER-2026-12-06.md) for the cross-pursuit capability map, technology candidates, repository ownership, adoption gates and evidence requirements. This register does not override this repository's domain-specific source of truth.
