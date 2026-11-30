---
paths:
  - '*'
---

# infinity-setup

A Rust CLI that automates the setup and configuration of Linux machines across
distributions, driven by a declarative `.isetup` TOML manifest. Modules
translate the manifest into concrete commands per distribution through the
templates in `templates/`.

- ADR-0003: the `.isetup` manifest format.
- ADR-0004: template-driven command translation (approach B).

Local tooling (tests, SonarQube) lives in `containers/` and runs with podman,
not docker.
