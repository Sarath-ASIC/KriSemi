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




- **Header block** at top of every file: license, author, date, brief description, and any synthesis tool caveats.

---

## 3. Naming Conventions (Modern Industry Override Style)

The following combines WIA standards, lowRISC baseline, and the widely-adopted "direction prefix" override used in ARM/Synopsys reference flows.

| Construct | Style | Example |
|---|---|---|
| Module / package / interface | `lower_snake_case` | `axi_lite_slave` |
| Instance name | `u_` prefix + snake_case | `u_fifo`, `u_arbiter` |
| Ports (input) | `i_` prefix + snake_case | `i_data`, `i_valid` |
| Ports (output) | `o_` prefix + snake_case | `o_ready`, `o_result` |
| Ports (bidirectional) | `io_` prefix | `io_sda` |
| Clock | `clk` (single) or `{domain}_clk` | `sys_clk`, `pixel_clk` |
| Reset (active-low) | `rst_n` (single) or `{domain}_rst_n` | `sys_rst_n` |
| Parameter (externally tunable) | `ALL_CAPS` | `DATA_WIDTH`, `DEPTH` |
| Localparam (internal) | `L_` prefix + `ALL_CAPS` | `L_ADDR_BITS`, `L_CNT_MAX` |
| Enum type | `lower_snake_case_e` | `state_e` |
| Enum values | `ALL_CAPS` | `ST_IDLE`, `ST_DONE` |
| Registered signal | `_q` suffix | `data_q`, `state_q` |
| Combinational next-state | `_d` suffix | `data_d`, `state_d` |
| Pipeline stage | `_q2`, `_q3` | `valid_q2` |
| Generate block | `gen_` prefix | `gen_pipeline_stage` |

**Clock/reset exception:** `clk` and `rst_n` do **not** carry the `i_` prefix—they are always inputs and appear frequently enough that brevity wins.

**Prohibited:** CamelCase anywhere. No `StIdle`, no `DataWidth`.

---

## 4. Always Block Discipline (Non-Negotiable)

### 4.1 Use the correct always variant

| Intent | Keyword | Assignment |
|---|---|---|
| Sequential (flip-flops) | `always_ff` | Non-blocking `<=` |
| Combinational | `always_comb` | Blocking `=` |
| Intentional latch (rare) | `always_latch` | Blocking `=` |

**Never use plain `always @*` or `always @(posedge clk)` in SystemVerilog RTL.** `always_ff` and `always_comb` allow the tool to check your intent: `always_comb` errors if non-combinational logic is inferred; `always_ff` restricts you to one event control and non-blocking assignments.

### 4.2 Default assignments prevent latches

Every `always_comb` block must assign defaults to **all** outputs at the top:

```systemverilog
always_comb begin
  next_state   = state_q;      // default: hold
  output_valid = 1'b0;         // default: inactive
  case (state_q)
    ST_IDLE: if (start) next_state = ST_RUN;
    ST_RUN: begin
      output_valid = 1'b1;
      if (done) next_state = ST_IDLE;
    end
    default: next_state = ST_IDLE;
  endcase
end


- **Header block** at top of every file: license, author, date, brief description, and any synthesis tool caveats.

---

## 3. Naming Conventions (Modern Industry Override Style)

The following combines WIA standards, lowRISC baseline, and the widely-adopted "direction prefix" override used in ARM/Synopsys reference flows.

| Construct | Style | Example |
|---|---|---|
| Module / package / interface | `lower_snake_case` | `axi_lite_slave` |
| Instance name | `u_` prefix + snake_case | `u_fifo`, `u_arbiter` |
| Ports (input) | `i_` prefix + snake_case | `i_data`, `i_valid` |
| Ports (output) | `o_` prefix + snake_case | `o_ready`, `o_result` |
| Ports (bidirectional) | `io_` prefix | `io_sda` |
| Clock | `clk` (single) or `{domain}_clk` | `sys_clk`, `pixel_clk` |
| Reset (active-low) | `rst_n` (single) or `{domain}_rst_n` | `sys_rst_n` |
| Parameter (externally tunable) | `ALL_CAPS` | `DATA_WIDTH`, `DEPTH` |
| Localparam (internal) | `L_` prefix + `ALL_CAPS` | `L_ADDR_BITS`, `L_CNT_MAX` |
| Enum type | `lower_snake_case_e` | `state_e` |
| Enum values | `ALL_CAPS` | `ST_IDLE`, `ST_DONE` |
| Registered signal | `_q` suffix | `data_q`, `state_q` |
| Combinational next-state | `_d` suffix | `data_d`, `state_d` |
| Pipeline stage | `_q2`, `_q3` | `valid_q2` |
| Generate block | `gen_` prefix | `gen_pipeline_stage` |

**Clock/reset exception:** `clk` and `rst_n` do **not** carry the `i_` prefix—they are always inputs and appear frequently enough that brevity wins.

**Prohibited:** CamelCase anywhere. No `StIdle`, no `DataWidth`.

---

## 4. Always Block Discipline (Non-Negotiable)

### 4.1 Use the correct always variant

| Intent | Keyword | Assignment |
|---|---|---|
| Sequential (flip-flops) | `always_ff` | Non-blocking `<=` |
| Combinational | `always_comb` | Blocking `=` |
| Intentional latch (rare) | `always_latch` | Blocking `=` |

**Never use plain `always @*` or `always @(posedge clk)` in SystemVerilog RTL.** `always_ff` and `always_comb` allow the tool to check your intent: `always_comb` errors if non-combinational logic is inferred; `always_ff` restricts you to one event control and non-blocking assignments.

### 4.2 Default assignments prevent latches

Every `always_comb` block must assign defaults to **all** outputs at the top:

```systemverilog
always_comb begin
  next_state   = state_q;      // default: hold
  output_valid = 1'b0;         // default: inactive
  case (state_q)
    ST_IDLE: if (start) next_state = ST_RUN;
    ST_RUN: begin
      output_valid = 1'b1;
      if (done) next_state = ST_IDLE;
    end
    default: next_state = ST_IDLE;
  endcase
end

// WRONG — race condition in simulation, synthesis mismatch risk
always_ff @(posedge clk) begin
  temp = data_in;    // blocking in sequential block
  reg_a <= temp;
end

// CORRECT
always_comb begin
  temp_comb = data_in & enable;
end
always_ff @(posedge clk) begin
  reg_a <= temp_comb;
end

// 2-FF synchronizer — control signals only
always_ff @(posedge clk_dst or negedge rst_dst_n) begin
  if (!rst_dst_n) begin
    sync_ff1 <= 1'b0;
    sync_ff2 <= 1'b0;
  end else begin
    sync_ff1 <= signal_src;
    sync_ff2 <= sync_ff1;
  end
end
assign signal_dst = sync_ff2;


// ============================================================
// Module: <module_name>
// Author: <name>
// Date:   <YYYY-MM-DD>
// Brief:  <one-line description>
// ============================================================

module module_name #(
  parameter int DATA_WIDTH = 32,
  parameter int DEPTH      = 16
) (
  input  logic                  clk,
  input  logic                  rst_n,
  input  logic [DATA_WIDTH-1:0] i_data,
  input  logic                  i_valid,
  output logic                  o_ready,
  output logic [DATA_WIDTH-1:0] o_data,
  output logic                  o_valid
);

  // Local parameters
  localparam int L_ADDR_BITS = $clog2(DEPTH);

  // Internal signals
  logic [DATA_WIDTH-1:0] data_q, data_d;
  logic                  valid_q, valid_d;

  // Combinational logic
  always_comb begin
    data_d  = data_q;
    valid_d = valid_q;
    o_ready = 1'b1;
    if (i_valid) begin
      data_d  = i_data;
      valid_d = 1'b1;
    end
  end

  // Sequential logic
  always_ff @(posedge clk or negedge rst_n) begin
    if (!rst_n) begin
      data_q  <= '0;
      valid_q <= 1'b0;
    end else begin
      data_q  <= data_d;
      valid_q <= valid_d;
    end
  end

  // Outputs
  assign o_data  = data_q;
  assign o_valid = valid_q;

endmodule
