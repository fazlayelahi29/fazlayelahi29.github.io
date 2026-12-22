# Design Specification

**Project & Repository:** `elahi_rv32e` https://github.com/fazlayelahi29/elahi_rv32e 

  

**Top-Level Silicon Macro:** `elahi_rv32e_core`

  

**Author & Sole Designer:** Fazlay Elahi (Copyright © 2026 Fazlay Elahi)

  

**License:** Apache License, Version 2.0 (`LICENSE`, `NOTICE`)

  

**Instruction Set Architecture:** RISC-V `RV32E` Unprivileged Base Integer ISA (`40 / 40` Instructions, `16 × 32-bit` Registers `x0`–`x15`)

  

**Foundry Process & Standard-Cell Library:** SkyWater 130 nm CMOS (`sky130A`, `sky130_fd_sc_hd`, `unithd` site)

  

**Target & Signoff Frequency:** `50.0 MHz` (`20.0 ns` period; worst-corner SS $F_{\max} \approx 56.01\text{ MHz}$, nominal TT $F_{\max} \approx 107.85\text{ MHz}$)

  

**Signoff & Verification Baseline:** `runs/sky130a_50mhz` — `13 / 13` Zero-Violation Physical/STA Signoff Gates & `12 / 12` Post-Layout GLS Exact Cycle Parity

  

## 1. Executive Summary & Master Silicon Scorecard

`elahi_rv32e` is defined as a standalone, synthesizable 32-bit multi-cycle RISC-V (`RV32E`) processor core that has been designed from first principles in modular Verilog-2001 RTL and processed through a complete, automated standard-cell semi-custom ASIC RTL-to-GDSII flow targeting the open-source SkyWater 130 nm CMOS foundry PDK (`sky130A`, `sky130_fd_sc_hd`).

  

The entire 40-instruction base `RV32E` unprivileged integer instruction set is implemented by the processor, while the embedded 16-register space (`x0`–`x15`) is strictly enforced by trapping any architectural reference to `x16`–`x31` as an illegal instruction. Full little-endian byte and halfword memory transfers (`LB`, `LH`, `LW`, `LBU`, `LHU`, `SB`, `SH`, `SW`) are supported, misaligned data accesses and taken misaligned control-flow targets are detected prior to state mutation, and external communication is conducted over a stall-safe 32-bit word-aligned valid/ready external memory bus.

  

### Master Silicon Scorecard (`runs/sky130a_50mhz`)

|**Category**|**Metric**|**Verified Signoff Value**|
|---|---|---|
|**Architecture**|Instruction Set Architecture|Full Base RISC-V `RV32E` (`40 / 40` instructions)|
|**Architecture**|Register File|`16 × 32-bit` (`x0` hardwired to `0`; strict `x16`–`x31` trap)|
|**Architecture**|Execution Engine|6-State Non-Pipelined Multi-Cycle FSM (`S_FETCH`–`S_HALT`)|
|**Interface**|Memory Bus & Macro Pins|32-bit Valid/Ready Word-Aligned Bus + `mem_wstrb[3:0]`; `107` signal + `2` power = `109` total pins|
|**Process & Library**|Foundry PDK / Stdcell Library|SkyWater `sky130A` (130 nm CMOS) / `sky130_fd_sc_hd` (`unithd` site)|
|**Timing (Target)**|Clock Frequency / Period|`50.0 MHz` (`20.0 ns`)|
|**Timing (Setup Worst)**|Worst-Corner Setup Slack (`max_ss_100C_1v60`)|**`+2.146 ns`** (`0` violations across all 9 corners; analytical SS $F_{\max} \approx 56.01\text{ MHz}$)|
|**Timing (Setup Nom)**|Nominal-Corner Setup Slack (`nom_tt_025C_1v80`)|**`+10.728 ns`** (analytical TT $F_{\max} \approx 107.85\text{ MHz}$)|
|**Timing (Hold Worst)**|Worst-Corner Hold Slack (`min_ff_n40C_1v95`)|**`+0.117 ns`** (`0` violations across all 9 corners)|
|**Electrical DRV**|Max Slew / Max Cap / Max Fanout Violations|**`0` / `0` / `0`** across all 9 PVT/RC corners|
|**Physical Area**|Die Dimensions / Die Area|`383.74 µm × 394.46 µm` (`151,370 µm²` / `0.1514 mm²`)|
|**Physical Area**|Core Area / Active Stdcell Area|`138,846 µm²` / `65,575.4 µm²` (`47.229%` utilization)|
|**Instance Count**|Total / Active Stdcells / Fill / Flip-Flops|`19,101` total (`8,881` active + `10,220` fill; `716` sequential cells)|
|**Interconnect**|Final Routed Wirelength / Vias|`265,711 µm` (`0.2657 m`) / `48,297` single-cut vias (`0` routing DRC)|
|**Power (Nominal TT)**|Total / Internal / Switching / Leakage (`25 °C, 1.80 V`)|`4.12469 mW` (`2.94054 mW` / `1.18410 mW` / `51.61 nW`)|
|**Power (Worst Corner)**|Worst-Corner Total Power (`metrics.json`)|`4.86120 mW` (`3.37785 mW` internal / `1.48325 mW` switching / `101.56 nW` leakage)|
|**Power Integrity**|Worst Static IR Drop (`VPWR` / `VGND`, TT)|`276.08 µV` (`0.0153%` of `1.80 V`) / `265.28 µV` (`0` PDN violations)|
|**Physical Signoff**|Magic DRC / KLayout DRC / KLayout XOR / Netgen LVS / Antenna|**`0` / `0` / `0` / `0` / `0`**|
|**Verification**|Verilator Lint / Latches / RTL Sim / Post-Layout GLS|`0` lint warnings, `0` latches, **`12 / 12` RTL PASS**, **`12 / 12` GLS PASS** (exact cycle parity)|

## 2. Design Scope, Engineering Objectives & Workstation Context

### 2.1 Engineering Objectives

1. **Strict Architectural Fidelity:** Every instruction in the unprivileged base `RV32E` specification (`40 / 40`) is implemented without omission—including full 5-bit immediate shift amounts (`shamt = 0..31`), signed/unsigned 32-bit comparison extremes, little-endian sub-word loads/stores, `JALR` LSB masking, `FENCE`, `ECALL`/`EBREAK`, and strict `x16`–`x31` trapping.
    
2. **Semi-Custom ASIC Hardening:** A hard macro (`elahi_rv32e_core`) is closed in SkyWater 130 nm CMOS at `50.0 MHz` with zero physical, electrical, or timing violations across all 9 RC × PVT signoff corners.
    
3. **End-to-End Verification Discipline:** Functional and protocol correctness are demonstrated at both RTL and post-PnR standard-cell netlist levels (`40,121`-line netlist) through automated, reproducible scripts without manual GUI modifications.
    

### 2.2 Development & Signoff Workstation Environment (`The Lab`)

All RTL simulation, physical synthesis, place-and-route, signoff extraction, gate-level simulation, and GUI inspection were executed locally on a bare-metal Linux engineering workstation utilizing a strictly containerized open-source silicon stack:

  

- **Host Platform:** An HP ENVY x360 m6 Convertible (`Intel Core i5-6200U`, 2 physical cores / 4 logical threads, `16 GB` dual-channel DDR4-2133, `Intel HD Graphics 520`, and a dedicated `250 GB` Samsung 860 EVO SATA SSD formatted with `ext4` and `filetype`/`d_type` enabled) was utilized.
    
- **Host Operating System:** Bare-metal `Ubuntu 22.04.5 LTS` (`Linux 6.8.0-149-generic` HWE kernel, native X11 `DISPLAY=:1`, `UFW` active, `AppArmor` enforcing) was deployed, with `0` native host VLSI binaries installed so that library and `PATH` conflicts were prevented.
    
- **Container Runtime & Silicon Image:** Official APT `Docker Engine` (`docker-ce` `29.10.x`, `overlayfs`, Cgroups v2) was employed to execute Professor Harald Pretl's unmodified **`IIC-OSIC-TOOLS` Release `2026.11`** (`hpretl/iic-osic-tools:latest`, container base `Ubuntu 24.04.5 LTS`), with `/home/fazlayelahi29/eda/designs/elahi_rv32e` ↔ `/foss/designs/elahi_rv32e` bind-mounted at `UID 1000:1000`.
    

## 3. Complete EDA Toolchain, Infrastructure & Role Matrix

Every software tool, library, and automation utility employed across the complete design, verification, physical implementation, signoff, and publication lifecycle of `elahi_rv32e` is documented below together with its exact technical role:

  

|**Lifecycle Stage**|**Tool / Software**|**Verified Version / Source**|**Exact Role Performed in elahi_rv32e**|
|---|---|---|---|
|**Foundry PDK**|**SkyWater `sky130A` (`sky130_fd_sc_hd`)**|`ciel`-managed under `/foss/pdks/sky130A`|Standard-cell Liberty timing models (`.lib`), abstract LEF, layout GDS, Magic/KLayout DRC rules, Netgen LVS setup, and Verilog behavioral cell models (`primitives.v`, `sky130_fd_sc_hd.v`) are supplied|
|**Container Ecosystem**|**Docker Engine + `IIC-OSIC-TOOLS`**|`docker-ce 29.10.x` + `2026.11`|A 100% reproducible, isolated, offline-capable open-source ASIC environment with native X11 GUI forwarding (`start_x.sh`) is provided|
|**Host Interface & Build**|**KDE Konsole, Bash, GNU Make**|`konsole 21.12.3`, `bash 5.1`, `make 4.3`|The host command interface (`KDE Konsole`), container shell (`XFCE4 Terminal`), and single-command workflow entry points (`Makefile`, `run.sh`, `scripts/*.sh`) are provided|
|**Test Assembler**|**Python 3**|`Python 3.12` (container) / `3.10` (host)|`test/gen_rv32e_tests.py`, a custom two-pass RV32E assembler generating all 10 binary `.hex` memory images (driving 12 verification suites), is executed|
|**RTL Static Linting**|**Verilator**|`Verilator 5.054`|Strict `--lint-only -Wall` static analysis (and LibreLane's `ERROR_ON_LINTER_WARNINGS: true` gate) is executed, by which `0` errors and `0` warnings are certified|
|**RTL & Gate Simulation**|**Icarus Verilog (`iverilog` / `vvp`)**|`Icarus Verilog 14.0 (devel)`|All 12 pre-silicon RTL suites (`tb_elahi_rv32e_core.v`) and all 12 post-layout standard-cell GLS suites (`tb_elahi_rv32e_core_gls.v`) are compiled and simulated|
|**Waveform Inspection**|**GTKWave**|Bundled `2026.11`|`.vcd` simulation dumps (`build/vcd/*.vcd`) are visualized for FSM state progression, instruction decoding, bus handshakes, sub-word strobing, and exception traps|
|**ASIC Flow Orchestrator**|**LibreLane**|`LibreLane v3.1.0.dev6`|The complete RTL-to-GDSII pipeline defined in `config.json` is orchestrated, with step sequencing, SDC injection, corner matrices, and final metric/deliverable export managed|
|**Logic Synthesis**|**Yosys + ABC**|`Yosys 0.71`|All 5 Verilog files are elaborated, `0` inferred latches and `0` unmapped cells are verified, combinational/sequential logic is optimized, and mapping to `sky130_fd_sc_hd` is performed in compliance with the 67-cell exclusion list|
|**Physical PnR & Extraction**|**OpenROAD (incl. OpenRCX, TritonRoute, FastRoute, PDN)**|`OpenROAD 26Q4-2518`|Floorplanning (`137` rows, `110,970` sites), I/O pin placement, tap/decap insertion, PDN ring/grid synthesis, global & detailed placement, multi-corner CTS, pre-/post-GRT buffer resizing, global/detailed routing, antenna diode repair, fill insertion, 3-corner RC SPEF extraction, IR-drop analysis, and `.odb` GUI visualization are performed|
|**Static Timing & Power**|**OpenSTA**|Bundled inside OpenROAD/LibreLane|Exhaustive 9-corner multi-PVT/RC static timing analysis, electrical DRV checks (slew/cap/fanout), and vectorless power estimation are executed, and 9-corner `.lib` and `.sdf` signoff views are exported|
|**Layout, DRC & PEX**|**Magic VLSI**|`Magic 8.3.706`|Native `.mag` layout is generated, `elahi_rv32e_core.magic.gds` is streamed out, foundry DRC (`0` errors, `0` illegal overlaps) is executed, and a physical SPICE netlist (`elahi_rv32e_core.spice`) is extracted for LVS|
|**Independent DRC, XOR & 2.5D**|**KLayout**|`KLayout 0.30.14`|Independent `elahi_rv32e_core.klayout.gds` is streamed out, independent foundry DRC (`0` errors) is executed, geometric XOR diff against Magic GDS (`0` differences) is performed, full-die PNG (`elahi_rv32e_core.png`) is rendered, and interactive 2D/2.5D mask inspection is provided|
|**LVS Signoff**|**Netgen**|`Netgen 1.5.332`|Layout-Versus-Schematic equivalence checking is executed between Magic-extracted `elahi_rv32e_core.spice` and the power-aware gate netlist `elahi_rv32e_core.pnl.v` (`0` errors, `0` mismatches)|
|**Version Control & Release**|**Git & GitHub CLI (`gh`)**|`git 2.34.1`, `gh 2.107.0` (Ed25519 SSH)|RTL, constraints, scripts, reports, and Apache-2.0 legal metadata are tracked while transient `build/` and `runs/` trees are excluded via `.gitignore`|

## 4. System Architecture & Microarchitectural Block Diagram

A **unified-memory (Princeton) multi-cycle microarchitecture** is employed by `elahi_rv32e_core` so that combinational hardware duplication is minimized while deterministic timing closure is achieved:

  

- **Shared Datapath Reuse:** Register-register/register-immediate operations, branch targets (`PC + imm_B`), jump targets (`PC + imm_J` and `rs1 + imm_I`), upper-immediate composition (`0 + imm_U` and `PC + imm_U`), and load/store effective byte addresses (`rs1 + imm_I/S`) are all computed by a single 32-bit combinational ALU (`elahi_rv32e_alu`).
    
- **Dedicated Auxiliary Resources:** Sequential next-PC and subroutine link addresses are calculated by a dedicated 32-bit incrementer (`pc_plus4 = pc + 32'd4`), while all six signed/unsigned branch conditions are resolved directly from `a_reg` and `b_reg` in parallel with ALU branch-target computation during `S_EXEC` by a dedicated combinational branch comparator (`branch_taken`).
    
- **Modular Verilog-2001 Hierarchy:** Strict net declaration checking is enforced in all five RTL files via `` `default_nettype none `` at file entry, and `` `default_nettype wire `` is restored at file exit.
    

### Microarchitectural Block Diagram (`elahi_rv32e_core`)

Plaintext

```
                       clk, rst_n (Synchronous Active-Low Reset)
                                          |
                                          v
+======================================================================================+
|                           elahi_rv32e_core (Top-Level Macro)                         |
|                                                                                      |
|   +------------------+      +----------------------------------------------------+   |
|   |   External Bus   |      |        6-State Multi-Cycle Control FSM             |   |
|   |  (Word-Aligned)  |<---->|   S_FETCH -> S_DECODE -> S_EXEC -> S_MEM -> S_WB   |   |
|   |                  |      |                          `------> S_HALT           |   |
|   | mem_valid    (O) |      +-------------------------+--------------------------+   |
|   | mem_we       (O) |                                |                              |
|   | mem_wstrb[3:0](O)|      +-------------------------v--------------------------+   |
|   | mem_addr[31:0](O)|      |   elahi_rv32e_ctrl (40-Instr RV32E Decoder)        |   |
|   | mem_wdata[31:0](O|      |   opcode, funct3, funct7, is_sys_halt,             |   |
|   | mem_rdata[31:0](I|      |   rd_hi, rs1_hi, rs2_hi -> alu_op, src_a/b,        |   |
|   | mem_ready    (I) |      |   is_load/store/branch/jal/jalr/fence,             |   |
|   +--------+---------+      |   reg_write, sys_halt, illegal_op                  |   |
|            |                +-------------------------+--------------------------+   |
|            | mem_rdata                                ^ ir[31:0]                     |
|            v                                          |                              |
|   +--------+--------+      +--------------------------+--------------------------+   |
|   |   IR [31:0]     |----->|    elahi_rv32e_imm (I / S / B / U / J Sign-Ext)     |   |
|   +-----------------+      +--------------------------+--------------------------+   |
|            |                                          | imm[31:0]                    |
|            | rs1_addr[3:0], rs2_addr[3:0], rd_addr[3:0]                              |
|            v                                          |                              |
|   +--------+------------------------------------+     |                              |
|   |      elahi_rv32e_regfile (16 x 32-bit)      |     |                              |
|   |      x0 = 0 (Hardwired), x1..x15 RAM        |     |                              |
|   +----------+-----------------------+----------+     |                              |
|              | rdata1                | rdata2         |                              |
|              v                       v                |                              |
|       +------+-----+          +------+-----+          |                              |
|       | a_reg[31:0]|          | b_reg[31:0]|          |                              |
|       +------+-----+          +------+-----+          |                              |
|              |                       |                |                              |
|              |---> Branch Comp <-----|                |                              |
|              |     (6 Conds)         |                |                              |
|              v                       v                v                              |
|     +--------+--------+       +------+----------------+-----+                        |
|     | Mux A (3-to-1)  |       |      Mux B (2-to-1)         |                        |
|     | a_reg | PC | 0  |       |      b_reg  |  imm          |                        |
|     +--------+--------+       +--------------+--------------+                        |
|              | alu_a                         | alu_b                                 |
|              +---------------+---------------+                                       |
|                              v                                                       |
|                    +---------+---------+       +-----------------------+             |
|                    |  elahi_rv32e_alu  |------>| PC [31:0] & pc_plus4  |             |
|                    |  (10 Operations)  |       | (jump_target, align)  |             |
|                    +---------+---------+       +-----------------------+             |
|                              | alu_result                                            |
|                              v                                                       |
|                    +---------+---------+       +-----------------------+             |
|                    | alu_out_reg[31:0] |       |   mem_data_reg[31:0]  |             |
|                    +---------+---------+       +-----------+-----------+             |
|                              |                             |                         |
|         (Address / ALU WB)   |                             v                         |
|                              |               +-------------+-------------+           |
|                              |               | Little-Endian Load Align  |           |
|                              |               | (LB/LH/LW/LBU/LHU)        |           |
|                              |               +-------------+-------------+           |
|                              +-------------->+  WB Mux     |<------------+           |
|                                              +------+------+                         |
|                                                     | rf_wdata -> regfile            |
|                                                                                      |
|   Status Outputs: halted (O), trap (O)        Power Pins: VPWR, VGND (PDN Ring/Grid) |
+======================================================================================+
```

### RTL Source File Hierarchy (`src/`)

|**File Path**|**Module Name**|**File Size (Bytes)**|**Architectural Role**|
|---|---|---|---|
|`src/elahi_rv32e_core.v`|`elahi_rv32e_core`|`10,690`|Top-level core in which the 6-state FSM, architectural registers, branch comparator, load/store byte alignment, trap logic, and valid/ready memory bus are instantiated|
|`src/elahi_rv32e_ctrl.v`|`elahi_rv32e_ctrl`|`8,639`|Full 40-instruction RV32E decoder in which `uses_rd`/`uses_rs1`/`uses_rs2` operand masks, strict `x16`–`x31` trapping, and illegal-op output gating are implemented|
|`src/elahi_rv32e_alu.v`|`elahi_rv32e_alu`|`1,224`|32-bit combinational ALU in which all 10 arithmetic, logical, signed/unsigned comparison, and barrel shift operations are implemented|
|`src/elahi_rv32e_imm.v`|`elahi_rv32e_imm`|`1,099`|Combinational sign-extending immediate extractor by which RISC-V `I`, `S`, `B`, `U`, and `J` instruction encodings are decoded|
|`src/elahi_rv32e_regfile.v`|`elahi_rv32e_regfile`|`922`|`16 × 32-bit` RV32E register bank provided with 2 combinational read ports, 1 synchronous write port, synchronous reset, and hardwired `x0 = 0`|

## 5. Top-Level Pinout & External Memory Bus Protocol Specification

### 5.1 Complete Macro Pinout (`35` Signal Inputs + `72` Signal Outputs + `2` Power Pins = `109` Pins)

|**Port Name**|**Width**|**Direction**|**Timing / Domain**|**Reset State**|**Functional Description**|
|---|---|---|---|---|---|
|`clk`|1|Input|Primary Clock (`50 MHz`)|—|Positive-edge system clock by which all `716` sequential cells are driven|
|`rst_n`|1|Input|Synchronous (`clk`)|Active-Low|Synchronous active-low reset by which `state=S_FETCH`, `pc=0`, `ir=0`, `a_reg=0`, `b_reg=0`, `alu_out_reg=0`, `mem_data_reg=0`, `halted=0`, `trap=0`, and `x0`–`x15` are cleared|
|`mem_valid`|1|Output (`wire`)|Combinational from `state`|`1'b1` (in `S_FETCH`)|Asserted high in `S_FETCH` and `S_MEM`; guaranteed to remain `0` during `S_DECODE`, `S_EXEC`, `S_WB`, and `S_HALT` (`halted=1`)|
|`mem_we`|1|Output (`wire`)|Combinational (`S_MEM && is_store`)|`1'b0`|Write enable driven to `1` exclusively for stores in `S_MEM` and `0` for fetches and loads|
|`mem_wstrb`|4|Output (`wire`)|Combinational|`4'b0000`|Active-high byte-lane enables (`[0]`=bits `7:0`, `[1]`=`15:8`, `[2]`=`23:16`, `[3]`=`31:24`); held at `4'b0000` on all reads and non-store cycles|
|`mem_addr`|32|Output (`wire`)|Combinational (`S_MEM ? {EA[31:2],2'b00} : pc`)|`32'h0000_0000`|Word-aligned byte address in which `mem_addr[1:0]` is continuously maintained at `2'b00` during valid cycles|
|`mem_wdata`|32|Output (`wire`)|Combinational (`store_wdata`)|`32'h0000_0000`|Lane-replicated store data whereby `b_reg[7:0]` is replicated ×4 for `SB`, `b_reg[15:0]` is replicated ×2 for `SH`, and `b_reg[31:0]` is driven for `SW`|
|`mem_rdata`|32|Input|Synchronous (`clk`)|—|32-bit instruction or data word sampled on the rising edge of `clk` when `mem_valid && mem_ready`|
|`mem_ready`|1|Input|Synchronous (`clk`)|—|Memory slave ready handshake; `S_FETCH` or `S_MEM` is held indefinitely by the core while `mem_ready == 0`|
|`halted`|1|Output (`reg`)|Registered (`clk`)|`1'b0`|Permanently asserted at `1` upon entry into `S_HALT` (`ECALL`, `EBREAK`, or any trap); cleared solely by `rst_n == 0`|
|`trap`|1|Output (`reg`)|Registered (`clk`)|`1'b0`|Held at `0` on a normal `ECALL`/`EBREAK` halt; asserted at `1` upon illegal instruction, `x16`–`x31` access, misaligned memory access, or misaligned PC target|
|`VPWR`|1|Power|`1.80 V` Nominal|—|Macro positive power rail (physical PDN pins included in `.pnl.v` / `.lef` / `.gds`)|
|`VGND`|1|Ground|`0.00 V` Reference|—|Macro ground rail (physical PDN pins included in `.pnl.v` / `.lef` / `.gds`)|

### 5.2 Formal Bus Protocol Invariants

Six bus-level invariants are structurally guaranteed by `elahi_rv32e_core` and continuously asserted on every clock edge in both `tb_elahi_rv32e_core.v` and `tb_elahi_rv32e_core_gls.v`:

  

1. **Valid/Ready Transfer Completion:** A memory read or write is completed strictly on the rising edge of `clk` when `mem_valid === 1'b1` and `mem_ready === 1'b1`.
    
2. **Wait-State Signal Stability:** Whenever `mem_valid === 1'b1` and `mem_ready === 1'b0` on cycle $t$, `mem_valid`, `mem_we`, `mem_wstrb`, `mem_addr`, and (if `mem_we === 1'b1`) `mem_wdata` are maintained strictly invariant on cycle $t+1$ until `mem_ready` is asserted.
    
3. **Strict Word Alignment:** Whenever `mem_valid === 1'b1`, `mem_addr[1:0]` is strictly maintained at `2'b00`.
    
4. **Write-Enable / Byte-Strobe Coherence:** When `mem_valid === 1'b1`, `mem_wstrb !== 4'b0000` is required whenever `mem_we === 1'b1`, and `mem_wstrb === 4'b0000` is required whenever `mem_we === 1'b0`.
    
5. **Post-Halt Bus Quiescence:** Whenever `halted === 1'b1`, `mem_valid === 1'b0` is enforced.
    
6. **Zero `X`/`Z` Propagation:** Following synchronous reset release, no `X` or `Z` bits are permitted on control outputs (`mem_valid`, `mem_we`, `halted`, `trap`) or active bus payloads (`mem_addr`, `mem_wstrb`, and `mem_wdata` during writes).
    

### 5.3 Multi-Cycle Bus Handshake Waveforms (With Wait States)

Plaintext

```
Cycle:       |  T0  |  T1  |  T2  |  T3  |  T4  |  T5  |  T6  |
clk          _/‾‾\_/‾‾\_/‾‾\_/‾‾\_/‾‾\_/‾‾\_/‾‾\_/‾‾\_/‾‾\_/‾‾\_
state        [S_FETCH    ] [S_DEC][S_EXE][S_MEM           ][S_WB]
mem_valid    __/‾‾‾‾‾‾‾‾‾\_______________/‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾\_____
mem_addr     ==[  PC    ]==xxxxxxxxxxxxxx==[ {EA[31:2],0} ]==xxx
mem_we       ____________________________/‾‾‾‾(Store=1/Load=0)__
mem_wstrb    ____________________________==[ Byte Enables ]==___
mem_ready    ________/‾‾\_____________________________/‾‾\______
                     ^ Fetch latches IR   ^ Wait Stall ^ Data latched
```

## 6. Instruction Set Architecture (ISA) Specification — Complete 40 / 40 RV32E

**All 40 instructions** of the unprivileged RISC-V `RV32E` Base Integer ISA (`32`-bit fixed-width little-endian instruction words fetched from 4-byte-aligned addresses) are implemented by `elahi_rv32e_core`.

  

### 6.1 Embedded 16-Register Model & Strict Upper-Register Trapping

- **Architectural Registers:** `x0`–`x15` (`16 × 32-bit`) are addressed via `rd_addr = ir[10:7]`, `rs1_addr = ir[18:15]`, and `rs2_addr = ir[23:20]`.
    
- **Hardwired `x0`:** `32'h0000_0000` is always returned on reads of `x0`, and writes targeting `x0` are discarded.
    
- **Strict RV32E Enforcement (`x16`–`x31` Trap):** Bit 4 of each 5-bit register field (`rd_hi = ir[11]`, `rs1_hi = ir[19]`, `rs2_hi = ir[24]`) is inspected by the decoder and gated by instruction-specific operand-usage flags (`uses_rd`, `uses_rs1`, `uses_rs2`). Any instruction encoding by which `x16`–`x31` is architecturally read or written is immediately trapped in `S_DECODE` (`halted=1, trap=1`), whereas `uses_rs2 = 0` is retained for shift-immediate instructions (`SLLI`, `SRLI`, `SRAI`) so that valid 5-bit shift amounts `shamt = 16..31` (where `ir[24] == 1`) are executed without false traps.
    

### 6.2 Exhaustive 40-Instruction Decoding & Control Matrix

|**#**|**Mnemonic**|**Format**|**opcode[6:0]**|**funct3**|**funct7 / Exact Encoding**|**alu_op**|**alu_src_a**|**alu_src_b**|**reg_write**|**Checked (x16..31)**|**Core States**|**Architectural Semantics**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|1|`LUI`|U|`0110111`|—|—|`ADD`|`ZERO`|`imm`|1|`rd`|4|`x[rd] = {instr[31:12], 12'd0}`|
|2|`AUIPC`|U|`0010111`|—|—|`ADD`|`PC`|`imm`|1|`rd`|4|`x[rd] = PC + {instr[31:12], 12'd0}`|
|3|`JAL`|J|`1101111`|—|—|`ADD`|`PC`|`imm`|1|`rd`|4|`x[rd] = PC + 4`; `PC = PC + imm_J` (trapped if `[1:0]!=0`)|
|4|`JALR`|I|`1100111`|`000`|—|`ADD`|`RS1`|`imm`|1|`rd, rs1`|4|`x[rd] = PC + 4`; `PC = (x[rs1] + imm_I) & ~1` (trapped if `[1:0]!=0`)|
|5|`BEQ`|B|`1100011`|`000`|—|`ADD`|`PC`|`imm`|0|`rs1, rs2`|3|`if (x[rs1] == x[rs2]) PC = PC + imm_B`|
|6|`BNE`|B|`1100011`|`001`|—|`ADD`|`PC`|`imm`|0|`rs1, rs2`|3|`if (x[rs1] != x[rs2]) PC = PC + imm_B`|
|7|`BLT`|B|`1100011`|`100`|—|`ADD`|`PC`|`imm`|0|`rs1, rs2`|3|`if ($signed(x[rs1]) < $signed(x[rs2])) PC = PC + imm_B`|
|8|`BGE`|B|`1100011`|`101`|—|`ADD`|`PC`|`imm`|0|`rs1, rs2`|3|`if ($signed(x[rs1]) >= $signed(x[rs2])) PC = PC + imm_B`|
|9|`BLTU`|B|`1100011`|`110`|—|`ADD`|`PC`|`imm`|0|`rs1, rs2`|3|`if (x[rs1] < x[rs2]) PC = PC + imm_B`|
|10|`BGEU`|B|`1100011`|`111`|—|`ADD`|`PC`|`imm`|0|`rs1, rs2`|3|`if (x[rs1] >= x[rs2]) PC = PC + imm_B`|
|11|`LB`|I|`0000011`|`000`|—|`ADD`|`RS1`|`imm`|1|`rd, rs1`|5|`x[rd] = sext8(Mem[x[rs1] + imm_I])`|
|12|`LH`|I|`0000011`|`001`|—|`ADD`|`RS1`|`imm`|1|`rd, rs1`|5|`x[rd] = sext16(Mem[x[rs1] + imm_I])` (trapped if `EA[0]=1`)|
|13|`LW`|I|`0000011`|`010`|—|`ADD`|`RS1`|`imm`|1|`rd, rs1`|5|`x[rd] = Mem32[x[rs1] + imm_I]` (trapped if `EA[1:0]!=0`)|
|14|`LBU`|I|`0000011`|`100`|—|`ADD`|`RS1`|`imm`|1|`rd, rs1`|5|`x[rd] = zext8(Mem[x[rs1] + imm_I])`|
|15|`LHU`|I|`0000011`|`101`|—|`ADD`|`RS1`|`imm`|1|`rd, rs1`|5|`x[rd] = zext16(Mem[x[rs1] + imm_I])` (trapped if `EA[0]=1`)|
|16|`SB`|S|`0100011`|`000`|—|`ADD`|`RS1`|`imm`|0|`rs1, rs2`|4|`Mem8[x[rs1] + imm_S] = x[rs2][7:0]`|
|17|`SH`|S|`0100011`|`001`|—|`ADD`|`RS1`|`imm`|0|`rs1, rs2`|4|`Mem16[x[rs1] + imm_S] = x[rs2][15:0]` (trapped if `EA[0]=1`)|
|18|`SW`|S|`0100011`|`010`|—|`ADD`|`RS1`|`imm`|0|`rs1, rs2`|4|`Mem32[x[rs1] + imm_S] = x[rs2]` (trapped if `EA[1:0]!=0`)|
|19|`ADDI`|I|`0010011`|`000`|—|`ADD`|`RS1`|`imm`|1|`rd, rs1`|4|`x[rd] = x[rs1] + imm_I`|
|20|`SLTI`|I|`0010011`|`010`|—|`SLT`|`RS1`|`imm`|1|`rd, rs1`|4|`x[rd] = ($signed(x[rs1]) < $signed(imm_I)) ? 1 : 0`|
|21|`SLTIU`|I|`0010011`|`011`|—|`SLTU`|`RS1`|`imm`|1|`rd, rs1`|4|`x[rd] = (x[rs1] < imm_I) ? 1 : 0`|
|22|`XORI`|I|`0010011`|`100`|—|`XOR`|`RS1`|`imm`|1|`rd, rs1`|4|`x[rd] = x[rs1] ^ imm_I`|
|23|`ORI`|I|`0010011`|`110`|—|`OR`|`RS1`|`imm`|1|`rd, rs1`|4|`x[rd] = x[rs1] \| imm_I`|
|24|`ANDI`|I|`0010011`|`111`|—|`AND`|`RS1`|`imm`|1|`rd, rs1`|4|`x[rd] = x[rs1] & imm_I`|
|25|`SLLI`|I|`0010011`|`001`|`funct7 = 0000000`|`SLL`|`RS1`|`imm`|1|`rd, rs1`|4|`x[rd] = x[rs1] << imm[4:0]`|
|26|`SRLI`|I|`0010011`|`101`|`funct7 = 0000000`|`SRL`|`RS1`|`imm`|1|`rd, rs1`|4|`x[rd] = x[rs1] >> imm[4:0]`|
|27|`SRAI`|I|`0010011`|`101`|`funct7 = 0100000`|`SRA`|`RS1`|`imm`|1|`rd, rs1`|4|`x[rd] = $signed(x[rs1]) >>> imm[4:0]`|
|28|`ADD`|R|`0110011`|`000`|`funct7 = 0000000`|`ADD`|`RS1`|`RS2`|1|`rd, rs1, rs2`|4|`x[rd] = x[rs1] + x[rs2]`|
|29|`SUB`|R|`0110011`|`000`|`funct7 = 0100000`|`SUB`|`RS1`|`RS2`|1|`rd, rs1, rs2`|4|`x[rd] = x[rs1] - x[rs2]`|
|30|`SLL`|R|`0110011`|`001`|`funct7 = 0000000`|`SLL`|`RS1`|`RS2`|1|`rd, rs1, rs2`|4|`x[rd] = x[rs1] << x[rs2][4:0]`|
|31|`SLT`|R|`0110011`|`010`|`funct7 = 0000000`|`SLT`|`RS1`|`RS2`|1|`rd, rs1, rs2`|4|`x[rd] = ($signed(x[rs1]) < $signed(x[rs2])) ? 1 : 0`|
|32|`SLTU`|R|`0110011`|`011`|`funct7 = 0000000`|`SLTU`|`RS1`|`RS2`|1|`rd, rs1, rs2`|4|`x[rd] = (x[rs1] < x[rs2]) ? 1 : 0`|
|33|`XOR`|R|`0110011`|`100`|`funct7 = 0000000`|`XOR`|`RS1`|`RS2`|1|`rd, rs1, rs2`|4|`x[rd] = x[rs1] ^ x[rs2]`|
|34|`SRL`|R|`0110011`|`101`|`funct7 = 0000000`|`SRL`|`RS1`|`RS2`|1|`rd, rs1, rs2`|4|`x[rd] = x[rs1] >> x[rs2][4:0]`|
|35|`SRA`|R|`0110011`|`101`|`funct7 = 0100000`|`SRA`|`RS1`|`RS2`|1|`rd, rs1, rs2`|4|`x[rd] = $signed(x[rs1]) >>> x[rs2][4:0]`|
|36|`OR`|R|`0110011`|`110`|`funct7 = 0000000`|`OR`|`RS1`|`RS2`|1|`rd, rs1, rs2`|4|`x[rd] = x[rs1] \| x[rs2]`|
|37|`AND`|R|`0110011`|`111`|`funct7 = 0000000`|`AND`|`RS1`|`RS2`|1|`rd, rs1, rs2`|4|`x[rd] = x[rs1] & x[rs2]`|
|38|`FENCE`|I|`0001111`|`000`|—|`ADD`|`RS1`|`RS2`|0|None|3|Strictly in-order memory barrier (`PC = PC + 4`)|
|39|`ECALL`|I|`1110011`|`000`|`imm[11:0]=0x000` (`ir=0x00000073`)|—|—|—|0|None (`rd=rs1=0`)|2→HALT|Normal system halt (`halted = 1`, `trap = 0`)|
|40|`EBREAK`|I|`1110011`|`000`|`imm[11:0]=0x001` (`ir=0x00100073`)|—|—|—|0|None (`rd=rs1=0`)|2→HALT|Normal debug breakpoint halt (`halted = 1`, `trap = 0`)|

## 7. Microarchitecture, Architectural State & 6-State Control FSM

### 7.1 Architectural & Microarchitectural Registers

Within the RTL, `197` flip-flop bits are declared inside `elahi_rv32e_core` and `512` register-array bits are declared inside `elahi_rv32e_regfile` (`480` active bits for `x1`–`x15` plus `32` constant-zero bits for `x0`), yielding **`677` active architectural state bits** (`709` declared) that are synthesized to **`716` physical sequential cells** post-PnR:

  

|**Register Name**|**Width**|**Reset Value**|**Update Stage & Architectural Role**|
|---|---|---|---|
|`state`|3 bits|`S_FETCH` (`3'd0`)|The 6-state control FSM (`S_FETCH` through `S_HALT`) is encoded|
|`pc`|32 bits|`32'h0000_0000`|Byte-addressed Program Counter; reset vector is initialized at `0x0000_0000`|
|`ir`|32 bits|`32'h0000_0000`|Instruction Register in which `mem_rdata` is captured upon `S_FETCH` completion (`mem_ready == 1`)|
|`a_reg`|32 bits|`32'h0000_0000`|`rf_rdata1` (`x[rs1]`) is latched during `S_DECODE`|
|`b_reg`|32 bits|`32'h0000_0000`|`rf_rdata2` (`x[rs2]`) is latched during `S_DECODE` (used as ALU operand B, branch compare operand, and store data)|
|`alu_out_reg`|32 bits|`32'h0000_0000`|ALU output, load/store effective address, or `pc_plus4` link return address (`JAL`/`JALR`) is latched in `S_EXEC`|
|`mem_data_reg`|32 bits|`32'h0000_0000`|Raw 32-bit `mem_rdata` is latched during `S_MEM` for load instructions|
|`halted`|1 bit|`1'b0`|Sticky halt flag permanently asserted in `S_HALT`|
|`trap`|1 bit|`1'b0`|Sticky exception indicator (`1` on trap, `0` on `ECALL`/`EBREAK`)|
|`u_regfile.regs[0:15]`|16 × 32 bits|All `32'h0000_0000`|Architectural RV32E register bank in which `x0` is permanently forced to `0`|

### 7.2 6-State FSM Transition Graph

Plaintext

```
                       rst_n == 0 (Synchronous Reset)
                                     |
                                     v
                         +-----------------------+
          +------------->|   S_FETCH (3'd0)      |<-------------------+
          |              | mem_valid=1, addr=pc  |                    |
          |              +-----------+-----------+                    |
          |                          | mem_ready == 1                 |
          |                          | ir <= mem_rdata                |
          |                          v                                |
          |              +-----------------------+                    |
          |              |   S_DECODE (3'd1)     |                    |
          |              | a_reg <= rf_rdata1    |                    |
          |              | b_reg <= rf_rdata2    |                    |
          |              +-----+-----------+-----+                    |
          |                    |           |                          |
          |       sys_halt ||  |           | Valid Instruction        |
          |       illegal_op   |           v                          |
          |                    |  +--------+--------------+           |
          |                    |  |    S_EXEC (3'd2)      |           |
          |                    |  +--+-----+------+----+--+           |
          |                    |     |     |      |    |              |
          |   is_fence ||      |     |     |      |    +------------->+ (PC updated)
          |   Branch (aligned) |     |     |      |                   |
          |                    |     |     |      | Load / Store      |
          |     Misaligned PC  |     |     |      | (Aligned EA)      |
          |     or Misaligned  |<----+     |      v                   |
          |     Mem Access     |           |  +---+---------------+   |
          |                    |           |  |   S_MEM (3'd3)    |   |
          |                    |  ALU /    |  | mem_valid=1       |   |
          |                    |  JAL /    |  +--+-------------+--+   |
          |                    |  JALR     |     | Store       | Load |
          |                    | (Aligned) |     | mem_ready=1 | ready|
          |                    |           |     | pc <= pc+4  |      |
          |                    |           |     +-------------+----->+
          |                    |           |                   |
          |                    v           v                   v
          |        +-----------+----+  +---+-------------------+---+
          |        |  S_HALT (3'd5) |  |        S_WB (3'd4)        |
          |        | halted <= 1    |  | rf_we = reg_write         |
          |        | (sticky until  |  | if !(jal|jalr) pc <= pc+4 |
          |        |  rst_n == 0)   |  +-------------+-------------+
          |        +----------------+                |
          +------------------------------------------+
```

### 7.3 Cycles Per Instruction (CPI) Specification

Because `S_FETCH` and `S_MEM` are stalled until `mem_ready == 1`, exact execution latency is governed by external memory slave response latency $L_{\text{mem}}$ ($L_{\text{mem}} = 0$ for combinational zero-wait-state memory; $L_{\text{mem}} = 1$ for a synchronous 1-cycle registered slave such as `tb_elahi_rv32e_core.v`):

  

|**Instruction Class**|**State Sequence**|**Core States (Lmem=0L_{\text{mem}}=0Lmem​=0)**|**Cycles w/ Registered Slave (Lmem=1L_{\text{mem}}=1Lmem​=1)**|
|---|---|---|---|
|`FENCE`, Conditional Branches (`BEQ`–`BGEU`)|`FETCH → DECODE → EXEC`|`3`|`4`|
|R-Type ALU, I-Type ALU, `LUI`, `AUIPC`, `JAL`, `JALR`|`FETCH → DECODE → EXEC → WB`|`4`|`5`|
|Stores (`SB`, `SH`, `SW`)|`FETCH → DECODE → EXEC → MEM`|`4`|`6`|
|Loads (`LB`, `LH`, `LW`, `LBU`, `LHU`)|`FETCH → DECODE → EXEC → MEM → WB`|`5`|`7`|
|`ECALL`, `EBREAK`, Decode-Stage Illegal Trap|`FETCH → DECODE → HALT`|`2` (+ halt)|`3` (+ halt)|
|Execute-Stage Alignment Trap (`LOAD`/`STORE`/`BR`/`J`)|`FETCH → DECODE → EXEC → HALT`|`3` (+ halt)|`4` (+ halt)|

**`JALR rd == rs1` Hazard Immunity:** `x[rs1]` is captured into `a_reg` during `S_DECODE`, `pc` is updated with `jump_target = {alu_result[31:1], 1'b0}` while `pc_plus4` is captured into `alu_out_reg` during `S_EXEC`, and `alu_out_reg` is committed to `x[rd]` during `S_WB` while `pc <= pc_plus4` is suppressed via `if (!(is_jal || is_jalr))`. Consequently, self-overwriting calls such as `JALR x1, x1, 1` are executed without hazard.

  

## 8. Sub-Module RTL Specifications (`src/`)

### 8.1 Arithmetic Logic Unit (`elahi_rv32e_alu`)

- **Interface:** `a[31:0]`, `b[31:0]`, and `alu_op[3:0]` are accepted as inputs and `result[31:0]` is produced as a purely combinational output with `0` latches.
    
- **Shift Masking:** Only the lower 5 bits are utilized via `shamt = b[4:0]`.
    
- **Operation Map (`alu_op[3:0]`):** Operations are mapped as `0`=`ADD` (`a+b`), `1`=`SUB` (`a-b`), `2`=`SLL` (`a << shamt`), `3`=`SLT` (`$signed(a) < $signed(b)`), `4`=`SLTU` (`a < b`), `5`=`XOR` (`a ^ b`), `6`=`SRL` (`a >> shamt`), `7`=`SRA` (`$unsigned($signed(a) >>> shamt)`), `8`=`OR` (`a | b`), `9`=`AND` (`a & b`), and `default`=`32'd0`.
    

### 8.2 Immediate Generator (`elahi_rv32e_imm`)

- **Interface:** `instr[31:0]` is decoded purely combinationally from `instr[6:0]` to generate `imm[31:0]`.
    
- **Format Rules:**
    
    - **I-Type** (`OP_IMM`, `OP_LOAD`, `OP_JALR`): `{{20{instr[31]}}, instr[31:20]}` is produced.
        
    - **S-Type** (`OP_STORE`): `{{20{instr[31]}}, instr[31:25], instr[11:7]}` is produced.
        
    - **B-Type** (`OP_BRANCH`): `{{19{instr[31]}}, instr[31], instr[7], instr[30:25], instr[11:8], 1'b0}` is produced.
        
    - **U-Type** (`OP_LUI`, `OP_AUIPC`): `{instr[31:12], 12'd0}` is produced.
        
    - **J-Type** (`OP_JAL`): `{{11{instr[31]}}, instr[31], instr[19:12], instr[20], instr[30:21], 1'b0}` is produced.
        
    - **`default`:** `32'd0` is produced.
        

### 8.3 16 × 32-Bit Register File (`elahi_rv32e_regfile`)

- **Interface:** `clk`, `rst_n`, `we`, `raddr1[3:0]`, `raddr2[3:0]`, `waddr[3:0]`, and `wdata[31:0]` are received as inputs, and `rdata1[31:0]` and `rdata2[31:0]` are produced as outputs.
    
- **Reset & Zero Semantics:** All 16 entries `regs[0:15]` are cleared to `32'd0` by synchronous active-low reset (`!rst_n`). On normal cycles, `regs[0] <= 32'd0` is enforced unconditionally, writes are executed solely when `we && (waddr != 4'd0)`, and `32'd0` is multiplexed directly onto both combinational read ports whenever `raddr == 4'd0`.
    

### 8.4 RV32E Control Decoder (`elahi_rv32e_ctrl`)

- **Interface:** `opcode[6:0]`, `funct3[2:0]`, `funct7[6:0]`, `is_sys_halt`, `rd_hi`, `rs1_hi`, and `rs2_hi` are decoded to generate `alu_op[3:0]`, `alu_src_a[1:0]`, `alu_src_b`, `is_load`, `is_store`, `is_branch`, `is_jal`, `is_jalr`, `is_fence`, `reg_write`, `sys_halt`, and `illegal_op`.
    
- **Fail-Safe Gating:** Safe defaults are assigned to all 12 outputs and 3 internal operand-usage flags (`uses_rd`, `uses_rs1`, `uses_rs2`) prior to `case (opcode)`, whereby inferred latches are eliminated. Subsequent to opcode decoding, `illegal_op` is asserted by `(uses_rd && rd_hi) || (uses_rs1 && rs1_hi) || (uses_rs2 && rs2_hi)`, and all side-effect signals (`is_load`, `is_store`, `is_branch`, `is_jal`, `is_jalr`, `is_fence`, `reg_write`, `sys_halt`) are unconditionally zeroed by `if (illegal_op)`.
    

## 9. Memory Addressing, Little-Endian Sub-Word Alignment & Exception Model

### 9.1 Little-Endian Store Lane Formatting (`SB`, `SH`, `SW`)

During `S_MEM` for store instructions, `{alu_out_reg[31:2], 2'b00}` is driven onto `mem_addr`, while `mem_wstrb` and lane replication are controlled by `mem_byte_off = alu_out_reg[1:0]`:

  

|**Instruction**|**funct3[1:0]**|**mem_byte_off[1:0]**|**mem_wstrb[3:0]**|**mem_wdata[31:0]**|**Alignment Constraint**|
|---|---|---|---|---|---|
|`SB`|`2'b00`|`2'b00`|`4'b0001`|`{4{b_reg[7:0]}}`|Unrestricted|
|`SB`|`2'b00`|`2'b01`|`4'b0010`|`{4{b_reg[7:0]}}`|Unrestricted|
|`SB`|`2'b00`|`2'b10`|`4'b0100`|`{4{b_reg[7:0]}}`|Unrestricted|
|`SB`|`2'b00`|`2'b11`|`4'b1000`|`{4{b_reg[7:0]}}`|Unrestricted|
|`SH`|`2'b01`|`2'b00`|`4'b0011`|`{2{b_reg[15:0]}}`|`EA[0] == 0` (`EA[0]==1` is trapped)|
|`SH`|`2'b01`|`2'b10`|`4'b1100`|`{2{b_reg[15:0]}}`|`EA[0] == 0` (`EA[0]==1` is trapped)|
|`SW`|`2'b10`|`2'b00`|`4'b1111`|`b_reg[31:0]`|`EA[1:0] == 2'b00` (`!=0` is trapped)|

### 9.2 Little-Endian Load Extraction (`LB`, `LH`, `LW`, `LBU`, `LHU`)

During `S_WB`, the byte lane from `mem_data_reg` is selected into `load_byte` via `mem_byte_off[1:0]`, and `mem_data_reg[31:16]` (`mem_byte_off[1]==1`) or `mem_data_reg[15:0]` (`0`) is selected into `load_half`:

  

- `LB` (`3'b000`): `{{24{load_byte[7]}}, load_byte}` is formed.
    
- `LH` (`3'b001`): `{{16{load_half[15]}}, load_half}` is formed.
    
- `LW` (`3'b010`): `mem_data_reg[31:0]` is forwarded directly.
    
- `LBU` (`3'b100`): `{24'd0, load_byte}` is formed.
    
- `LHU` (`3'b101`): `{16'd0, load_half}` is formed.
    

### 9.3 Precise Exception & Halt Specification

Every exceptional condition is trapped **prior** to any architectural register write or external bus transaction:

  

|**Event Category**|**Detection Stage**|**Exact Hardware Condition**|**Resulting State**|
|---|---|---|---|
|Normal System Halt|`S_DECODE`|`ir == 32'h0000_0073` (`ECALL`) or `32'h0010_0073` (`EBREAK`)|`halted = 1`, `trap = 0`|
|Illegal Opcode / Sub-Field|`S_DECODE`|Unassigned opcode, invalid `funct3`/`funct7`, or unsupported `OP_SYSTEM`|`halted = 1`, `trap = 1`|
|Strict RV32E Upper Register|`S_DECODE`|`(uses_rd && ir[11]) \| (uses_rs1 && ir[19]) \| (uses_rs2 && ir[24])`|`halted = 1`, `trap = 1`|
|Misaligned Data Memory Access|`S_EXEC`|`(funct3[1:0]==2'b01 && alu_result[0]) \| (funct3[1:0]==2'b10 && alu_result[1:0]!=2'b00)`|`halted = 1`, `trap = 1`|
|Misaligned Taken Branch Target|`S_EXEC`|`is_branch && branch_taken && (alu_result[1:0] != 2'b00)` _(untaken misaligned branches are not trapped per RISC-V spec)_|`halted = 1`, `trap = 1`|
|Misaligned Jump Target|`S_EXEC`|`(is_jal \| is_jalr) && (jump_target[1:0] != 2'b00)` _(evaluated after bit 0 is cleared by `JALR`)_|`halted = 1`, `trap = 1`|
|Defensive FSM Default|Any Cycle|Unreachable `state` encoding (`3'd6`, `3'd7`)|`halted = 1`, `trap = 1`|

## 10. Synthesis, Floorplanning, CTS & Timing Constraint Architecture

### 10.1 LibreLane Configuration Parameters (`config.json`)

|**Parameter Key**|**Configured Value**|**Engineering Rationale**|
|---|---|---|
|`DESIGN_NAME`|`"elahi_rv32e_core"`|Top-level macro identifier applied consistently across RTL, GDS, LEF, LIB, SDF, and SPEF|
|`CLOCK_PORT` / `CLOCK_PERIOD`|`"clk"` / `20.0` ns|Synchronous operation at `50.0 MHz` is targeted|
|`FP_CORE_UTIL`|`35` (%)|Substantial whitespace is reserved for post-CTS buffering and routability (final utilization `47.229%`)|
|`ERROR_ON_LINTER_WARNINGS`|`true`|Synthesis is halted automatically if any Verilator warning is emitted|
|`RSZ_CORNERS` & `CTS_CORNERS`|`nom_tt_025C_1v80`, `max_ss_100C_1v60`, `min_ff_n40C_1v95`|Simultaneous typical, slow-hot-low-voltage, and fast-cold-high-voltage optimization is driven|
|`CTS_ROOT_BUFFER`|`sky130_fd_sc_hd__clkbuf_8`|High-drive root clock buffer is assigned to ensure sharp clock transitions|
|`CTS_CLK_BUFFERS`|`clkbuf_8`, `clkbuf_4`|Clock tree synthesis is restricted to strong buffers so that SS-corner clock slew degradation is prevented|
|`CTS_SINK_CLUSTERING_SIZE` / `MAX_DIAMETER`|`6` sinks / `50 µm`|Leaf clock capacitance and local clock skew are bounded|
|`CTS_DISTANCE_BETWEEN_BUFFERS`|`80 µm`|Unbuffered clock trunk wire length is capped|
|`DESIGN_REPAIR_MAX_WIRE_LENGTH` / `GRT_...`|`90 µm` / `90 µm`|Long signal nets are split so that SS-corner slew/cap failures are prevented|
|`DESIGN_REPAIR_MAX_SLEW_PCT` / `GRT_...`|`52`% / `52`%|Transition margin is tightened well inside library limits pre- and post-GRT|
|`DESIGN_REPAIR_MAX_CAP_PCT` / `GRT_...`|`45`% / `45`%|Fanout load margin is tightened pre- and post-GRT|
|`RUN_POST_GRT_DESIGN_REPAIR` / `RESIZER_TIMING`|`true` / `true`|Parasitic-aware electrical repair and setup/hold closure are executed after global routing|
|`PL_RESIZER_SETUP_BUFFER_REMOVAL` / `GRT_...`|`false` / `false`|Deletion of electrical slew/cap repair buffers by the setup optimizer is prevented|
|`PL_RESIZER_SETUP_SLACK_MARGIN` / `GRT_...`|`0.25` ns / `0.25` ns|A `250 ps` positive setup margin is enforced during optimization|
|`PNR_SDC_FILE` / `SIGNOFF_SDC_FILE`|`constraints/elahi_rv32e_pnr.sdc` / `constraints/elahi_rv32e_signoff.sdc`|Explicit, version-controlled timing constraints are specified|

### 10.2 Excluded Standard Cells (`EXTRA_EXCLUDED_CELLS` — Exact 67-Cell Breakdown)

In order that slow-corner (`max_ss_100C_1v60`) transition-time and capacitance failures be eliminated, **`67` cells** from `sky130_fd_sc_hd` are excluded (`11 + 11 + 31 + 14 = 67`):

  

- **Weak / Minimum-Drive Gates, Buffers & Muxes (`11`):** `a2111oi_0`, `a21boi_0`, `and2_0`, `buf_1`, `clkbuf_1`, `einvn_0`, `mux2_1`, `mux2i_1`, `o21ai_0`, `o311ai_0`, `or2_0`
    
- **High-Stack 3/4-Input NAND & NOR Cells (`11`):** `nand3_1`, `nand3b_1`, `nand4_1`, `nand4b_1`, `nand4bb_1`, `nor3_1`, `nor3b_1`, `nor4_1`, `nor4_2`, `nor4b_1`, `nor4bb_1`
    
- **Weak-Drive (`_1`) Complex AOI & OAI Cells (`31`):** `a2111oi_1`, `a211o_1`, `a211oi_1`, `a21boi_1`, `a21oi_1`, `a221o_1`, `a221oi_1`, `a22o_1`, `a22oi_1`, `a2bb2oi_1`, `a311o_1`, `a311oi_1`, `a31oi_1`, `a32o_1`, `a32oi_1`, `a41oi_1`, `o2111ai_1`, `o211a_1`, `o211ai_1`, `o21ai_1`, `o21bai_1`, `o221a_1`, `o221ai_1`, `o22ai_1`, `o2bb2ai_1`, `o311a_1`, `o311ai_1`, `o31ai_1`, `o32a_1`, `o32ai_1`, `o41ai_1`
    
- **Clock & Metal Delay Cells (`14`):** `clkdlybuf4s15_1`, `clkdlybuf4s15_2`, `clkdlybuf4s18_1`, `clkdlybuf4s18_2`, `clkdlybuf4s25_1`, `clkdlybuf4s25_2`, `clkdlybuf4s50_1`, `clkdlybuf4s50_2`, `dlygate4sd1_1`, `dlygate4sd2_1`, `dlygate4sd3_1`, `dlymetal6s2s_1`, `dlymetal6s4s_1`, `dlymetal6s6s_1`
    

### 10.3 Timing Constraint Architecture (`elahi_rv32e_pnr.sdc` & `elahi_rv32e_signoff.sdc`)

In both explicit SDC files, `clk` is constrained at `20.0 ns` (`50.0 MHz`) with `set_propagated_clock` enabled post-CTS, symmetric `set_input_delay` and `set_output_delay` values are applied (including synchronous `rst_n` timing closure), explicit `set_driving_cell` models are assigned to `clk` and all signal inputs, capacitive `set_load` values are applied to all outputs, and `set_max_fanout`, `set_max_transition`, `set_max_capacitance`, `set_clock_uncertainty`, `set_clock_transition`, and symmetric early/late OCV `set_timing_derate` directives are enforced.

  

## 11. Physical Implementation & PPA Signoff Specification (`sky130A`, 50 MHz)

All figures presented in this section are extracted directly from `runs/sky130a_50mhz/final/metrics.json` and `docs/reports/ppa_signoff_report.md`.

  

### 11.1 Die Geometry, Floorplan & Placement Metrics

|**Physical Parameter**|**Verified Value**|**Details**|
|---|---|---|
|**Die Bounding Box (`llx lly urx ury`)**|`0.0 0.0 383.74 394.46 µm`|Aspect ratio `1 : 1.028` (near-square macro)|
|**Core Bounding Box (`llx lly urx ury`)**|`5.52 10.88 378.12 383.52 µm`|`5.52–5.62 µm` X margin / `10.88–10.94 µm` Y margin|
|**Total Die Area**|`151,370 µm²` (`0.1514 mm²`)|Perimeter I/O pin ring is included|
|**Total Core Area**|`138,846 µm²` (`0.1388 mm²`)|`137` `unithd` rows, `110,970` standard-cell placement sites|
|**Active Standard-Cell Area**|`65,575.4 µm²`|Fill/decap cells are excluded|
|**Final Core / Stdcell Utilization**|`47.229%` (`0.47229`)|Routing headroom is preserved (`< 50%`)|
|**Global Placement (`gpl`)**|`1,162` iterations (`768` routability)|Final congestion `1.00553`; routability inflation `13.1369%`|
|**Detailed Placement (`dpl`)**|`negotiation` legalizer (`0.0493 s`)|`0` moves / `0` displacement recorded on final legalization check|
|**Hard Macros / Pad Cells / Cover**|`0` / `0` / `0`|Pure standard-cell hard macro|

### 11.2 Complete Standard-Cell Instance & Area Breakdown

|**Cell Class**|**Instance Count**|**Silicon Area (µm²)**|**% of Active Stdcell Area**|**% of Total Core Area**|
|---|---|---|---|---|
|**Multi-Input Combinational Cells**|`3,290`|`26,524.200`|`40.45%`|`19.10%`|
|**Sequential / Flip-Flop Cells**|`716`|`19,175.900`|`29.24%`|`13.81%`|
|**Timing Repair Buffers**|`2,056`|`11,284.600`|`17.21%`|`8.13%`|
|**General Buffers**|`582`|`3,060.440`|`4.67%`|`2.20%`|
|**Clock Buffers (CTS)**|`235`|`2,777.660`|`4.24%`|`2.00%`|
|**Well-Tap Cells**|`1,946`|`2,434.840`|`3.71%`|`1.75%`|
|**Signal Inverters**|`45`|`168.912`|`0.26%`|`0.12%`|
|**Clock Inverters (CTS)**|`9`|`143.888`|`0.22%`|`0.10%`|
|**Antenna Diode Cells**|`2`|`5.005`|`0.01%`|`< 0.01%`|
|**Subtotal — Active Standard Cells**|**`8,881`**|**`65,575.445`**|**`100.00%`**|**`47.23%`**|
|**Fill / Decap Cells**|`10,220`|`73,270.300`|—|`52.77%`|
|**Total Physical Instances**|**`19,101`**|**`138,845.745`** (`138,846`)|—|**`100.00%`**|

### 11.3 Interconnect, Routing & Antenna Signoff Metrics

|**Interconnect Metric**|**Verified Value**|
|---|---|
|**Total Nets (`design__nets`)**|`6,884` (`6,882` routed signal nets + `2` special PDN nets `VPWR`/`VGND`)|
|**Final Detailed Routed Wirelength**|`265,711 µm` (`0.2657 m`)|
|**Maximum Single-Net Wirelength**|`347.645 µm`|
|**Total Routed Vias**|`48,297` (`48,297` single-cut, `0` multi-cut)|
|**Detailed Route DRC Convergence**|`28` (iter 0) → `9` (iter 1) → `2` (iter 2) → `0` (iter 3) → `21` (iter 4) → `0` (iter 5) → **`0` final**|
|**Disconnected / Floating Pins & Nets**|`0` disconnected pins, `0` critical disconnected pins, `0` floating nets, `0` floating pins|
|**Antenna Violations (Nets / Pins)**|`0` violating nets / `0` violating pins (`2` antenna diode cells inserted)|

### 11.4 Exhaustive 9-Corner Multi-PVT Static Timing Analysis (OpenSTA)

Post-route parasitic SPEF extractions (`min`, `nom`, `max` RC corners) are crossed with all three foundry PVT corners (`ss_100C_1v60`, `tt_025C_1v80`, `ff_n40C_1v95`), whereby **9 signoff corners** are formed. Positive setup slack, positive hold slack, `0` WNS/TNS, and `0` electrical DRV violations are achieved across every corner:

  

|**Signoff Corner (RC × PVT)**|**Setup WS (ns)**|**Setup R2R WS (ns)**|**Hold WS (ns)**|**Hold R2R WS (ns)**|**Worst Setup Skew (ns)**|**Worst Hold Skew (ns)**|**Setup / Hold Vio**|**Slew / Cap / Fanout Vio**|
|---|---|---|---|---|---|---|---|---|
|**`max_ss_100C_1v60`** _(Setup Worst)_|**`+2.146`**|`+2.146`|`+0.850`|`+0.850`|`+0.490`|`-0.670`|`0 / 0`|`0 / 0 / 0`|
|**`nom_ss_100C_1v60`**|`+2.538`|`+2.538`|`+0.840`|`+0.840`|`+0.480`|`-0.654`|`0 / 0`|`0 / 0 / 0`|
|**`min_ss_100C_1v60`**|`+2.854`|`+2.854`|`+0.832`|`+0.832`|`+0.468`|`-0.641`|`0 / 0`|`0 / 0 / 0`|
|**`max_tt_025C_1v80`**|`+10.512`|`+10.512`|`+0.319`|`+0.319`|`+0.387`|`-0.489`|`0 / 0`|`0 / 0 / 0`|
|**`nom_tt_025C_1v80`** _(Nominal)_|**`+10.728`**|`+10.728`|`+0.314`|`+0.314`|`+0.382`|`-0.479`|`0 / 0`|`0 / 0 / 0`|
|**`min_tt_025C_1v80`**|`+10.910`|`+10.910`|`+0.309`|`+0.309`|`+0.374`|`-0.471`|`0 / 0`|`0 / 0 / 0`|
|**`max_ff_n40C_1v95`**|`+12.639`|`+13.870`|`+0.125`|`+0.125`|`+0.345`|`-0.415`|`0 / 0`|`0 / 0 / 0`|
|**`nom_ff_n40C_1v95`**|`+12.736`|`+14.013`|`+0.121`|`+0.121`|`+0.341`|`-0.407`|`0 / 0`|`0 / 0 / 0`|
|**`min_ff_n40C_1v95`** _(Hold Worst)_|`+12.809`|`+14.130`|**`+0.117`**|`+0.117`|`+0.335`|`-0.400`|`0 / 0`|`0 / 0 / 0`|

- **Analytical Maximum Frequency ($F_{\max}$):** Because `timing__setup__ws == timing__setup_r2r__ws` is observed in both `max_ss_100C_1v60` and `nom_tt_025C_1v80` (by which an internal register-to-register critical path is confirmed), the true internal frequency ceiling is determined as follows:
    
    - Worst-case signoff corner (`max_ss_100C_1v60`, `100 °C`, `1.60 V`): $T_{\min} = 20.0 - 2.14605 = 17.854\text{ ns} \implies F_{\max} \approx \mathbf{56.01\text{ MHz}}$ (`+12.0%` frequency margin over `50 MHz`).
        
    - Nominal typical corner (`nom_tt_025C_1v80`, `25 °C`, `1.80 V`): $T_{\min} = 20.0 - 10.72756 = 9.272\text{ ns} \implies F_{\max} \approx \mathbf{107.85\text{ MHz}}$.
        
- **Unannotated Net Verification:** `timing__unannotated_net_filtered__count = 0` is verified across all 9 corners (`118` raw unannotated nets correspond to non-timing power/tie/tap structures that are filtered by OpenSTA).
    

### 11.5 Power Dissipation & Static IR-Drop Integrity

|**Power / PDN Parameter**|**Nominal TT (nom_tt_025C_1v80)**|**Worst-Corner (metrics.json)**|**Share / Supply Margin**|
|---|---|---|---|
|**Internal Power**|`2.940539 mW`|`3.377853 mW`|`71.29%` (TT) / `69.49%` (Worst)|
|**Switching Power**|`1.184099 mW`|`1.483248 mW`|`28.71%` (TT) / `30.51%` (Worst)|
|**Leakage Power**|`51.61 nW` (`5.161e-8 W`)|`101.56 nW` (`1.016e-7 W`)|`< 0.0021%` of total power|
|**Total Power (`50 MHz`)**|**`4.124690 mW`**|**`4.861203 mW`**|**`82.5 µW/MHz`** (Nominal TT)|
|**`VPWR` Average / Worst IR Drop**|`65.49 µV` / `276.08 µV`|—|Worst node `1.79972 V` (`0.0153%` drop)|
|**`VGND` Average / Worst Bounce**|`65.01 µV` / `265.28 µV`|—|Worst node `0.000265 V` (`0.0147%` of `1.80 V`)|
|**PDN Violations (`VPWR` / `VGND`)**|`0` / `0`|`0`|Zero open straps or grid violations|

### 11.6 Complete 13-Gate Physical & Electrical Signoff Scorecard

|**Gate #**|**Signoff Verification Gate**|**Tool / Engine**|**Verified Result**|**Verdict**|
|---|---|---|---|---|
|1|RTL Lint (`-Wall`)|Verilator `5.054`|`0` errors / `0` warnings / `0` timing constructs|**PASS**|
|2|Synthesis & Latch Audit|Yosys `0.71`|`0` errors / `0` unmapped / `0` inferred latches|**PASS**|
|3|Power Distribution Network (PDN)|OpenROAD PDN|`0` `VPWR` / `0` `VGND` violations|**PASS**|
|4|Detailed Routing DRC|OpenROAD TritonRoute|`0` routing DRC errors|**PASS**|
|5|Process Antenna Check|OpenROAD Antenna|`0` violating nets / `0` violating pins|**PASS**|
|6|9-Corner Setup Timing (`50 MHz`)|OpenSTA|`0` violations (worst `+2.146 ns`)|**PASS**|
|7|9-Corner Hold Timing|OpenSTA|`0` violations (worst `+0.117 ns`)|**PASS**|
|8|9-Corner Electrical DRV|OpenSTA|`0` max-slew / `0` max-cap / `0` max-fanout|**PASS**|
|9|Foundry DRC (Magic)|Magic `8.3.706`|`0` DRC errors / `0` illegal overlaps|**PASS**|
|10|Foundry DRC (KLayout)|KLayout `0.30.14`|`0` DRC errors|**PASS**|
|11|Dual-GDS Geometry Equivalence (XOR)|KLayout XOR|`0` geometric differences (Magic vs. KLayout GDS)|**PASS**|
|12|Layout-Versus-Schematic (LVS)|Netgen `1.5.332`|`0` errors (`0` device/net/property/pin mismatches)|**PASS**|
|13|Flow Completion & Post-Layout GLS|LibreLane `v3.1.0.dev6` + Icarus `14.0`|`0` flow errors; `12 / 12` GLS exact cycle parity|**PASS**|

## 12. Pre-Silicon RTL & Post-Layout Gate-Level Verification Specification (12 / 12 Suites)

### 12.1 Self-Checking Verification Infrastructure (`test/`)

- **Two-Pass RV32E Assembler (`test/gen_rv32e_tests.py`):** Ten binary `.hex` memory images (`256 × 32-bit` = `1,024` bytes; code `0x000`–`0x1FC`, data `0x200`–`0x3FC`) are compiled, by which all 40 instructions, boundary operands, subroutines, and all 5 exception categories are exercised. Expected checksum words for non-trapping suites are stored at data address `0x200` (`mem[128]`).
    
- **RTL Testbench (`test/tb_elahi_rv32e_core.v`):** `clk` is driven at `50 MHz` (`#10` half-period), VCD capture (`+VCDFILE`) is supported, random memory stalls are injected by an **8-bit Fibonacci LFSR** (`lfsr <= {lfsr[6:0], lfsr[7] ^ lfsr[5] ^ lfsr[4] ^ lfsr[3]}`, seed `8'hA5`) through which **`1–8` extra wait-state cycles** per transaction are added relative to `waitstates == 0`, mid-execution synchronous reset injection after `40` cycles (`+MIDRESET=1`) is supported, a `6,000`-cycle timeout watchdog is enforced, and all six bus protocol invariants are continuously verified.
    
- **Post-Layout Gate-Level Testbench (`test/tb_elahi_rv32e_core_gls.v`):** The frozen post-PnR standard-cell gate netlist (`runs/sky130a_50mhz/final/nl/elahi_rv32e_core.nl.v`, `40,121` lines) is instantiated with SkyWater `sky130A` `primitives.v` and `sky130_fd_sc_hd.v` (`-DFUNCTIONAL -DUNIT_DELAY="#1"`) strictly through external macro pins (with zero hierarchical RTL references), whereby **100% cycle-exact parity** with RTL across all 12 suites is demonstrated.
    

### 12.2 Complete 12-Suite RTL & Post-Layout GLS Matrix

|**Suite**|**Machine-Code Image (.hex)**|**Functional & Adversarial Coverage**|**Bus Wait States**|**Expected**|**Observed RTL & GLS**|**Exact Cycles (RTL = GLS)**|**Verdict**|
|---|---|---|---|---|---|---|---|
|**1**|`test_01_alu_imm.hex`|All 9 I-type ALU ops, `shamt >= 16` & `shamt = 31` (`ir[24]=1`), `LUI`, `AUIPC`, `x0` immutability, `FENCE`, `ECALL` normal halt|`0`|`0x1264606d`|`0x1264606d`|`154`|**PASS**|
|**2**|`test_02_alu_reg_branch.hex`|All 10 R-type ALU ops, all 6 branches (taken & untaken), signed extremes (`0x80000000` vs. `0x7FFFFFFF`), untaken misaligned `+2` branch (no trap), `EBREAK`|`0`|`0x00000149`|`0x00000149`|`239`|**PASS**|
|**3**|`test_03_mem_fib.hex`|12-term Fibonacci array `SW` generation + backward-loop `LW` summation|`0`|`0x000000e8`|`0x000000e8`|`915`|**PASS**|
|**4**|`test_04_subroutine_gcd.hex`|`JAL`/`JALR` subroutines computing `GCD(1071, 462) + 10`, `JALR` with `rd == rs1`, odd-target LSB masking (`imm = 1`)|`0`|`0x0000001f`|`0x0000001f`|`262`|**PASS**|
|**5**|`test_05_subword_mem.hex`|Full sub-word memory coverage: `SB` (4 lanes), `SH` (2 lanes), `LB`/`LBU`/`LH`/`LHU`, negative offsets, `FENCE`|`0`|`0xbca50087`|`0xbca50087`|`258`|**PASS**|
|**6**|`test_03_mem_fib.hex`|Fibonacci array under adversarial Fibonacci-LFSR random wait-state bus stalls (`1–8` extra cycles/transfer)|Random (LFSR)|`0x000000e8`|`0x000000e8`|`1892`|**PASS**|
|**7**|`test_03_mem_fib.hex`|Fibonacci array with mid-run synchronous `rst_n` assertion at cycle `40` and deterministic restart|`0` (+ Mid-Reset)|`0x000000e8`|`0x000000e8`|`915`|**PASS**|
|**8**|`test_08_trap_illegal_op.hex`|Illegal opcode (`0xFFFFFFFF`) exception trap|`0`|`trap = 1`|`trap = 1`|`9`|**PASS**|
|**9**|`test_09_trap_rv32e_rd.hex`|Strict RV32E illegal `rd >= 16` (`ADDI x17, x0, 5`) trap|`0`|`trap = 1`|`trap = 1`|`9`|**PASS**|
|**10**|`test_10_trap_rv32e_rs2.hex`|Strict RV32E illegal `rs2 >= 16` (`ADD x2, x1, x20`) trap|`0`|`trap = 1`|`trap = 1`|`9`|**PASS**|
|**11**|`test_11_trap_misaligned_mem.hex`|Misaligned `LW` effective address (`0x202`) exception trap|`0`|`trap = 1`|`trap = 1`|`10`|**PASS**|
|**12**|`test_12_trap_misaligned_pc.hex`|Misaligned `JALR` jump target (`0x00000002`) exception trap|`0`|`trap = 1`|`trap = 1`|`10`|**PASS**|

## 13. Hardened Silicon Macro Deliverables & SoC Integration Guide

### 13.1 Complete Physical Handoff Manifest (`runs/sky130a_50mhz/final/`)

|**Directory**|**Deliverable File(s)**|**Disk Size**|**Downstream Engineering Role**|
|---|---|---|---|
|`final/gds/`|`elahi_rv32e_core.gds`|`12 MB`|Primary signoff foundry tapeout GDSII (`0` Magic DRC, `0` KLayout DRC)|
|`final/klayout_gds/`|`elahi_rv32e_core.klayout.gds`|`6.1 MB`|KLayout streamout GDSII (`0` XOR diffs vs. Magic GDS; suited for 3D web viewers)|
|`final/mag_gds/`|`elahi_rv32e_core.magic.gds`|`12 MB`|Magic streamout GDSII|
|`final/mag/`|`elahi_rv32e_core.mag`|`13 MB`|Native Magic physical layout database|
|`final/lef/`|`elahi_rv32e_core.lef`|`27 KB`|Abstract macro LEF (`383.74 × 394.46 µm`, `109` pins) for top-level SoC PnR|
|`final/def/`|`elahi_rv32e_core.def`|`6.3 MB`|Placed-and-routed Design Exchange Format|
|`final/odb/`|`elahi_rv32e_core.odb`|`15 MB`|OpenROAD binary layout database for GUI inspection and ECOs|
|`final/nl/`|`elahi_rv32e_core.nl.v`|`1.3 MB`|Post-PnR standard-cell gate netlist (`40,121` lines) for GLS|
|`final/pnl/`|`elahi_rv32e_core.pnl.v`|`2.4 MB`|Power-aware post-PnR netlist (explicit `VPWR`/`VGND`) for LVS & SoC integration|
|`final/spice/`|`elahi_rv32e_core.spice`|`1.3 MB`|Magic-extracted layout SPICE netlist for Netgen LVS|
|`final/vh/`|`elahi_rv32e_core.vh`|`342 B`|Verilog blackbox header stub for hierarchical SoC instantiation|
|`final/sdc/`|`elahi_rv32e_core.sdc`|`19 KB`|Post-PnR signoff timing constraints|
|`final/lib/`|9 PVT/RC corner directories|9 corners|Characterized Liberty `.lib` timing models for parent-SoC STA|
|`final/sdf/`|9 PVT/RC corner directories|9 corners|Standard Delay Format `.sdf` files for back-annotated timing GLS|
|`final/spef/`|3 RC corner directories (`min`/`nom`/`max`)|3 corners|OpenRCX parasitic RC extraction files|
|`final/json_h/`|`elahi_rv32e_core.h.json`|`611 KB`|Yosys hierarchical JSON netlist|
|`final/render/`|`elahi_rv32e_core.png`|`156 KB`|Automated KLayout die render (archived in `docs/images/elahi_rv32e_core_gds.png`)|
|`final/`|`metrics.json`, `metrics.csv`|`20 KB` / `17 KB`|Complete machine-readable signoff metrics|

### 13.2 Parent-SoC Integration Checklist

1. **Clock & Synchronous Reset:** `clk` is to be driven at `<= 50 MHz` (`<= 56 MHz` worst-case SS ceiling). `rst_n = 1'b0` is to be asserted for at least 4 rising `clk` edges and deasserted synchronously through a 2-FF reset synchronizer.
    
2. **Memory & Peripheral Bus:** Word addresses are to be decoded from `mem_addr[31:2]`, byte-lane writes are to be gated with `mem_valid && mem_we && mem_wstrb[i]`, `mem_ready` is to be asserted for a single cycle per accepted transfer (or tied combinationally to `1` for zero-wait ROM/SRAM), and boot code is to be placed at byte address `32'h0000_0000`.
    
3. **Status Supervision:** `{halted, trap}` is to be monitored (`2'b10` = normal `ECALL`/`EBREAK` halt; `2'b11` = architectural exception requiring external reset recovery).
    
4. **Physical & Timing Views:** `elahi_rv32e_core.lef`, `elahi_rv32e_core.pnl.v`, and corner `.lib` files are to be referenced inside the parent SoC, with `VPWR` (`1.80 V`) and `VGND` (`0.00 V`) tied to the top-level PDN grid.
    

## 14. Critical Engineering Assessment: Positive Sides (Strengths) vs. Negative Sides (Limitations, Trade-Offs & Flaws)

In a rigorous silicon specification, not only the criteria passed at signoff, but also every architectural compromise, PPA trade-off, RTL quirk, and verification gap present in the frozen design are documented.

  

### 14.1 Positive Sides (Verified Engineering Strengths)

- **Complete, Strict 40/40 `RV32E` Compliance:** Rather than a partial subset being implemented, all 40 base instructions are covered by the core, strict `x16`–`x31` register trapping is enforced without false-trapping `shamt >= 16`, all little-endian sub-word load/store lanes are handled, `JALR` bit 0 is masked, `JALR rd == rs1` is resolved without hazard, and the RISC-V rule stipulating that untaken misaligned branches are not trapped is upheld.
    
- **Zero-Violation `13 / 13` Physical & Multi-Corner Signoff:** Zero setup, hold, max-slew, max-cap, max-fanout, Magic DRC, KLayout DRC, KLayout XOR, Netgen LVS, antenna, PDN, and lint violations are simultaneously achieved across all 9 RC × PVT corners (`min/nom/max × ss/tt/ff`), demonstrating industrial-grade closure rigor.
    
- **Substantial Frequency & Electrical Margins at `50 MHz`:** Ample silicon headroom is provided by worst-case slow-corner setup slack (`+2.146 ns`, $F_{\max} \approx 56.01\text{ MHz}$) and nominal slack (`+10.728 ns`, $F_{\max} \approx 107.85\text{ MHz}$), while fast-cold-high-voltage silicon is accommodated by worst-case hold slack (`+0.117 ns`).
    
- **Strong Power Grid Integrity & Low Leakage:** Worst-case static IR drop is limited to `276.08 µV` (`0.0153%` of `1.80 V` on `VPWR`) and `265.28 µV` on `VGND`, alongside `4.125 mW` nominal power (`82.5 µW/MHz`) and `51.61 nW` static leakage.
    
- **Cycle-Exact Post-Layout GLS Parity (`12 / 12`):** High confidence that zero functional regressions were introduced by synthesis or PnR is established by the execution of the actual `40,121`-line routed standard-cell netlist across 12 adversarial programs—including LFSR random wait-state bus stalls, mid-run reset recovery, and all 5 trap paths—with exact cycle parity and active bus assertions.
    
- **Portable, Reproducible Engineering Hygiene:** Pure Verilog-2001 with `` `default_nettype none ``, `0` inferred latches, `0` Verilator `-Wall` warnings, deterministic synchronous reset across all registers (whereby `X`-propagation in GLS is prevented), explicit version-controlled SDC files, and single-command containerized reproducibility are maintained.
    

### 14.2 Negative Sides (Limitations, Architectural Trade-Offs & Design Flaws)

1. **Low Instruction Throughput (Non-Pipelined Multi-Cycle Bottleneck):** Because no pipeline is implemented in `elahi_rv32e_core` and a single shared memory port (Princeton architecture) is employed, `3–5` core states (`4–7` cycles with a registered 1-cycle memory slave) are required per instruction. Throughput is thereby capped at approximately `0.15–0.25 IPC` (`~7.5–12.5 MIPS` at `50 MHz`), rendering the core unsuitable for compute-intensive workloads in which `3×–4×` higher performance would be delivered by a 3- or 5-stage pipelined Harvard core.
    
2. **Absence of Privilege Architecture, CSRs, Interrupts, or Software-Recoverable Traps:** `Zicsr`, Machine-mode CSRs (`mstatus`, `mtvec`, `mepc`, `mcause`), external/timer/software interrupts, and `MRET` are absent from the core. The CPU is locked in `S_HALT` by any trap or `ECALL`/`EBREAK` until an external hardware reset (`rst_n = 0`) is asserted, and no trap-cause code or faulting-PC output pins are exposed to diagnose _which_ exception occurred in silicon.
    
3. **Absence of Hardware Extensions (`M`, `C`, or `A`):** Without the `M` (multiply/divide) extension, slow software emulation must be relied upon for arithmetic-intensive code; without the `C` (16-bit compressed instructions) extension, a larger program memory footprint is incurred relative to typical embedded `RV32EC` microcontrollers.
    
4. **Heavy Buffer Overhead & Area Penalty (`2,056` Timing-Repair Buffers):** Although all 9-corner DRV checks were closed by excluding 67 weak cells and setting `DESIGN_REPAIR_MAX_WIRE_LENGTH = 90 µm`, OpenROAD was forced to insert `2,056` timing-repair buffers (`11,284.6 µm²`, `17.21%` of active stdcell area) in addition to `582` general buffers and `235` clock buffers. Combined with the synthesis of the 16 × 32-bit register file strictly from standard D-flip-flops (`716` sequential cells occupying `19,175.9 µm²` / `29.24%` of active area) and a conservative `35%` initial floorplan (`47.23%` final), the resulting `151,370 µm²` die area (`8,881` active cells) is larger than that of an area-optimized RV32E core in which latch-based register files or relaxed wire-length limits are employed.
    
5. **High Clock-Tree Buffer Density & Moderate Clock Skew:** Aggressive `CTS_SINK_CLUSTERING_SIZE = 6` resulted in `235` clock buffers and `9` clock inverters being inserted for `716` flip-flops (~1 clock buffer per 3 flip-flops), whereby clock-network internal power (`71.29%` of total TT power) is elevated while `-0.670 ns` worst-case hold skew is still exhibited in `max_ss_100C_1v60` (`-0.479 ns` in `nom_tt_025C_1v80`, `-0.400 ns` in `min_ff_n40C_1v95`).
    
6. **Combinational Memory Bus Outputs & Continuous `mem_wdata` Toggling:** `mem_valid`, `mem_we`, `mem_wstrb`, `mem_addr`, and `mem_wdata` are all driven combinationally from internal state/registers rather than being registered outputs. Although timing is closed inside the standalone macro, external path budgets are tightened by combinational outputs upon integration into a larger SoC. Furthermore, `store_wdata` is continuously driven onto `mem_wdata` even during read and idle cycles (`mem_we == 0`), whereby minor unnecessary dynamic switching is induced on the 32-bit write-data bus.
    
7. **Synchronous Reset Area Overhead on Register File:** Although `X`-free simulation is guaranteed by synchronously resetting all `16 × 32` register-file bits on `!rst_n`, reset-tree fanout and flip-flop area are increased relative to leaving `x1`–`x15` unreset (which is permitted by RISC-V, as registers are initialized by software prior to being read).
    
8. **Unit-Delay Functional GLS Only (No Back-Annotated SDF Timing GLS Yet):** Post-layout GLS (`scripts/gls_core.sh`) was verified using `-DFUNCTIONAL -DUNIT_DELAY="#1"` rather than `$sdf_annotate` against the extracted 9-corner `final/sdf/` files. Although timing is mathematically signed off by 9-corner OpenSTA, back-annotated SDF timing simulation was not executed.
    
9. **Vectorless Static Power Estimate:** The `4.125 mW` TT and `4.861 mW` worst-corner power figures are derived from OpenSTA's default toggle-rate estimation rather than VCD/SAIF activity-annotated dynamic power analysis from representative RISC-V workloads.
    
10. **Generic SDC Boundary Assumptions & Standalone Macro Scope:** The same LibreLane template defaults are shared by `elahi_rv32e_pnr.sdc` and `elahi_rv32e_signoff.sdc` rather than custom parent-SoC pin budgets being defined. Additionally, `elahi_rv32e_core` is delivered as a hard CPU macro with a custom valid/ready bus; on-chip SRAM, ROM, a Wishbone/AXI4-Lite bridge, a JTAG debug module, and an I/O padframe for standalone tapeout are not included.
    
11. **Bounded Verification Depth:** Although all 40 instructions and 5 trap conditions are exercised inside a `1 KB` (`256`-word) test memory by the 12 self-checking test suites, formal equivalence checking (`EQY`), constrained-random instruction fuzzers (`riscv-dv`), and the full official `RISCOF` architectural compliance suite have not yet been executed against the core.
    

### 14.3 High-Impact Upgrade Roadmap for `v2.0`

1. Back-annotated SDF timing GLS (`final/sdf/max_ss_100C_1v60` and `min_ff_n40C_1v95`) and VCD/SAIF activity-driven power analysis on `test_03_mem_fib.hex` are to be executed.
    
2. Minimal Machine-mode CSRs (`mcause`, `mepc`, `mtvec`) and an external interrupt input (`irq_i`) are to be incorporated so that traps and `ECALL`/`EBREAK` become software-recoverable without hardware reset.
    
3. `mem_wdata` is to be gated when `!mem_we`, optional registering of memory bus outputs is to be evaluated, and the relaxation of `CTS_SINK_CLUSTERING_SIZE` (`10–12`) and `DESIGN_REPAIR_MAX_WIRE_LENGTH` (`120–150 µm`) is to be assessed so that buffer area and dynamic power may be reclaimed.
    
4. `elahi_rv32e_core` is to be wrapped with a Wishbone B4 or AXI4-Lite adapter, OpenRAM/DFFRAM SRAM, UART, and GPIO for full SoC / Tiny Tapeout / Caravel integration.
    

## 15. Repository Structure, Licensing & Attribution

### 15.1 Tracked GitHub Repository Layout (`fazlayelahi29/elahi_rv32e`)

|**Path**|**Contents & Role**|
|---|---|
|`src/`|5 synthesizable Verilog-2001 RTL modules (`elahi_rv32e_alu.v`, `elahi_rv32e_imm.v`, `elahi_rv32e_regfile.v`, `elahi_rv32e_ctrl.v`, `elahi_rv32e_core.v`)|
|`test/`|Two-pass RV32E assembler (`gen_rv32e_tests.py`), RTL testbench (`tb_elahi_rv32e_core.v`), and post-layout GLS testbench (`tb_elahi_rv32e_core_gls.v`)|
|`constraints/`|Version-controlled PnR and signoff SDC timing files (`elahi_rv32e_pnr.sdc`, `elahi_rv32e_signoff.sdc`)|
|`scripts/`|Automated flow scripts (`env_sky130a.sh`, `sim_core.sh`, `harden_core.sh`, `gls_core.sh`, `inspect_gui.sh`)|
|`docs/`|Architecture specification (`elahi_rv32e_spec.md`), signoff reports (`docs/reports/ppa_signoff_report.md`, `gls_verification_report.md`), and visual layout assets (`docs/images/`)|
|`config.json`, `run.sh`, `Makefile`|Master LibreLane flow configuration and single-command automation entry points (`make verify`, `make sim`, `make gls`, `make harden`, `make gui`)|
|`LICENSE`, `NOTICE`, `.gitignore`|Apache-2.0 legal license, copyright attribution (`Copyright 2026 Fazlay Elahi`), and exclusion rules by which local `build/`, `runs/`, and personal `.desktop` files are excluded|

### 15.2 License & Legal Attribution

`elahi_rv32e` is distributed under the **Apache License, Version 2.0**. Both `LICENSE` and the attribution statement in `NOTICE` must be preserved in any redistribution of source files, derivative works, or hardened physical deliverables:

  

> `elahi_rv32e`
> 
>   
> 
> Copyright 2026 Fazlay Elahi
> 
>   
> 
> This product includes the `elahi_rv32e` 32-bit RISC-V (RV32E) CPU core developed by Fazlay Elahi and licensed under the Apache License, Version 2.0. 

