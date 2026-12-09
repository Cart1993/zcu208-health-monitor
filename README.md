# ZCU208 Health Monitor — AXI4-Lite BIT & Watchdog IP

> Custom SystemVerilog AXI4-Lite peripheral for the AMD Zynq UltraScale+ RFSoC (ZCU208)
> providing **Built-In Test (BIT)**, a **hardware watchdog** and **bitstream traceability**,
> controlled from **embedded Linux (PetaLinux)** running on the APU.

![Status](https://img.shields.io/badge/status-in%20development-yellow)
![Board](https://img.shields.io/badge/board-ZCU208-red)
![Vivado](https://img.shields.io/badge/Vivado-2023.2-blue)
![PetaLinux](https://img.shields.io/badge/PetaLinux-2023.2-blue)
![HDL](https://img.shields.io/badge/HDL-SystemVerilog-green)

---

## 1. Overview

This project is the first of a series of heterogeneous-system examples on the ZCU208.
It focuses on the **control path** between the Application Processing Unit (APU, Cortex-A53
running Linux) and the Programmable Logic (PL), using design practices common in
defence and aerospace electronics:

| Practice                         | How it is addressed in this project                                   |
|----------------------------------|-----------------------------------------------------------------------|
| Built-In Test (PBIT / CBIT / IBIT) | LFSR pattern generator + checker in the PL, triggered and read by Linux |
| Fault detection                  | Hardware watchdog that Linux must periodically service                 |
| Configuration management         | ID, version, build timestamp and git hash readable from registers      |
| Fault latching                   | Sticky status bits and error counters, cleared only explicitly         |
| Interface definition             | Register map documented in an Interface Control Document (ICD)         |
| Verification                     | SystemVerilog testbench with SVA assertions before hardware testing    |
| Reproducibility                  | Vivado and PetaLinux projects regenerated from scripts, not committed  |
| Requirements traceability        | Every requirement (`REQ-xxx`) linked to RTL, test and result           |

## 2. System architecture

```
 ┌──────────────────────── Zynq UltraScale+ RFSoC (ZCU208) ────────────────────────┐
 │                                                                                 │
 │   PS ─ APU (Cortex-A53, PetaLinux)                 PL (FPGA fabric)             │
 │   ┌──────────────────────────────┐                ┌───────────────────────────┐ │
 │   │ health_monitor_app (C)       │                │ health_monitor (SV IP)    │ │
 │   │   - PBIT at boot             │   M_AXI_HPM0   │  ┌─────────────────────┐  │ │
 │   │   - watchdog kick            │ ──AXI4-Lite──▶ │  │ AXI4-Lite regs      │  │ │
 │   │   - IBIT on demand           │                │  ├─────────────────────┤  │ │
 │   │   - status logging           │                │  │ Version / ID block  │  │ │
 │   ├──────────────────────────────┤                │  │ BIT engine (LFSR)   │  │ │
 │   │ UIO driver (/dev/uioX)       │ ◀───IRQ─────── │  │ Watchdog            │  │ │
 │   └──────────────────────────────┘   pl_ps_irq0   │  │ Error counters      │  │ │
 │                                                   │  └─────────────────────┘  │ │
 │                                                   └────────────┬──────────────┘ │
 └─────────────────────────────────────────────────────────────────┼───────────────┘
                                                                   ▼
                                                          User LEDs (status)
```

Details: [`docs/architecture/`](docs/architecture/)

## 3. Repository structure

```
zcu208-health-monitor/
├── README.md                  ← this file
├── LICENSE
├── CHANGELOG.md               ← version history (Keep a Changelog + SemVer)
├── Makefile                   ← top-level entry point (make hw, make sw, make sim ...)
├── .gitignore
│
├── docs/                      ← documentation, written before the code
│   ├── requirements/          ← requirements list (REQ-xxx) and traceability matrix
│   ├── icd/                   ← Interface Control Document: register map
│   ├── architecture/          ← block diagrams, clocking and reset strategy
│   ├── verification/          ← verification plan and simulation reports
│   └── images/                ← figures used by the docs
│
├── hw/                        ← everything related to the PL
│   ├── rtl/                   ← synthesizable SystemVerilog source
│   ├── tb/                    ← testbenches, SVA assertions, simulation scripts
│   ├── constraints/           ← XDC files (pins, timing)
│   ├── ip/                    ← IP packaging scripts (component.xml is generated)
│   ├── scripts/               ← Vivado Tcl: project, block design, build, version stamp
│   └── build/                 ← generated output (ignored by git)
│
├── sw/                        ← everything that runs on the APU
│   ├── petalinux/             ← PetaLinux project (only project-spec/ and config tracked)
│   ├── app/                   ← user-space application in C (health_monitor_app)
│   ├── drivers/               ← optional kernel driver (later stage)
│   └── scripts/               ← deployment helpers (copy to board, run tests)
│
├── scripts/                   ← global helpers (environment setup, full build)
│
└── .github/
    └── workflows/             ← CI: RTL lint + simulation with open-source tools
```

**Rule of thumb:** only *sources* are committed (RTL, Tcl, C, configs, docs).
Anything a tool can regenerate (Vivado projects, `.runs/`, `.xsa`, `.bit`, PetaLinux
`build/` and `images/`) is ignored. Release binaries are published in
[GitHub Releases](../../releases), not in the git history.

## 4. Requirements

| Tool              | Version | Purpose                                 |
|-------------------|---------|-----------------------------------------|
| AMD Vivado        | 2023.2  | Synthesis, implementation, simulation   |
| AMD PetaLinux     | 2023.2  | Embedded Linux build                    |
| Ubuntu (host)     | 22.04   | Supported PetaLinux 2023.2 host         |
| git               | ≥ 2.30  | Version control                         |
| Verilator (opt.)  | ≥ 5.0   | Lint in CI                              |

**Hardware:** AMD ZCU208 evaluation kit, SD card, USB-UART cable, Ethernet (recommended).

## 5. Quick start

> ⚠️ Commands are placeholders until each phase is implemented.

```bash
# 1. Clone
git clone https://github.com/<your-user>/zcu208-health-monitor.git
cd zcu208-health-monitor

# 2. Load tool environments
source scripts/env.sh            # sources Vivado 2023.2 and PetaLinux 2023.2

# 3. Run RTL simulation
make sim

# 4. Build hardware (bitstream + XSA)
make hw

# 5. Build Linux images (BOOT.BIN, image.ub, rootfs)
make sw

# 6. Copy to SD card and boot the ZCU208, then on the target:
health_monitor_app --pbit
```

## 6. Register map (summary)

Full definition, bit by bit, in the ICD [`docs/icd/icd.md`](docs/icd/icd.md) (HM-ICD-001).
Requirements in [`docs/requirements/`](docs/requirements/).

| Offset | Name          | Access | Description                                  |
|--------|---------------|--------|----------------------------------------------|
| 0x00   | `ID`          | RO     | Magic number `0x484D4F4E` ("HMON")           |
| 0x04   | `VERSION`     | RO     | MAJOR.MINOR.PATCH                            |
| 0x08   | `BUILD_TIME`  | RO     | Build time (Unix epoch)                      |
| 0x0C   | `GIT_HASH`    | RO     | Short git commit hash of the build           |
| 0x10   | `BUILD_INFO`  | RO     | Build flags (dirty tree)                     |
| 0x14   | `SCRATCH`     | RW     | Read/write test register                     |
| 0x18   | `CONTROL`     | RW     | BIT start, fault injection, watchdog enable/lock |
| 0x1C   | `STATUS`      | RO     | Live BIT and watchdog state                  |
| 0x20   | `EVENT`       | W1C    | Sticky event and error flags                 |
| 0x24   | `IRQ_ENABLE`  | RW     | Interrupt enable per event                   |
| 0x28   | `WDG_TIMEOUT` | RW     | Watchdog timeout (µs)                        |
| 0x2C   | `WDG_KICK`    | WO     | Watchdog service (key `0x5AFEC0DE`)          |
| 0x30   | `WDG_COUNT`   | RO     | Watchdog remaining time (µs)                 |
| 0x34   | `ERR_COUNT`   | RO     | Saturating error counter                     |

## 7. Development roadmap

- [x] **Phase 0** – Repository structure, README, `.gitignore`
- [x] **Phase 1** – Requirements and ICD (register map)
- [ ] **Phase 2** – RTL in SystemVerilog + testbench with SVA
- [ ] **Phase 3** – IP packaging and Vivado block design (Tcl)
- [ ] **Phase 4** – PetaLinux project, device tree and UIO
- [ ] **Phase 5** – Linux application in C
- [ ] **Phase 6** – Hardware validation on ZCU208 and test report
- [ ] **Phase 7** – CI (lint + simulation) and release `v1.0.0`

## 8. Version control conventions

- **Branches:** `main` (always buildable, tagged releases) · `develop` · `feature/<name>`
- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/)
  (`feat(rtl): add watchdog`, `docs(icd): define STATUS register`, `fix(tb): ...`)
- **Versioning:** [Semantic Versioning](https://semver.org/). The tag `vX.Y.Z` matches
  the value in the `VERSION` register of the bitstream.

## 9. References

- UG1144 – PetaLinux Tools Reference Guide (2023.2)
- UG1137 – Zynq UltraScale+ MPSoC Software Developer Guide
- UG1410 – ZCU208 Evaluation Board User Guide
- UG949 – UltraFast Design Methodology Guide for Vivado
- UG1037 – Vivado AXI Reference Guide
- EUROCAE ED-80 / RTCA DO-254 – Design Assurance Guidance for Airborne Electronic Hardware

## 10. License

MIT – see [LICENSE](LICENSE).

## Author

**<Your Name>** – Electronic Engineer, Embedded Systems & FPGA
[LinkedIn](https://www.linkedin.com/in/<your-profile>) · [GitHub](https://github.com/<your-user>)
