# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Versioning rules for this project:

- **MAJOR** – incompatible change in the register map (ICD): a register is moved,
  removed or its meaning changes. Software written for the previous version may break.
- **MINOR** – backward-compatible new functionality: a new register, a new bit in an
  existing register, a new application option.
- **PATCH** – bug fix that does not change the interface.

The `VERSION` register of the bitstream (offset `0x04`) always matches the git tag
`vMAJOR.MINOR.PATCH` of the release it was built from.

Change categories: `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`.

---

## [Unreleased]

### Added
- Repository structure for hardware (`hw/`), software (`sw/`) and documentation (`docs/`).
- `README.md` with project overview, architecture, preliminary register map and roadmap.
- `.gitignore` for Vivado, PetaLinux 2023.2 (per UG1144), simulation and C build output.
- `LICENSE` (MIT) and this `CHANGELOG.md`.
- Requirements specification `docs/requirements/requirements_spec.md` (HM-SRS-001 rev. A, baselined).
- Interface Control Document `docs/icd/icd.md` (HM-ICD-001 rev. A, baselined).
- RTL architecture document `docs/architecture/hm_architecture.md` (HM-ARCH-001 rev. A).
- RTL package `hw/rtl/hm_pkg.sv` with register map and constants from HM-ICD-001.
- AXI4-Lite slave interface `hw/rtl/hm_axil_if.sv`.
- Requirements traceability matrix `docs/requirements/traceability_matrix.md` (HM-RTM-001 rev. A).

### Changed
- README register map updated to match HM-ICD-001 rev. A.

<!--
================================================================================
EXAMPLE of how future entries will look. Remove this block when the first
real release is published.
================================================================================

## [0.2.0] - YYYY-MM-DD

### Added
- `health_monitor` AXI4-Lite slave in SystemVerilog (REQ-001 … REQ-006).
- Watchdog module with configurable timeout and sticky timeout flag (REQ-010).
- Self-checking testbench with SVA assertions on the AXI4-Lite protocol.

### Changed
- `STATUS` register bit 1 is now write-1-to-clear (W1C) instead of read-to-clear.
  See ICD rev. B.

### Fixed
- `BRESP` returned `OKAY` for writes to unmapped addresses; now returns `SLVERR`.

## [0.1.0] - YYYY-MM-DD

### Added
- Requirements specification and Interface Control Document (ICD) rev. A.
-->

[Unreleased]: https://github.com/<your-user>/zcu208-health-monitor/commits/main
