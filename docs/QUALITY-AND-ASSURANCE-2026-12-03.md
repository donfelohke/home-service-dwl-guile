# home-service-dwl-guile — Guix integration and configuration assurance

**Review date:** 2026-12-03  
**Scope:** Guix channel provenance, package definitions, Home service modules, patches and activation behaviour.

## Source and provenance

Document the channel URL, authorized signing keys, pinned commit, package source and patch series. Preserve the deliberate boundary between the upstream package source and any WARENA fork. Changing the default source requires an explicit decision, provenance update and compatibility evidence.

## Validation pipeline

1. Authenticate and evaluate the declared Guix channel.
2. Evaluate package definitions and all supported variants.
3. Build the package from a clean store state where practical.
4. Evaluate Home service configuration with minimal and representative configurations.
5. Test generated files and service activation.
6. Test user overrides and configuration precedence.
7. Test idempotent reconfiguration.
8. Test rollback, removal and recovery without damaging unrelated user configuration.
9. Verify patch applicability against the pinned upstream revision.
10. Record platform and Guix version constraints.

## Documentation and copy

The README should explain what the service configures, what it deliberately does not manage, prerequisites, minimal example, options, activation behaviour, source selection, troubleshooting and rollback. Label untested combinations explicitly. Avoid implying that a successful Scheme evaluation proves a working graphical session.

## Security and maintainability

Use least privilege, avoid writing secrets into generated configuration, validate file permissions and preserve user-owned data. Keep patches small, attributed and linked to upstream discussion where available. Track upstream drift and define a review trigger when the pinned source changes.

## Release evidence

Record channel commit, package source commit, Guix version, host system, evaluated configuration, build result, activation test, rollback result and known limitations. A green workflow is not proof of successful use on every host.
