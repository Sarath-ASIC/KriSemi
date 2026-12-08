Industry-Standard RTL Coding Style (Tier-1 Engineer Reference)
This document consolidates modern RTL coding conventions from sources including Google's Verilog Style Guide, lowRISC (with industry overrides), WIA semiconductor design standards, and practical rules used in ASIC/FPGA front-end flows. It is written as a reference you can apply directly to daily coding practice.

1. Language & Tooling Baseline
Item	Standard
Language	SystemVerilog (IEEE 1800-2017) synthesizable subset
File extensions	.sv for design, .svh for headers
Lint enforcement	Mandatory before synthesis (Verilator lint, SpyGlass, or tool-native)
Tool compatibility	Code must synthesize identically across Vivado, Quartus, and DC/Genus where applicable
Rule: Do not use post-2012 SystemVerilog features in synthesizable RTL unless your target synthesis tool explicitly supports them. Reserve advanced constructs (classes, interfaces with modports in some flows) for verification .

2. File & Module Organization
One design element per file. A module, package, or interface gets its own file. File name must match the design element name: fifo_sync.sv contains module fifo_sync .

Directory structure should reflect hierarchy:

text
rtl/
├── top.sv
├── core/
│   ├── alu.sv
│   └── regfile.sv
├── memory/
│   └── sram_ctrl.sv
└── peripherals/
    └── uart.sv

Header block at top of every file: license, author, date, brief description, and any synthesis tool caveats.

3. Naming Conventions (Modern Industry Override Style)
The following combines WIA standards, lowRISC baseline, and the widely-adopted "direction prefix" override used in ARM/Synopsys reference flows .

Construct	Style	Example
Module / package / interface	lower_snake_case	axi_lite_slave
Instance name	u_ prefix + snake_case	u_fifo, u_arbiter
Ports (input)	i_ prefix + snake_case	i_data, i_valid
Ports (output)	o_ prefix + snake_case	o_ready, o_result
Ports (bidirectional)	io_ prefix	io_sda
Clock	clk (single) or {domain}_clk	sys_clk, pixel_clk
Reset (active-low)	rst_n (single) or {domain}_rst_n	sys_rst_n
Parameter (externally tunable)	ALL_CAPS	DATA_WIDTH, DEPTH
Localparam (internal)	L_ prefix + ALL_CAPS	L_ADDR_BITS, L_CNT_MAX
Enum type	lower_snake_case_e	state_e
Enum values	ALL_CAPS	ST_IDLE, ST_DONE
Registered signal	_q suffix	data_q, state_q
Combinational next-state	_d suffix	data_d, state_d
Pipeline stage	_q2, _q3	valid_q2
Generate block	gen_ prefix	gen_pipeline_stage
Clock/reset exception: clk and rst_n do not carry the i_ prefix—they are always inputs and appear frequently enough that brevity wins .

Prohibited: CamelCase anywhere. No StIdle, no DataWidth .

4. Always Block Discipline (Non-Negotiable)
4.1 Use the correct always variant
Intent	Keyword	Assignment
Sequential (flip-flops)	always_ff	Non-blocking <=
Combinational	always_comb	Blocking =
Intentional latch (rare)	always_latch	Blocking =
Never use plain always @* or always @(posedge clk) in SystemVerilog RTL. always_ff and always_comb allow the tool to check your intent: always_comb errors if non-combinational logic is inferred; always_ff restricts you to one event control and non-blocking assignments .

4.2 Default assignments prevent latches
Every always_comb block must assign defaults to all outputs at the top:

systemverilog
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

Every case statement in combinational logic must have a default branch. Incomplete branches infer latches, which break STA, DFT scan insertion, and CDC analysis .

4.3 Never mix assignment types in one block
systemverilog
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

5. Reset Strategy
5.1 Every sequential element has a defined reset
No register may power up unknown. Every always_ff must include reset logic in its sensitivity list (or synchronous check as first statement) .

5.2 Choose reset type deliberately
Target	Preferred reset	Rationale
FPGA	Asynchronous assert, synchronous de-assert (rst_n in sensitivity list)	Leverages dedicated global reset routing; avoids recovery/removal issues
ASIC	Synchronous reset	Avoids reset tree timing closure complexity; DFT-friendly
Mixed / CDC-heavy	Async assert, sync de-assert	Best of both; requires reset synchronizer per domain
The WIA standard permits both; the key requirement is consistency within a module hierarchy—never mix active-high and active-low resets without explicit adaptation .

5.3 Reset coverage decision
Not every register needs reset. Common practice:

Reset: control/state registers, valid/ready flags, output registers visible to other domains.

Do not reset: data-path pipeline registers whose validity is tracked by a reset valid bit. This saves area and routing .

6. Clocking & CDC Rules
6.1 Never use logic signals as clocks
Do not write always_ff @(posedge some_logic_signal). Use only dedicated clock resources. Gated clocks introduce skew, glitch risk, and force additional timing analysis corners .

6.2 Clock Domain Crossing (mandatory techniques)
Signal type	Required structure
Single-bit control	2-FF synchronizer in destination domain
Multi-bit data bus	Async FIFO or Gray-code pointer with handshake
Multi-bit counter (never)	Do not synchronize binary counters bit-by-bit with 2-FF synchronizers
systemverilog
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

6.3 Clock naming enforces domain awareness
In multi-clock designs, every clock and reset carries its domain prefix: sys_clk/sys_rst_n, pixel_clk/pixel_rst_n. CDC analysis tools can auto-identify domains from naming patterns .

7. Registered I/O (Critical for Timing Closure)
Tier-1 practice: Register module inputs and outputs whenever practical.

Registered output: Compute → flip-flop → output port. This confines the critical path inside your module and gives the consumer a full clock period .

Combinational output is acceptable only for thin glue logic or deliberate passthrough, and should be a documented choice.

systemverilog
// Preferred: output driven directly from flip-flop
always_ff @(posedge clk or negedge rst_n) begin
  if (!rst_n) o_result <= '0;
  else        o_result <= result_comb;
end
8. Combinational Logic Hygiene
Use unique case or priority case to express design intent. unique flags simulation violations if no branch matches or multiple branches match; priority allows synthesis to implement parallel or priority structure as intended .

Avoid casex. Use case inside for wildcard matching—it provides asymmetric matching and avoids pre-synthesis simulation surprises with z values .

Explicit bit-width everywhere. Never rely on implicit extension or truncation. If assigning a 16-bit result to an 8-bit register, slice explicitly: result[7:0] .

9. Finite State Machine (FSM) Rules
Every FSM must have:

A legal reset state (typically ST_IDLE)

A default transition in the combinational next-state logic

An illegal-state recovery strategy—either a default that returns to IDLE, or explicit handling

Use typedef enum for states, with ALL_CAPS values. The _q/_d suffix pair makes the registered/next-state split visible at a glance .

10. Parameterization & Constants
Never hard-code magic numbers. Use parameter or localparam .

Distinguish external vs internal: parameter DATA_WIDTH = 32 (tunable at instantiation); localparam L_ADDR_BITS = $clog2(DEPTH) (internal derivation) .

Use '0 and '1 for all-zeros/all-ones rather than 0 or {WIDTH{1'b0}} — self-sizing and width-safe .

11. Synthesizability Checklist
Prohibited in RTL	Reason
initial blocks (except FPGA register initialization with vendor support)	Ignored by synthesis; silicon behavior diverges
#delay	Simulation-only construct
$display, $finish	Testbench constructs
force / release	Non-synthesizable
Real numbers	Not synthesizable
Dynamic arrays / queues / classes	Verification-only
All testbench constructs belong in *_tb.sv files, never in rtl/ .

12. Design-for-Verification (Lightweight in RTL)
Tier-1 teams add minimal assertions directly in RTL for protocol and safety checks:

ready/valid handshake: Assert that valid remains stable while ready is low.

One-hot checks: For state machines or arbiters.

Reset value check: Confirm registers exit reset at known values.

These are written as concurrent SVA properties bound to the module, with one explicit clock and reset per property .

13. Summary Card (Pin This)
Discipline	The Rule
Assignment	<= in always_ff, = in always_comb. Never mix.
Latches	Defaults at top of every always_comb. default in every case.
Reset	Every always_ff has reset. Consistent polarity. Control reset, data may not.
Clock	No logic as clock. CDC uses 2-FF (control) or async FIFO (data).
Width	No implicit truncation/extension. Slice explicitly.
Naming	i_/o_ ports, _q/_d signals, L_ localparams, no CamelCase.
Outputs	Registered preferred. Combinational only with justification.
