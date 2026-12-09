# Health Monitor — Requirements Traceability Matrix

| Field        | Value                                          |
|--------------|------------------------------------------------|
| Document ID  | HM-RTM-001                                     |
| Revision     | A (draft)                                      |
| Requirements | HM-SRS-001 rev. A                              |
| Interface    | HM-ICD-001 rev. A                              |

This matrix links every requirement to the interface element that exposes it, the design
unit that implements it, and the verification activity that proves it.

**How it is filled in**

| Column        | Filled in during | Content                                                    |
|---------------|------------------|------------------------------------------------------------|
| ICD           | Phase 1          | Register, field or section of HM-ICD-001                   |
| Design unit   | Phase 1 (planned), confirmed in Phase 2 / 5 | RTL module or software file     |
| Verification  | Phase 1 (planned), confirmed in Phase 2 / 6 | Test case ID                    |
| Ver.          | Phase 1          | Method: T / A / I / D                                      |
| Status        | Phases 2 – 6     | `planned` → `implemented` → `passed` / `failed`            |

**Test case ID prefixes:** `SIM-` RTL simulation · `HW-` test on the ZCU208 ·
`ANA-` analysis · `INS-` inspection / review.

**Planned design units:** `hm_top.sv` (top level, LEDs), `hm_axil_if.sv` (AXI4-Lite
handshakes), `hm_regs.sv` (register file, address decode, events, IRQ, error counter),
`hm_bit.sv` (BIT engine), `hm_watchdog.sv` (watchdog), `hw/scripts/gen_version.tcl`
(build stamping), `sw/app/` (Linux application).

---

## 1. Hardware

| Requirement     | ICD                      | Design unit        | Verification                | Ver. | Status  |
|-----------------|--------------------------|--------------------|-----------------------------|------|---------|
| REQ-HM-GEN-001 | —                        | all RTL            | INS-01 code review          | I    | planned |
| REQ-HM-GEN-002 | §2 (`s_axi_aclk`)        | all RTL            | INS-01 code review          | I    | planned |
| REQ-HM-GEN-003 | §2                       | all RTL            | ANA-01 timing report        | A    | planned |
| REQ-HM-GEN-004 | §3 reset values          | all RTL            | SIM-01 reset values         | T    | planned |
| REQ-HM-GEN-005 | —                        | `hw/ip/`           | HW-01 IP in block design    | D    | planned |
| REQ-HM-BUS-001 | §2.1                     | `hm_axil_if`       | SIM-02 AXI protocol (SVA)   | T    | planned |
| REQ-HM-BUS-002 | §2, §3                   | `hm_axil_if`       | INS-01 code review          | I    | planned |
| REQ-HM-BUS-003 | §2.2                     | `hm_regs`          | SIM-03 byte strobes         | T    | planned |
| REQ-HM-BUS-004 | §2.2                     | `hm_axil_if`       | SIM-04 access latency       | T    | planned |
| REQ-HM-BUS-005 | §2.2                     | `hm_axil_if`       | SIM-05 simultaneous R/W     | T    | planned |
| REQ-HM-BUS-006 | §2.2                     | `hm_regs`          | SIM-06 unmapped access      | T    | planned |
| REQ-HM-BUS-007 | §2.2, §1.2 (RO)          | `hm_regs`          | SIM-06 unmapped access, SIM-07 write to RO | T | planned |
| REQ-HM-BUS-008 | `EVENT.ADDR_ERR`         | `hm_regs`          | SIM-06 unmapped access      | T    | planned |
| REQ-HM-ID-001  | `ID`                     | `hm_regs`          | SIM-08 identification, HW-02 | T   | planned |
| REQ-HM-ID-002  | `VERSION`                | `hm_regs`          | SIM-08, HW-02               | T    | planned |
| REQ-HM-ID-003  | `BUILD_TIME`             | `hm_regs`          | SIM-08, HW-02               | T    | planned |
| REQ-HM-ID-004  | `GIT_HASH`               | `hm_regs`          | SIM-08, HW-02               | T    | planned |
| REQ-HM-ID-005  | `BUILD_INFO.DIRTY`       | `hm_regs`          | SIM-08, HW-02               | T    | planned |
| REQ-HM-ID-006  | §3.2 – §3.5              | `gen_version.tcl`  | INS-02 build script review  | I    | planned |
| REQ-HM-SCR-001 | `SCRATCH`                | `hm_regs`          | SIM-09 scratch R/W, HW-03   | T    | planned |
| REQ-HM-BIT-001 | §4.1                     | `hm_bit`           | SIM-10 BIT pass             | T    | planned |
| REQ-HM-BIT-002 | §4.1, `STATUS.PBIT_COMPLETE` | `hm_bit`       | SIM-11 PBIT, HW-04          | T    | planned |
| REQ-HM-BIT-003 | `CONTROL.BIT_START`      | `hm_bit`, `hm_regs`| SIM-10 BIT pass, HW-05      | T    | planned |
| REQ-HM-BIT-004 | `STATUS`, `EVENT[1:0]`   | `hm_bit`, `hm_regs`| SIM-10, SIM-12              | T    | planned |
| REQ-HM-BIT-005 | `EVENT.BIT_START_BUSY`   | `hm_bit`, `hm_regs`| SIM-13 start while busy     | T    | planned |
| REQ-HM-BIT-006 | §4.1                     | `hm_bit`           | ANA-02 cycle count, SIM-10  | A, T | planned |
| REQ-HM-BIT-007 | `CONTROL.BIT_FAULT_INJ`  | `hm_bit`           | SIM-12 fault injection, HW-06 | T  | planned |
| REQ-HM-BIT-008 | §4.1                     | `hm_regs`          | SIM-14 access during BIT    | T    | planned |
| REQ-HM-WDG-001 | `CONTROL.WDG_EN` reset   | `hm_watchdog`      | SIM-01 reset values         | T    | planned |
| REQ-HM-WDG-002 | `CONTROL.WDG_EN`         | `hm_watchdog`      | SIM-15 watchdog timeout     | T    | planned |
| REQ-HM-WDG-003 | `WDG_TIMEOUT`, §4.2      | `hm_watchdog`      | ANA-03 counter range, SIM-15 | A, T | planned |
| REQ-HM-WDG-004 | `WDG_TIMEOUT`            | `hm_regs`          | SIM-16 timeout write protection | T | planned |
| REQ-HM-WDG-005 | `WDG_KICK`               | `hm_watchdog`      | SIM-17 valid kick, HW-07    | T    | planned |
| REQ-HM-WDG-006 | `WDG_KICK`, `EVENT.WDG_BAD_KICK` | `hm_watchdog` | SIM-18 invalid kick     | T    | planned |
| REQ-HM-WDG-007 | `EVENT.WDG_TIMEOUT`, §4.2 | `hm_watchdog`     | SIM-15, HW-08               | T    | planned |
| REQ-HM-WDG-008 | §4.2                     | `hm_watchdog`      | SIM-15 watchdog timeout     | T    | planned |
| REQ-HM-WDG-009 | `CONTROL.WDG_LOCK`       | `hm_regs`          | SIM-19 watchdog lock        | T    | planned |
| REQ-HM-WDG-010 | `WDG_COUNT`              | `hm_watchdog`      | SIM-17 valid kick           | T    | planned |
| REQ-HM-STS-001 | `EVENT`, §3.9            | `hm_regs`          | SIM-20 sticky / W1C         | T    | planned |
| REQ-HM-STS-002 | `ERR_COUNT`, §4.4        | `hm_regs`          | SIM-21 error counter        | T    | planned |
| REQ-HM-STS-003 | `ERR_COUNT`              | `hm_regs`          | SIM-22 counter saturation   | T    | planned |
| REQ-HM-STS-004 | `CONTROL.ERR_CNT_CLR`    | `hm_regs`          | SIM-21 error counter        | T    | planned |
| REQ-HM-IRQ-001 | §2 (`irq`)               | `hm_regs`          | INS-01, SIM-23 interrupt    | I, T | planned |
| REQ-HM-IRQ-002 | `IRQ_ENABLE`, §4.3       | `hm_regs`          | SIM-23 interrupt            | T    | planned |
| REQ-HM-IRQ-003 | `IRQ_ENABLE` reset       | `hm_regs`          | SIM-01, SIM-23              | T    | planned |
| REQ-HM-IRQ-004 | §4.3                     | `hm_regs`          | SIM-23 interrupt            | T    | planned |
| REQ-HM-LED-001 | §6                       | `hm_top`           | HW-09 LED observation       | D    | planned |
| REQ-HM-LED-002 | §6                       | `hm_top`           | HW-09 LED observation       | D    | planned |
| REQ-HM-LED-003 | §6                       | `hm_top`           | HW-06, HW-09                | D    | planned |
| REQ-HM-LED-004 | §6                       | `hm_top`           | HW-08, HW-09                | D    | planned |

## 2. Software

| Requirement    | ICD      | Design unit  | Verification                  | Ver. | Status  |
|----------------|----------|--------------|-------------------------------|------|---------|
| REQ-HM-SW-001 | §7       | `sw/app/`    | INS-03 code review            | I    | planned |
| REQ-HM-SW-002 | §5.1     | `sw/app/`    | HW-10 wrong ID detection      | T    | planned |
| REQ-HM-SW-003 | §5.1     | `sw/app/`    | HW-11 version mismatch        | T    | planned |
| REQ-HM-SW-004 | §5.1     | `sw/app/`    | HW-02 identification          | D    | planned |
| REQ-HM-SW-005 | §5.1     | `sw/app/`    | HW-04 PBIT report             | T    | planned |
| REQ-HM-SW-006 | §5.2     | `sw/app/`    | HW-05 IBIT                    | T    | planned |
| REQ-HM-SW-007 | §5.3     | `sw/app/`    | HW-07 watchdog serviced       | T    | planned |
| REQ-HM-SW-008 | §5.3     | `sw/app/`    | HW-08 watchdog timeout        | T    | planned |
| REQ-HM-SW-009 | §5.4     | `sw/app/`    | HW-08, HW-12 interrupt-driven | T    | planned |
| REQ-HM-SW-010 | —        | `sw/app/`    | HW-12 log review              | D    | planned |
| REQ-HM-SW-011 | §5.2     | `sw/app/`    | HW-06 BIT fault injection     | T    | planned |

## 3. Coverage summary

| Group | Requirements | Traced to ICD | Traced to design | Traced to test | Passed |
|-------|:------------:|:-------------:|:----------------:|:--------------:|:------:|
| GEN   | 5            | 3 (+2 n/a)    | 5                | 5              | 0      |
| BUS   | 8            | 8             | 8                | 8              | 0      |
| ID    | 6            | 6             | 6                | 6              | 0      |
| SCR   | 1            | 1             | 1                | 1              | 0      |
| BIT   | 8            | 8             | 8                | 8              | 0      |
| WDG   | 10           | 10            | 10               | 10             | 0      |
| STS   | 4            | 4             | 4                | 4              | 0      |
| IRQ   | 4            | 4             | 4                | 4              | 0      |
| LED   | 4            | 4             | 4                | 4              | 0      |
| SW    | 11           | 10 (+1 n/a)   | 11               | 11             | 0      |
| **Total** | **61**   | **58 (+3 n/a)** | **61**         | **61**         | **0**  |

`REQ-HM-GEN-001` (language), `GEN-005` (IP packaging) and `SW-010` (logging) do not
describe an interface, so they have no ICD element (`—`, counted as *n/a*). They are
still traced to design and verification, which is what matters for coverage.

## 4. Reverse check: ICD elements without a requirement

Every register field in HM-ICD-001 must come from a requirement. Derived elements
(introduced by design decisions, not directly by a requirement) are listed here so they
can be reviewed:

| ICD element             | Origin                                                         |
|-------------------------|----------------------------------------------------------------|
| `STATUS.PBIT_COMPLETE`  | Derived from BIT-002: software needs to know when the PBIT has ended. |
| `STATUS.WDG_EXPIRED`    | Derived from WDG-007: live view of the expiry condition.       |
| `STATUS.WDG_LOCKED`     | Derived from WDG-009: read-back of the lock state.             |
