# Health Monitor — Interface Control Document (ICD)

| Field            | Value                                   |
|------------------|-----------------------------------------|
| Document ID      | HM-ICD-001                              |
| Revision         | A (draft)                               |
| Status           | Approved — baseline `icd-revA`          |
| Derived from     | HM-SRS-001 rev. A                       |
| Author           | Christian Rangel                        |

### Revision history

| Rev | Date       | Author           | Description                 |
|-----|------------|------------------|-----------------------------|
| A   | 2026-12-09 | Christian Rangel | Initial draft for review    |
| A   | 2026-12-09 | Christian Rangel | Reviewed and approved, no content changes. Baselined. |

---

## 1. Introduction

### 1.1 Purpose

This document defines **every interface** of the `health_monitor` IP: its ports, its
register map bit by bit, its dynamic behaviour, and the software sequences required to
use it. Hardware (RTL) and software (Linux application) are developed against this
document. If RTL or software disagree with this ICD, **the ICD is correct** until a new
revision is released.

### 1.2 Conventions

| Notation        | Meaning                                                                  |
|-----------------|--------------------------------------------------------------------------|
| `0x` prefix     | Hexadecimal value                                                        |
| `[n:m]`         | Bit field from bit *n* down to bit *m*                                   |
| **RO**          | Read-only. Writes are ignored (REQ-HM-BUS-007).                          |
| **RW**          | Read/write.                                                              |
| **WO**          | Write-only. Reads return `0`.                                            |
| **W1C**         | Write 1 to clear. Writing 0 has no effect. Reads return the current value.|
| **W1S-AC**      | Write 1 to trigger an action; the bit clears itself (auto-clear). Reads return `0`. |
| **RSVD**        | Reserved. Reads return `0`. Software must write `0`.                     |
| Reset value     | Value after `s_axi_aresetn` is deasserted.                               |

All registers are 32 bits wide, 32-bit aligned, and little-endian.

---

## 2. Physical interface (ports)

| Port              | Dir | Width | Description                                              | Req.            |
|-------------------|-----|-------|----------------------------------------------------------|-----------------|
| `s_axi_aclk`      | in  | 1     | IP clock, 100 MHz nominal. All logic is synchronous to it.| GEN-002/003    |
| `s_axi_aresetn`   | in  | 1     | Active-low reset, synchronous to `s_axi_aclk`.           | GEN-004, ASM-02 |
| `s_axi_*`         | —   | —     | AXI4-Lite slave: 12-bit address, 32-bit data.            | BUS-001/002     |
| `irq`             | out | 1     | Interrupt, active-high, level-sensitive.                 | IRQ-001         |
| `led_o`           | out | 4     | Status LEDs, active-high. See §6.                        | LED-001…004     |

### 2.1 AXI4-Lite signals implemented

| Channel        | Signals                                                    |
|----------------|------------------------------------------------------------|
| Write address  | `AWADDR[11:0]`, `AWPROT[2:0]` (ignored), `AWVALID`, `AWREADY` |
| Write data     | `WDATA[31:0]`, `WSTRB[3:0]`, `WVALID`, `WREADY`            |
| Write response | `BRESP[1:0]` (always `OKAY` = `2'b00`), `BVALID`, `BREADY` |
| Read address   | `ARADDR[11:0]`, `ARPROT[2:0]` (ignored), `ARVALID`, `ARREADY` |
| Read data      | `RDATA[31:0]`, `RRESP[1:0]` (always `OKAY`), `RVALID`, `RREADY` |

### 2.2 Bus behaviour

- Address bits `[1:0]` are ignored (accesses are 32-bit aligned, ASM-04).
- Every transaction completes within **4 clock cycles** after its handshake(s), provided
  the master asserts `BREADY` / `RREADY` (REQ-HM-BUS-004).
- Simultaneous read and write transactions are both served; if both target the same
  register in the same cycle, the read returns the value **before** the write (BUS-005).
- `WSTRB[i] = 1` enables writing of byte lane *i* (`WDATA[8i+7:8i]`) on RW registers.
  For W1C and W1S-AC fields, a 1 in a disabled byte lane has no effect (BUS-003).
- Unmapped addresses (`0x038`–`0xFFC`): reads return `0x0000_0000`; writes are ignored.
  The response is `OKAY` and `EVENT.ADDR_ERR` is set (BUS-006/007/008).

---

## 3. Register map

Base address: assigned in the Vivado Address Editor (expected `0xA000_0000`, to be
confirmed in Phase 3). Size: 4 KB.

| Offset | Name          | Access  | Reset value   | Description                          |
|--------|---------------|---------|---------------|--------------------------------------|
| `0x00` | `ID`          | RO      | `0x484D_4F4E` | Magic number, ASCII "HMON"           |
| `0x04` | `VERSION`     | RO      | build-time    | IP version MAJOR.MINOR.PATCH         |
| `0x08` | `BUILD_TIME`  | RO      | build-time    | Build time, Unix epoch (s)           |
| `0x0C` | `GIT_HASH`    | RO      | build-time    | Short git commit hash (8 hex digits) |
| `0x10` | `BUILD_INFO`  | RO      | build-time    | Build flags (dirty)                  |
| `0x14` | `SCRATCH`     | RW      | `0x0000_0000` | Test register                        |
| `0x18` | `CONTROL`     | mixed   | `0x0000_0000` | BIT, watchdog and counter control    |
| `0x1C` | `STATUS`      | RO      | see §3.8      | Live state of BIT and watchdog       |
| `0x20` | `EVENT`       | W1C     | see §3.9      | Sticky event and error flags         |
| `0x24` | `IRQ_ENABLE`  | RW      | `0x0000_0000` | Interrupt enable per event           |
| `0x28` | `WDG_TIMEOUT` | RW      | `0x000F_4240` | Watchdog timeout in µs (1 s)         |
| `0x2C` | `WDG_KICK`    | WO      | —             | Watchdog service (key)               |
| `0x30` | `WDG_COUNT`   | RO      | `0x000F_4240` | Watchdog remaining time in µs        |
| `0x34` | `ERR_COUNT`   | RO      | `0x0000_0000` | Saturating error counter             |
| `0x38`–`0xFFC` | —     | —       | `0x0000_0000` | Unmapped                             |

### 3.1 `ID` — offset `0x00` — RO

| Bits    | Field | Reset         | Description                                      | Req.     |
|---------|-------|---------------|--------------------------------------------------|----------|
| `[31:0]`| ID    | `0x484D_4F4E` | Fixed magic value, ASCII `"HMON"` (H=0x48 M=0x4D O=0x4F N=0x4E) | ID-001 |

### 3.2 `VERSION` — offset `0x04` — RO

| Bits     | Field | Description                     | Req.   |
|----------|-------|---------------------------------|--------|
| `[31:24]`| RSVD  | `0`                             | —      |
| `[23:16]`| MAJOR | Major version                   | ID-002 |
| `[15:8]` | MINOR | Minor version                   | ID-002 |
| `[7:0]`  | PATCH | Patch version                   | ID-002 |

Example: version `1.2.3` reads `0x0001_0203`. The value is set from the git tag by the
build scripts through an RTL parameter (ID-006). Builds from an untagged commit use
the most recent tag.

### 3.3 `BUILD_TIME` — offset `0x08` — RO

| Bits     | Field      | Description                                                    | Req.   |
|----------|------------|----------------------------------------------------------------|--------|
| `[31:0]` | BUILD_TIME | Seconds since 1970-01-01 00:00:00 UTC (unsigned Unix time) at synthesis | ID-003 |

Unix time was chosen over BCD because software can convert it directly (`gmtime()`),
and it is valid until year 2106 as an unsigned 32-bit value. *(Resolves TBD-05.)*

### 3.4 `GIT_HASH` — offset `0x0C` — RO

| Bits     | Field    | Description                                                      | Req.   |
|----------|----------|------------------------------------------------------------------|--------|
| `[31:0]` | GIT_HASH | First 8 hex digits of the commit hash (`git rev-parse --short=8 HEAD`) | ID-004 |

### 3.5 `BUILD_INFO` — offset `0x10` — RO

| Bits     | Field | Description                                                        | Req.   |
|----------|-------|--------------------------------------------------------------------|--------|
| `[31:1]` | RSVD  | `0`                                                                | —      |
| `[0]`    | DIRTY | `1` = built from a working tree with uncommitted changes (`git status --porcelain` not empty) | ID-005 |

### 3.6 `SCRATCH` — offset `0x14` — RW

| Bits     | Field   | Reset         | Description                     | Req.    |
|----------|---------|---------------|---------------------------------|---------|
| `[31:0]` | SCRATCH | `0x0000_0000` | No functional effect            | SCR-001 |

### 3.7 `CONTROL` — offset `0x18`

| Bits     | Field         | Access  | Reset | Description | Req. |
|----------|---------------|---------|-------|-------------|------|
| `[31:17]`| RSVD          | —       | 0     | — | — |
| `[16]`   | ERR_CNT_CLR   | W1S-AC  | 0     | Write 1 to clear `ERR_COUNT`. | STS-004 |
| `[15:10]`| RSVD          | —       | 0     | — | — |
| `[9]`    | WDG_LOCK      | RW (set-only) | 0 | Write 1 to lock the watchdog enable. Once set, `WDG_LOCK` and `WDG_EN` can only be cleared by reset. Setting `WDG_LOCK` is only accepted when `WDG_EN` is 1 or written as 1 in the same access. | WDG-009 |
| `[8]`    | WDG_EN        | RW      | 0     | `1` = watchdog enabled. Writes are ignored while `WDG_LOCK` = 1. | WDG-001/002 |
| `[7:2]`  | RSVD          | —       | 0     | — | — |
| `[1]`    | BIT_FAULT_INJ | RW      | 0     | `1` = arm fault injection: the next BIT will fail. The bit clears itself when that BIT completes. | BIT-007 |
| `[0]`    | BIT_START     | W1S-AC  | 0     | Write 1 to start an IBIT. Ignored if a BIT is running (`EVENT.BIT_START_BUSY` is set). | BIT-003/005 |

### 3.8 `STATUS` — offset `0x1C` — RO

Reflects the **live** state. These bits are not sticky.

| Bits     | Field          | Reset | Description | Req. |
|----------|----------------|-------|-------------|------|
| `[31:10]`| RSVD           | 0     | — | — |
| `[9]`    | WDG_LOCKED     | 0     | Copy of `CONTROL.WDG_LOCK`. | WDG-009 |
| `[8]`    | WDG_EXPIRED    | 0     | `1` = watchdog enabled and counter at 0 (not kicked in time). | WDG-007 |
| `[7:4]`  | RSVD           | 0     | — | — |
| `[3]`    | PBIT_COMPLETE  | 0     | `1` = the PBIT has finished since the last reset. | BIT-002 |
| `[2:1]`  | BIT_RESULT     | `00`  | Result of the last completed BIT: `00` = none yet, `01` = PASS, `10` = FAIL, `11` = reserved. | BIT-004 |
| `[0]`    | BIT_BUSY       | 0 *   | `1` = a BIT is running. | BIT-004 |

\* `BIT_BUSY` becomes 1 sixteen clock cycles after reset is released, because the PBIT
starts automatically (§4.1).

### 3.9 `EVENT` — offset `0x20` — W1C

Sticky flags. Each flag is set by hardware when its event occurs and stays set until
software writes 1 to it (REQ-HM-STS-001). If an event occurs in the same cycle as
software clears it, **the set wins** (the event is not lost).

| Bits     | Field          | Set when… | Counts in `ERR_COUNT` | Req. |
|----------|----------------|-----------|:---------------------:|------|
| `[31:6]` | RSVD           | — | — | — |
| `[5]`    | ADDR_ERR       | Any access to an unmapped address. | yes | BUS-008 |
| `[4]`    | WDG_BAD_KICK   | A value other than the key is written to `WDG_KICK`. | yes | WDG-006 |
| `[3]`    | WDG_TIMEOUT    | The watchdog counter reaches 0 while enabled. | yes | WDG-007 |
| `[2]`    | BIT_START_BUSY | `BIT_START` written while `BIT_BUSY` = 1. | no | BIT-005 |
| `[1]`    | BIT_FAIL       | A BIT (PBIT or IBIT) completes with result FAIL. | yes | BIT-004 |
| `[0]`    | BIT_DONE       | A BIT (PBIT or IBIT) completes, whatever its result. | no | BIT-004 |

Reset value: `0x0000_0000`. Note that `BIT_DONE` (and `BIT_FAIL` if the PBIT fails) will be
set shortly after reset by the PBIT.

### 3.10 `IRQ_ENABLE` — offset `0x24` — RW

| Bits     | Field   | Reset | Description | Req. |
|----------|---------|-------|-------------|------|
| `[31:6]` | RSVD    | 0     | — | — |
| `[5:0]`  | IRQ_EN  | 0     | Bit *n* enables `EVENT[n]` as an interrupt source. Same bit positions as `EVENT`. | IRQ-002/003 |

### 3.11 `WDG_TIMEOUT` — offset `0x28` — RW

| Bits     | Field   | Reset         | Description | Req. |
|----------|---------|---------------|-------------|------|
| `[31:0]` | TIMEOUT | `0x000F_4240` (1 000 000 µs = 1 s) | Watchdog timeout in microseconds. Range 1 µs to 2³²−1 µs (≈ 71.6 min). A written value of `0` is stored as `1`. **Writes are ignored while `CONTROL.WDG_EN` = 1.** | WDG-003/004 |

### 3.12 `WDG_KICK` — offset `0x2C` — WO

| Bits     | Field | Description | Req. |
|----------|-------|-------------|------|
| `[31:0]` | KEY   | Writing `0x5AFE_C0DE` reloads the watchdog counter with `WDG_TIMEOUT`. Writing any other value does not reload the counter and sets `EVENT.WDG_BAD_KICK`. A correct key while the watchdog is disabled has no effect and is not an error. Reads return `0`. | WDG-005/006 |

The key must be written as a full 32-bit word (`WSTRB = 4'b1111`); a partial write is
treated as a wrong key. *(Resolves TBD-02.)*

### 3.13 `WDG_COUNT` — offset `0x30` — RO

| Bits     | Field | Description | Req. |
|----------|-------|-------------|------|
| `[31:0]` | COUNT | Remaining time in µs before expiry. While disabled it holds the value of `WDG_TIMEOUT`. | WDG-010 |

### 3.14 `ERR_COUNT` — offset `0x34` — RO

| Bits     | Field     | Reset | Description | Req. |
|----------|-----------|-------|-------------|------|
| `[31:16]`| RSVD      | 0     | — | — |
| `[15:0]` | ERR_COUNT | 0     | Number of error events (see "Counts" column in §3.9). Saturates at `0xFFFF`. If several error events occur in the same cycle, it increments by the number of events (saturating). Cleared by `CONTROL.ERR_CNT_CLR`. | STS-002/003/004 |

16 bits were chosen: 65 535 errors are far more than expected in normal operation, and
saturation makes the "65 535 or more" case explicit. *(Resolves TBD-04.)*

---

## 4. Functional behaviour

### 4.1 Built-In Test (BIT)

**Principle.** A pattern generator and an independent pattern checker each contain an
identical LFSR initialised with the same seed. The generator output passes through a
2-stage register pipeline (the "path under test") to the checker, which compares every
word with its own expected value. Any mismatch makes the BIT fail.

```
   ┌──────────────┐    ┌────────┐   ┌────────┐    ┌───────────────────────┐
   │ Generator    │──▶ │  reg   │──▶│  reg   │──▶ │ Checker               │──▶ PASS/FAIL
   │ LFSR (seed)  │ ▲  └────────┘   └────────┘    │ LFSR (seed) + compare │
   └──────────────┘ │                             └───────────────────────┘
                    └── fault injection: XOR 0x0000_0001 on word #2048
```

| Parameter          | Value                                                          |
|--------------------|----------------------------------------------------------------|
| LFSR width         | 32 bits                                                        |
| Polynomial         | x³² + x²² + x² + x + 1 (maximal length)                        |
| Seed               | `0xACE1_ACE1`                                                  |
| Words checked      | 4096                                                           |
| Duration           | 4096 + 8 clock cycles ≈ 41.0 µs at 100 MHz (≤ 100 µs, BIT-006) |
| Fault injection    | When `BIT_FAULT_INJ` = 1, bit 0 of word #2048 is inverted between generator and pipeline |

*(Resolves TBD-03.)*

**State machine**

```
                 reset released + 16 cycles (PBIT)
                 or BIT_START written (IBIT)
     ┌──────┐ ─────────────────────────────────▶ ┌─────────┐
     │ IDLE │                                    │ RUNNING │  BIT_BUSY = 1
     └──────┘ ◀──────────────────────────────────└─────────┘
               4096 words checked:
               BIT_RESULT ← PASS/FAIL, EVENT.BIT_DONE ← 1,
               EVENT.BIT_FAIL ← 1 if FAIL, BIT_FAULT_INJ ← 0,
               PBIT_COMPLETE ← 1 (first time)
```

- The PBIT starts automatically 16 clock cycles after reset is released (BIT-002).
- Register accesses are served normally during a BIT (BIT-008).

### 4.2 Watchdog

**Time base.** A prescaler divides the 100 MHz clock by 100 to produce a 1 µs tick. The
counter decrements once per tick, so expiry is detected at most 1 µs after the programmed
timeout (WDG-008).

**State machine**

```
                       WDG_EN ← 1
      ┌──────────┐ ───────────────────────────▶ ┌──────────┐
      │ DISABLED │   (COUNT ← TIMEOUT)          │  ARMED   │ ◀──┐ valid kick:
      │ COUNT =  │ ◀─────────────────────────── │ COUNT--  │ ───┘ COUNT ← TIMEOUT
      │ TIMEOUT  │   WDG_EN ← 0 (if not locked) │ each µs  │
      └──────────┘                              └────┬─────┘
            ▲                                        │ COUNT reaches 0
            │ WDG_EN ← 0 (if not locked)             ▼
            │                                   ┌──────────┐
            └────────────────────────────────── │ EXPIRED  │  STATUS.WDG_EXPIRED = 1
                                                │ COUNT = 0│  EVENT.WDG_TIMEOUT ← 1 (once)
                         valid kick ──────────▶ └──────────┘  ERR_COUNT += 1 (once)
                         (back to ARMED, COUNT ← TIMEOUT)
```

- In EXPIRED the counter stays at 0; the event is generated **once per expiry**, not every
  cycle.
- A valid kick in EXPIRED re-arms the watchdog (recovery after the software resumes).
- No reset of the processing system is generated (out of scope, HM-SRS-001 §1.2).

### 4.3 Interrupt

```
   irq = | ( EVENT[5:0] & IRQ_ENABLE[5:0] )
```

The interrupt line is the OR of all enabled event flags, registered (one clock cycle
latency). It stays high until software clears all enabled flags (IRQ-004).

### 4.4 Error counter

`ERR_COUNT` increments when `ADDR_ERR`, `WDG_BAD_KICK`, `WDG_TIMEOUT` or `BIT_FAIL` events
occur, independently of whether the corresponding `EVENT` flag was already set.

---

## 5. Software sequences

### 5.1 Start-up check (SW-002 … SW-005)

1. Read `ID`. If ≠ `0x484D_4F4E` → error, exit.
2. Read `VERSION`. If MAJOR ≠ expected → error, exit.
3. Read and display `VERSION`, `BUILD_TIME`, `GIT_HASH`, `BUILD_INFO.DIRTY`.
4. Poll `STATUS.PBIT_COMPLETE` until 1 (timeout 10 ms).
5. Report `STATUS.BIT_RESULT`.
6. Write `0x0000_0003` to `EVENT` to clear `BIT_DONE` and `BIT_FAIL` left by the PBIT.

### 5.2 Initiated BIT (SW-006, SW-011)

1. (Optional, fault injection) Set `CONTROL.BIT_FAULT_INJ` = 1.
2. Write `CONTROL.BIT_START` = 1.
3. Wait for the `BIT_DONE` interrupt (or poll `STATUS.BIT_BUSY` = 0).
4. Read `STATUS.BIT_RESULT`, then write `0x0000_0003` to `EVENT`.

> Because `CONTROL` mixes RW and W1S-AC bits, software must use read-modify-write
> keeping `WDG_EN` / `WDG_LOCK` / `BIT_FAULT_INJ` at their current values.

### 5.3 Watchdog operation (SW-007, SW-008)

1. With `WDG_EN` = 0, write the timeout (µs) to `WDG_TIMEOUT`.
2. Enable the `WDG_TIMEOUT` interrupt in `IRQ_ENABLE`.
3. Set `CONTROL.WDG_EN` = 1 (optionally also `WDG_LOCK` = 1).
4. Periodically write `0x5AFE_C0DE` to `WDG_KICK` with a period shorter than the timeout
   (recommended ≤ 50 % of it).

### 5.4 Interrupt handling (SW-009)

1. Re-enable the UIO interrupt (write `1` to `/dev/uioX`).
2. Block on `read()` of `/dev/uioX` until an interrupt arrives.
3. Read `EVENT`, AND it with `IRQ_ENABLE` to find the cause(s), log them.
4. Write the handled bits back to `EVENT` (W1C).
5. Go to step 1.

---

## 6. LEDs

| `led_o` bit | Function     | Behaviour                                         | Req.    | Board LED |
|-------------|--------------|---------------------------------------------------|---------|-----------|
| 0           | HEARTBEAT    | Toggles every 0.5 s (1 Hz blink) while out of reset | LED-001 | `LED_0`   |
| 1           | BIT_PASS     | On while `STATUS.BIT_RESULT` = PASS               | LED-002 | `LED_1`   |
| 2           | BIT_FAIL     | On while `STATUS.BIT_RESULT` = FAIL               | LED-003 | `LED_2`   |
| 3           | WDG_TIMEOUT  | On while `EVENT.WDG_TIMEOUT` = 1                  | LED-004 | `LED_3`   |

Board LED names follow UG1410 "User I/O". The package pins and I/O standard are taken
from the official ZCU208 board XDC file (UG1410, Appendix B) when the constraints file
is written in Phase 3. *(TBD-01: logical assignment resolved, pins pending.)*

---

## 7. Linux integration (informative)

| Item            | Value                                                                      |
|-----------------|----------------------------------------------------------------------------|
| PS master port  | `M_AXI_HPM0_FPD`                                                           |
| Interrupt input | `pl_ps_irq0[0]` → GIC SPI 89 → device tree `interrupts = <0 89 4>` (level high) |
| Driver          | `uio_pdrv_genirq`, `compatible = "generic-uio"`                            |
| Boot argument   | `uio_pdrv_genirq.of_id=generic-uio`                                        |

To be confirmed in Phase 4 (PetaLinux).

---

## 8. Resolved TBDs from HM-SRS-001

| TBD    | Resolution                                                         | Section |
|--------|--------------------------------------------------------------------|---------|
| TBD-01 | Logical LED assignment defined; pins from board XDC in Phase 3     | §6      |
| TBD-02 | Magic `0x484D_4F4E` ("HMON"), key `0x5AFE_C0DE`                    | §3.1, §3.12 |
| TBD-03 | 32-bit LFSR x³²+x²²+x²+x+1, seed `0xACE1_ACE1`, 4096 words         | §4.1    |
| TBD-04 | 16-bit saturating error counter                                    | §3.14   |
| TBD-05 | Unix time, unsigned 32 bits                                        | §3.3    |
