# home-service-dwl-guile

**A GNU Guix Home service for configuring dwl with GNU Guile Scheme.**

This repository provides a Guix Home integration for the Guile-configurable dwl compositor. It is a supporting WARENA configuration project—not a desktop distribution, standalone practice domain or commercial service.

**Maintainer:** Don Feloh · [@donfelohke](https://github.com/donfelohke)

## Read before use

Start with the [Org-mode implementation and installation guide](README.org). Review the service interface, configuration examples, package source and channel provenance before applying it to a host.

This repository is related to [engstrand-config/home-service-dwl-guile](https://github.com/engstrand-config/home-service-dwl-guile). Preserve upstream attribution and licence obligations. The upstream channel example and fingerprint in historical notes refer to upstream; they are not this fork's channel declaration. Do not copy them as this fork's fingerprint or invent a replacement.

The current default package definition fetches the upstream engstrand-config/dwl-guile v2.0.2 tag; it does not automatically package the separate WARENA-maintained [dwl-guile fork](https://github.com/donfelohke/dwl-guile). The custom package field permits an operator override, but that fork has not been validated through this Home service.

## Validation requirements

A documentation example is not proof of successful installation. Record:

- this repository's commit and upstream base/revision;
- Guix version and channel commits, including fingerprint sources;
- target architecture and package revisions;
- evaluation/build results and complete logs;
- generated Home configuration and activation result;
- compositor launch, display/input behavior and Guile configuration outcome;
- rollback/recovery behavior and untested configurations.

Keep evaluation, build, activation and runtime checks distinct. A successful evaluation does not establish a working compositor session.

## Related repositories and documentation

- [dwl-guile](https://github.com/donfelohke/dwl-guile) — related compositor project.
- [WARENA](https://github.com/donfelohke/WARENA) — engineering policy, reproducibility and provenance.
- [FELOH Corpus](https://github.com/donfelohke/feloh-corpus) — shared identity and governance.
- [Documentation index](docs/README.md) — project-specific records and provenance.

Preserve upstream source identity, licence notices and local-delta records. Prefer small, reviewable configuration changes.

**ONLY NAKEBUSEN TRANSACTS.** This repository is not a commercial checkout or booking interface.

---

**WARENA · CAPABILITY · GRIT**  
**Freedom Is a System.**
