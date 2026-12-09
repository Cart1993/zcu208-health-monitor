# Health Monitor — RTL Architecture

| Field        | Value                                          |
|--------------|------------------------------------------------|
| Document ID  | HM-ARCH-001                                    |
| Revision     | A (draft)                                      |
| Derived from | HM-SRS-001 rev. A, HM-ICD-001 rev. A           |
| Author       | Christian Rangel                               |

This document describes **how** the IP is built internally: module hierarchy, internal
interfaces between modules, clocking/reset strategy and coding rules. The external
behaviour is defined by HM-ICD-001 and is not repeated here.

---

## 1. Module hierarchy

```
hm_top                         Top level: ports of HM-ICD-001 §2, LED logic, heartbeat
├── hm_axil_if                 AXI4-Lite protocol  ⇄  simple register bus
├── hm_regs                    Register file, address decode, EVENT/IRQ, ERR_COUNT
├── hm_bit                     BIT engine: PBIT timer, LFSR generator/checker, fault injection
└── hm_watchdog                µs prescaler, down-counter, key check, expiry detection

hm_pkg                         Package: register offsets, bit positions, constants
```

## 2. Block diagram

```
                ┌─────────────────────────────── hm_top ─────────────────────────────────┐
                │                                                                        │
  s_axi_* ─────▶│ ┌────────────┐  reg bus   ┌───────────────┐  start/fault ┌──────────┐  │
                │ │ hm_axil_if │ ─────────▶ │               │ ───────────▶ │  hm_bit  │  │
                │ │            │ ◀───────── │               │ ◀─────────── │          │  │
                │ └────────────┘  rd_data   │    hm_regs    │ busy/done/   └──────────┘  │
                │                           │               │ pass                       │
                │                           │               │ en/timeout/  ┌──────────┐  │
                │                           │               │ kick ──────▶ │hm_watchdog│ │
                │                           │               │ ◀─────────── │          │  │
                │                           └──────┬────────┘ count/expired└──────────┘  │
                │                                  │ irq, status for LEDs                │
                │                                  ▼                                     │
  irq ◀─────────│◀──────────────────────────── LED logic + heartbeat ───────────────────▶│── led_o[3:0]
                └────────────────────────────────────────────────────────────────────────┘
```

**Design principle:** `hm_axil_if` knows the AXI protocol but nothing about registers;
`hm_regs` knows the registers but nothing about AXI. If the bus changes in the future
(e.g. to an APB or a custom bus), only `hm_axil_if` is replaced.

## 3. Internal interfaces

### 3.1 Register bus (`hm_axil_if` → `hm_regs`)

A minimal single-cycle bus. One write and one read may occur in the same cycle.

| Signal         | Dir (from `hm_axil_if`) | Width | Description                                         |
|----------------|-------------------------|-------|-----------------------------------------------------|
| `reg_wr_en`    | out | 1  | One-cycle pulse: perform a write this cycle                          |
| `reg_wr_addr`  | out | 10 | Word address (`AWADDR[11:2]`)                                        |
| `reg_wr_data`  | out | 32 | Write data                                                           |
| `reg_wr_strb`  | out | 4  | Byte enables                                                         |
| `reg_rd_en`    | out | 1  | One-cycle pulse: a read is performed this cycle                      |
| `reg_rd_addr`  | out | 10 | Word address (`ARADDR[11:2]`)                                        |
| `reg_rd_data`  | in  | 32 | Read data. **Combinational** from `reg_rd_addr`; sampled while `reg_rd_en` = 1 |

Timing contract:

- A write takes effect at the clock edge that ends the cycle where `reg_wr_en` = 1.
- `reg_rd_data` is sampled at the end of the cycle where `reg_rd_en` = 1. If a write to the
  same register happens in that same cycle, the old value is read (HM-ICD-001 §2.2).
- Reads have **no side effects** on register contents. `reg_rd_en` is only used by
  `hm_regs` to detect accesses to unmapped addresses (`EVENT.ADDR_ERR`).

### 3.2 `hm_regs` ⇄ `hm_bit`

| Signal          | Dir (from `hm_regs`) | Width | Description                                      |
|-----------------|----------------------|-------|--------------------------------------------------|
| `bit_start`     | out | 1 | One-cycle pulse: start an IBIT                                |
| `bit_fault_inj` | out | 1 | Level: fault injection armed (`CONTROL.BIT_FAULT_INJ`)        |
| `bit_busy`      | in  | 1 | Level: BIT running                                            |
| `bit_done`      | in  | 1 | One-cycle pulse: BIT finished (PBIT or IBIT)                  |
| `bit_pass`      | in  | 1 | Result, valid while `bit_done` = 1                            |
| `bit_is_pbit`   | in  | 1 | The finishing BIT was the PBIT, valid while `bit_done` = 1    |

`hm_bit` owns the PBIT start timer. `hm_regs` detects "start while busy"
(`EVENT.BIT_START_BUSY`) and does not forward that start request.

### 3.3 `hm_regs` ⇄ `hm_watchdog`

| Signal          | Dir (from `hm_regs`) | Width | Description                                       |
|-----------------|----------------------|-------|---------------------------------------------------|
| `wdg_en`        | out | 1  | Level: `CONTROL.WDG_EN`                                       |
| `wdg_timeout`   | out | 32 | `WDG_TIMEOUT` register value (µs, never 0)                    |
| `wdg_kick_wr`   | out | 1  | One-cycle pulse: write to `WDG_KICK`                          |
| `wdg_kick_data` | out | 32 | Data written to `WDG_KICK`                                    |
| `wdg_kick_full` | out | 1  | The write had `WSTRB` = `4'b1111`                             |
| `wdg_count`     | in  | 32 | Remaining time (µs) → `WDG_COUNT`                             |
| `wdg_expired`   | in  | 1  | Level → `STATUS.WDG_EXPIRED`                                  |
| `wdg_timeout_ev`| in  | 1  | One-cycle pulse on expiry → `EVENT.WDG_TIMEOUT`               |
| `wdg_bad_kick`  | in  | 1  | One-cycle pulse on wrong key → `EVENT.WDG_BAD_KICK`           |

The key check lives in `hm_watchdog`, so all watchdog behaviour (REQ-HM-WDG-*) is
verified in one module.

## 4. Clocking and reset

| Item         | Decision                                                                    |
|--------------|-----------------------------------------------------------------------------|
| Clock        | Single domain, `s_axi_aclk`, 100 MHz. No clock domain crossings.            |
| Reset        | `s_axi_aresetn`, active-low, **synchronous**, already synchronised by `proc_sys_reset` (ASM-02). |
| Reset scope  | **All** flip-flops are reset, to satisfy REQ-HM-GEN-004.                    |

Note on reset scope: AMD UG949 recommends resetting only control flip-flops and not the
datapath, to reduce routing and allow use of SRL/DSP/BRAM resources. In this IP the
datapath is tiny (a few hundred flip-flops), so the cost is negligible and resetting
everything gives a fully defined state, as the requirement asks. This trade-off is
revisited in larger designs.

## 5. RTL coding rules

| Rule | Reason |
|------|--------|
| SystemVerilog-2012, synthesizable subset only in `hw/rtl/`. | GEN-001; portability. |
| `logic` for all signals; no `reg`/`wire`. | One type, fewer mistakes. |
| `always_ff` for flip-flops, `always_comb` for combinational logic. Never plain `always`. | The tool checks the intent (e.g. warns on latches in `always_comb`). |
| Non-blocking (`<=`) in `always_ff`, blocking (`=`) in `always_comb`. | Avoids simulation/synthesis mismatches. |
| Every `always_comb` assigns a default value to every output first. | No inferred latches. |
| Every `case` has a `default`. | No latches, defined behaviour. |
| Suffix `_q` for registered signals, `_d` for their next-state value, `_n` for active-low. | Readability; the reader sees what is a flip-flop. |
| Constants and register offsets only from `hm_pkg`; no magic numbers in modules. | Single place to change; matches the ICD. |
| Header in every file with description and the requirements it implements. | Traceability from code to requirements. |
| Requirement IDs in comments where they are implemented (`// REQ-HM-BUS-004`). | Traceability at line level. |
| Explicit handling of unused inputs. | Clean lint, intent documented. |
