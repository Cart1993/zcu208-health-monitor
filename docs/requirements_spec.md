# Health Monitor — Requirements Specification

| Field            | Value                                   |
|------------------|-----------------------------------------|
| Document ID      | HM-SRS-001                              |
| Revision         | A (draft)                               |
| Status           | Approved — baseline `srs-revA`          |
| Project          | zcu208-health-monitor                   |
| Author           | Christian Rangel                        |

### Revision history

| Rev | Date       | Author           | Description                                           |
|-----|------------|------------------|-------------------------------------------------------|
| A   | 2026-12-08 | Christian Rangel | Initial draft for review                              |
| A   | 2026-12-09 | Christian Rangel | Reviewed and approved, no content changes. Baselined. |

---

## 1. Introduction

### 1.1 Purpose

This document specifies the requirements of the **Health Monitor (HM)**, a custom
AXI4-Lite peripheral implemented in the Programmable Logic (PL) of the ZCU208 and the
Linux application that controls it from the Application Processing Unit (APU).

It is the reference against which the design (RTL, software) is built and against which
verification (simulation, hardware tests) is performed.

### 1.2 Scope

**In scope**

- `health_monitor` IP: AXI4-Lite register interface, identification block, Built-In Test
  (BIT) engine, watchdog, status and error reporting, interrupt output, status LEDs.
- `health_monitor_app`: Linux user-space application accessing the IP through UIO.

**Out of scope**

- Resetting the processing system on watchdog expiry (planned for a later project).
- Kernel-space driver (UIO is used).
- Any data path (DMA, AXI4-Stream).
- Secure boot, encryption and bitstream authentication.

### 1.3 Reference documents

| ID    | Document                                                        |
|-------|-----------------------------------------------------------------|
| [R1]  | ARM IHI 0022 – AMBA AXI and ACE Protocol Specification          |
| [R2]  | UG1037 – Vivado Design Suite AXI Reference Guide                |
| [R3]  | UG1410 – ZCU208 Evaluation Board User Guide                     |
| [R4]  | UG1144 – PetaLinux Tools Reference Guide (2023.2)               |
| [R5]  | HM-ICD-001 – Health Monitor Interface Control Document (TBD)    |

### 1.4 Definitions and acronyms

| Term   | Meaning                                                                |
|--------|------------------------------------------------------------------------|
| APU    | Application Processing Unit (Cortex-A53 cluster)                       |
| BIT    | Built-In Test                                                          |
| PBIT   | Power-on BIT — executed automatically after reset                      |
| IBIT   | Initiated BIT — executed on software request                           |
| IRQ    | Interrupt request                                                      |
| LFSR   | Linear Feedback Shift Register                                         |
| PL     | Programmable Logic                                                     |
| Sticky | A status bit that stays set until explicitly cleared by software       |
| UIO    | Linux Userspace I/O framework                                          |
| W1C    | Write-1-to-Clear register access                                       |
| Kick   | Action by which software services (restarts) the watchdog              |

### 1.5 Requirement conventions

- **shall** — mandatory requirement. It must be implemented and verified.
- **should** — recommended. Deviations must be justified in the design documentation.
- **may** — optional.

Each requirement has a unique, never-reused identifier `REQ-HM-<GROUP>-<NNN>` and a
verification method:

| Code | Method        | Meaning                                                      |
|------|---------------|--------------------------------------------------------------|
| T    | Test          | Executed and measured, in simulation and/or on hardware      |
| A    | Analysis      | Verified by calculation or tool report (e.g. timing report)  |
| I    | Inspection    | Verified by reviewing code or documents                      |
| D    | Demonstration | Shown to work by observation, without quantitative measure   |

---

## 2. System context

### 2.1 Context diagram

```
            ┌────────────────────────────── ZCU208 ──────────────────────────────┐
            │                                                                    │
            │   APU (Linux)                          PL                           │
            │  ┌────────────────────┐  AXI4-Lite   ┌──────────────────┐          │
            │  │ health_monitor_app │ ───────────▶ │  health_monitor  │ ──▶ LEDs │
            │  │       (UIO)        │ ◀─── IRQ ─── │                  │          │
            │  └────────────────────┘              └──────────────────┘          │
            │            ▲                            ▲          ▲               │
            │            │                         clock       reset             │
            │            │                       (pl_clk0)  (proc_sys_reset)     │
            └────────────┼───────────────────────────────────────────────────────┘
                         │
                  Operator (UART / SSH console)
```

### 2.2 Assumptions and constraints

| ID     | Assumption / constraint                                                         |
|--------|---------------------------------------------------------------------------------|
| ASM-01 | The IP is clocked by a single clock, nominally 100 MHz, provided by the PS.     |
| ASM-02 | The reset input is active-low and synchronous to the IP clock.                  |
| ASM-03 | The AXI4-Lite data bus is 32 bits wide; all registers are 32-bit aligned.       |
| ASM-04 | Software accesses the IP only through 32-bit aligned accesses.                  |
| ASM-05 | Target tools: Vivado 2023.2 and PetaLinux 2023.2.                               |
| ASM-06 | The ZCU208 user LEDs are available for the IP (see [R3]).                       |

---

## 3. Hardware requirements (`health_monitor` IP)

### 3.1 General (GEN)

| ID              | Requirement | Rationale | Ver. |
|-----------------|-------------|-----------|------|
| REQ-HM-GEN-001 | The IP **shall** be described in synthesizable SystemVerilog. | Project language and portability. | I |
| REQ-HM-GEN-002 | The IP **shall** operate in a single clock domain. | Avoids clock domain crossing in a first design. | I |
| REQ-HM-GEN-003 | The IP **shall** meet timing at a clock frequency of 100 MHz on the ZCU208 device. | Guarantees deterministic operation. | A |
| REQ-HM-GEN-004 | Every register and internal state element **shall** take a documented value when reset is asserted. | No undefined state after reset. | T |
| REQ-HM-GEN-005 | The IP **shall** be packaged as a Vivado IP usable from IP Integrator. | Reuse in block designs. | D |

### 3.2 Bus interface (BUS)

| ID              | Requirement | Rationale | Ver. |
|-----------------|-------------|-----------|------|
| REQ-HM-BUS-001 | The IP **shall** provide an AXI4-Lite slave interface compliant with [R1]. | Standard PS–PL interface. | T |
| REQ-HM-BUS-002 | The interface **shall** have a 32-bit data bus and occupy a 4 KB address space. | Minimum page size for Linux mapping. | I |
| REQ-HM-BUS-003 | The IP **shall** honour the write strobes (`WSTRB`) on writable registers. | Protocol compliance; partial writes. | T |
| REQ-HM-BUS-004 | The IP **shall** complete every read and write transaction within 4 clock cycles after the required handshakes are presented, when the master is ready to accept the response. | Bounded, deterministic access latency. | T |
| REQ-HM-BUS-005 | The IP **shall** accept a read and a write transaction issued at the same time without deadlock or data corruption. | Protocol robustness. | T |
| REQ-HM-BUS-006 | A read from an unmapped address **shall** return `0x0000_0000` with an `OKAY` response. | An error response would cause a bus abort in the APU and may crash Linux. | T |
| REQ-HM-BUS-007 | A write to an unmapped address or to a read-only register **shall** be ignored and return an `OKAY` response. | Same as BUS-006. | T |
| REQ-HM-BUS-008 | Any access to an unmapped address **shall** set a sticky address-error flag. | The error stays detectable even without a bus error response. | T |

### 3.3 Identification and traceability (ID)

| ID             | Requirement | Rationale | Ver. |
|----------------|-------------|-----------|------|
| REQ-HM-ID-001 | The IP **shall** provide a read-only identification register containing a fixed magic value. | Software can confirm it is talking to the right IP. | T |
| REQ-HM-ID-002 | The IP **shall** provide a read-only version register encoding MAJOR, MINOR and PATCH. | Hardware/software compatibility check. | T |
| REQ-HM-ID-003 | The IP **shall** provide a read-only register with the build date and time of the bitstream. | Configuration management. | T |
| REQ-HM-ID-004 | The IP **shall** provide a read-only register with the short git commit hash the bitstream was built from. | Traceability from hardware to source code. | T |
| REQ-HM-ID-005 | The IP **shall** indicate whether the bitstream was built from a source tree with uncommitted changes ("dirty" flag). | A build from uncommitted code cannot be reproduced. | T |
| REQ-HM-ID-006 | The values of ID-002 to ID-005 **shall** be set automatically by the build scripts, without editing the RTL. | Avoids human error. | I |

### 3.4 Test register (SCR)

| ID              | Requirement | Rationale | Ver. |
|-----------------|-------------|-----------|------|
| REQ-HM-SCR-001 | The IP **shall** provide a 32-bit read/write scratch register with no functional effect. | Basic PS–PL communication test. | T |

### 3.5 Built-In Test (BIT)

| ID              | Requirement | Rationale | Ver. |
|-----------------|-------------|-----------|------|
| REQ-HM-BIT-001 | The IP **shall** contain a BIT engine that generates a pseudo-random pattern with an LFSR and checks it with an independent checker. | Detects faults in the PL logic path. | T |
| REQ-HM-BIT-002 | The BIT engine **shall** execute a PBIT automatically after reset is released, without software action. | Self-check before the system is used. | T |
| REQ-HM-BIT-003 | Software **shall** be able to start an IBIT at any time through a register. | On-demand diagnosis. | T |
| REQ-HM-BIT-004 | The IP **shall** report the BIT state: busy, done, and pass/fail result. | Software knows when and how the BIT ended. | T |
| REQ-HM-BIT-005 | A BIT start request received while a BIT is running **shall** be ignored and **shall** set a sticky flag. | Defined behaviour in a corner case. | T |
| REQ-HM-BIT-006 | The BIT duration **shall** be fixed and **shall** not exceed 100 µs. | Bounded, deterministic diagnosis time. | A, T |
| REQ-HM-BIT-007 | The IP **shall** provide a fault-injection control that forces the next BIT to fail. | Proves that the BIT is able to detect a fault ("test the test"). | T |
| REQ-HM-BIT-008 | Register accesses **shall** remain fully functional while a BIT is running. | BIT must not block the system. | T |

### 3.6 Watchdog (WDG)

| ID              | Requirement | Rationale | Ver. |
|-----------------|-------------|-----------|------|
| REQ-HM-WDG-001 | The watchdog **shall** be disabled after reset. | Linux must boot before it can service the watchdog. | T |
| REQ-HM-WDG-002 | Software **shall** be able to enable the watchdog through a register. | Software control. | T |
| REQ-HM-WDG-003 | The watchdog timeout **shall** be programmable in microseconds, from 1 µs to at least 60 s. | Covers fast tests and real operating periods. | A, T |
| REQ-HM-WDG-004 | The timeout value **shall** only be modifiable while the watchdog is disabled. | Prevents faulty software from extending its own deadline. | T |
| REQ-HM-WDG-005 | The watchdog **shall** only be kicked by writing a defined key value to the kick register. | A runaway program writing random values must not keep the watchdog alive. | T |
| REQ-HM-WDG-006 | A write of any other value to the kick register **shall** not restart the watchdog and **shall** set a sticky flag. | Detects incorrect software behaviour. | T |
| REQ-HM-WDG-007 | If the watchdog is enabled and not kicked within the timeout, the IP **shall** set a sticky timeout flag. | Detection of a blocked APU software. | T |
| REQ-HM-WDG-008 | The timeout detection **shall** occur within 1 µs after the programmed timeout has elapsed. | Deterministic detection time. | T |
| REQ-HM-WDG-009 | Software **should** be able to lock the watchdog enable so that it cannot be disabled until the next reset. | Common protection in safety-related systems; optional for debug convenience. | T |
| REQ-HM-WDG-010 | Software **shall** be able to read the current watchdog counter value. | Diagnosis and test observability. | T |

### 3.7 Status and error reporting (STS)

| ID              | Requirement | Rationale | Ver. |
|-----------------|-------------|-----------|------|
| REQ-HM-STS-001 | All error and event flags **shall** be sticky and cleared only by writing 1 to them (W1C). | No event is lost if software reads late. | T |
| REQ-HM-STS-002 | The IP **shall** provide an error counter incremented on each BIT failure, watchdog timeout, invalid kick and address error. | Error history over time. | T |
| REQ-HM-STS-003 | The error counter **shall** saturate at its maximum value instead of wrapping to zero. | A wrapped counter would hide errors. | T |
| REQ-HM-STS-004 | Software **shall** be able to clear the error counter. | Restart the statistics. | T |

### 3.8 Interrupt (IRQ)

| ID              | Requirement | Rationale | Ver. |
|-----------------|-------------|-----------|------|
| REQ-HM-IRQ-001 | The IP **shall** provide one active-high, level-sensitive interrupt output. | Compatible with the PS `pl_ps_irq` inputs and Linux UIO. | I, T |
| REQ-HM-IRQ-002 | The interrupt sources **shall** be: BIT done, watchdog timeout, and any error flag. | Events requiring software attention. | T |
| REQ-HM-IRQ-003 | Each interrupt source **shall** be individually enabled or masked; all are masked after reset. | No unexpected interrupts during boot. | T |
| REQ-HM-IRQ-004 | The interrupt output **shall** remain asserted while at least one enabled source flag is set, and deassert when all are cleared. | Standard level-interrupt behaviour; no lost interrupts. | T |

### 3.9 Status LEDs (LED)

| ID              | Requirement | Rationale | Ver. |
|-----------------|-------------|-----------|------|
| REQ-HM-LED-001 | One LED **shall** toggle at approximately 1 Hz while the IP is out of reset ("heartbeat"). | Visual proof that the PL is configured and clocked. | D |
| REQ-HM-LED-002 | One LED **shall** be lit while the last BIT result is PASS. | Visual BIT status. | D |
| REQ-HM-LED-003 | One LED **shall** be lit while the last BIT result is FAIL. | Visual BIT status. | D |
| REQ-HM-LED-004 | One LED **shall** be lit while the watchdog timeout flag is set. | Visual fault indication. | D |

---

## 4. Software requirements (`health_monitor_app`)

| ID             | Requirement | Rationale | Ver. |
|----------------|-------------|-----------|------|
| REQ-HM-SW-001 | The application **shall** access the IP through the Linux UIO framework. | No custom kernel driver needed. | I |
| REQ-HM-SW-002 | At start-up the application **shall** read the identification register and stop with an error if the magic value is not correct. | Avoids operating the wrong hardware. | T |
| REQ-HM-SW-003 | The application **shall** check that the hardware MAJOR version matches the one it was built for. | Hardware/software compatibility. | T |
| REQ-HM-SW-004 | The application **shall** display the version, build date, git hash and dirty flag of the bitstream. | Configuration management on the target. | D |
| REQ-HM-SW-005 | The application **shall** report the PBIT result at start-up. | Operator knows the system state. | T |
| REQ-HM-SW-006 | The application **shall** allow the operator to start an IBIT and report its result. | On-demand diagnosis. | T |
| REQ-HM-SW-007 | The application **shall** be able to enable the watchdog and kick it periodically with a configurable period. | Watchdog operation. | T |
| REQ-HM-SW-008 | The application **shall** provide an option to stop kicking the watchdog. | Allows fault scenarios to be tested on purpose. | T |
| REQ-HM-SW-009 | The application **shall** wait for interrupts (not poll) and report the cause of each one. | Efficient, event-driven operation. | T |
| REQ-HM-SW-010 | The application **shall** log every event with a timestamp to the console and to a log file. | Evidence for test reports. | D |
| REQ-HM-SW-011 | The application **shall** allow the operator to activate BIT fault injection. | Required to verify REQ-HM-BIT-007 on hardware. | T |

---

## 5. Open issues (TBD)

| ID     | Issue                                                                   | Resolved in |
|--------|-------------------------------------------------------------------------|-------------|
| TBD-01 | Exact ZCU208 LED pins assigned to LED-001 … LED-004.                    | ICD / XDC   |
| TBD-02 | Magic value of the ID register and watchdog key value.                  | ICD         |
| TBD-03 | LFSR polynomial and number of words checked by the BIT.                 | ICD         |
| TBD-04 | Width of the error counter.                                             | ICD         |
| TBD-05 | Format of the build date register (Unix time vs. packed BCD).           | ICD         |

---

## 6. Traceability

Requirement-to-design-to-test traceability is maintained in
[`traceability_matrix.md`](traceability_matrix.md) (to be created together with the ICD).

### Requirement count

| Group | Count |
|-------|-------|
| GEN   | 5     |
| BUS   | 8     |
| ID    | 6     |
| SCR   | 1     |
| BIT   | 8     |
| WDG   | 10    |
| STS   | 4     |
| IRQ   | 4     |
| LED   | 4     |
| SW    | 11    |
| **Total** | **61** |
