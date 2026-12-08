# Industry-Standard RTL Coding Style (Tier-1 Engineer Reference)

This document consolidates modern RTL coding conventions from sources including Google's Verilog Style Guide, lowRISC (with industry overrides), WIA semiconductor design standards, and practical rules used in ASIC/FPGA front-end flows. It is written as a reference you can apply directly to daily coding practice.

---

## 1. Language & Tooling Baseline

| Item | Standard |
|---|---|
| Language | SystemVerilog (IEEE 1800-2017) synthesizable subset |
| File extensions | `.sv` for design, `.svh` for headers |
| Lint enforcement | Mandatory before synthesis (Verilator lint, SpyGlass, or tool-native) |
| Tool compatibility | Code must synthesize identically across Vivado, Quartus, and DC/Genus where applicable |

**Rule:** Do not use post-2012 SystemVerilog features in synthesizable RTL unless your target synthesis tool explicitly supports them. Reserve advanced constructs (classes, interfaces with modports in some flows) for verification.

---

## 2. File & Module Organization

- **One design element per file.** A module, package, or interface gets its own file. File name must match the design element name: `fifo_sync.sv` contains `module fifo_sync`.
- **Directory structure** should reflect hierarchy:
