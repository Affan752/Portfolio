[← Portfolio](../README.md)

# Five-stage RISC-V processor

**Flagship project** · 32-bit datapath · Five stages · Separate instruction and data memories

Start at [Pipeline_top.v](sources_1/new/Pipeline_top.v). Follow a pair of dependent additions from instruction fetch through the forwarding multiplexers, then compare the memory and ALU paths at writeback.

## Microarchitecture

```mermaid
flowchart LR
F[IF · PC and instruction memory] -->|IF/ID| D[ID · Decode and register reads]
D -->|ID/EX| E[EX · Operand muxes and ALU]
E -->|EX/MEM| M[MEM · Data memory]
M -->|MEM/WB| W[WB · Result mux]
W -->|ResultW and destination| D
E -->|PCSrcE and PCTargetE| F
M -->|ALU_ResultM| E
W -->|ResultW| E
D -.->|Source IDs| H[Hazard unit]
M -.->|Destination and enable| H
W -.->|Destination and enable| H
H -.->|ForwardAE and ForwardBE| E
classDef focus fill:#10365c,color:#fff,stroke:#38bdf8
class E,H focus
```

## Stage guide

| Stage | RTL | What to trace |
|---|---|---|
| IF | [Fetch](sources_1/new/fetch_cycle.v) | Select PC + 4 or the execute target. Index 1,024 instruction words with PC bits 31–2. |
| ID | [Decode](sources_1/new/Decode_cycle.v) | Read two of 32 registers, decode controls and extend I/S immediates. Writes to x0 are blocked. |
| EX | [Execute](sources_1/new/Execute_Cycle.v) | Forward both operands before immediate selection. Preserve forwarded B as store data. Compute the target in parallel. |
| MEM | [Memory](sources_1/new/Memory_Cycle.v) | Use the ALU result directly as an index into 1,024 × 32-bit storage. Register the read and ALU paths. |
| WB | [Writeback](sources_1/new/Writeback_Cycle.v) | Select ALU result or memory data using `ResultSrcW`. PC + 4 is carried but absent from this mux. |

## Forwarding in the supplied program

[Hazard_unit.v](sources_1/new/Hazard_unit.v) compares each EX source independently against enabled, nonzero destinations. A MEM match takes priority over WB. The table gives expected selections from the logic.

| Select | Operand source |
|---|---|
| 10 | MEM ALU result |
| 01 | WB result |
| 00 | Original register operand, also selected during reset |

The first three words in [mem.mem](sources_1/new/mem.mem) make both bypasses visible in the same instruction.

```asm
addi x5, x0, 5
addi x6, x0, 3
add  x7, x5, x6
lw   x8, 0(x0)
addi x9, x0, 1
add  x10, x8, x9
```

When the first ADD reaches EX, look for x5 in WB and x6 in MEM. The expected pair is `ForwardAE=01`, `ForwardBE=10`. Check for 8 at `ResultE`, then track destination x7 through writeback. The second ADD reuses the same timing with a load in WB. The intervening ADDI separates the load and its consumer.

![Forwarding waveform from the repository](Hazard_unit_simulation.png)

## Verification notes

Run from `sources_1/new` so the relative `$readmemh` lookup finds the program. For example, with Icarus Verilog in a shell that expands wildcards:

```sh
iverilog -g2012 -Wall -s pipeline_top_tb -o pipeline.vvp *.v ../../sim_1/new/pipeline_top_tb.v
vvp pipeline.vvp
```

The top bench supplies clock and reset and ends at 1,200 ns. It has no assertions or waveform dump commands. Use a waveform viewer with simulator signal logging for the trace above. The fetch bench drives the sequential PC path. The decode bench omits the `RD_E` positional port and connects `Regwrite` instead of the driven `RegWriteW`, so review its bindings before standalone elaboration.

### Design review checkpoints

- **Load path** — [Data_Memory.v](sources_1/new/Data_Memory.v) forces read data to zero when reset is low. A zero at address 0 can hide this behavior. Try a nonzero word.
- **Dependencies** — forwarding has no load-use interlock. A consumer directly after a load can receive the MEM address instead of the loaded word.
- **Control flow** — EX redirects on `BranchE & ZeroE`. The branch immediate selector falls through to zero in [Sign_Extend.v](sources_1/new/Sign_Extend.v), and there is no wrong-path flush.
- **Integration** — check the spelling of the PC + 4 nets in the top module against compiler warnings. The decoder implements a subset of operations. Full RV32I compliance has not been established.

## Source files

**RTL** · [ALU.v](sources_1/new/ALU.v) · [ALU_Decoder.v](sources_1/new/ALU_Decoder.v) · [Control_Unit_top.v](sources_1/new/Control_Unit_top.v) · [Data_Memory.v](sources_1/new/Data_Memory.v) · [Decode_cycle.v](sources_1/new/Decode_cycle.v) · [Execute_Cycle.v](sources_1/new/Execute_Cycle.v) · [Hazard_unit.v](sources_1/new/Hazard_unit.v) · [Main_Decoder.v](sources_1/new/Main_Decoder.v) · [Memory_Cycle.v](sources_1/new/Memory_Cycle.v) · [Mux.v](sources_1/new/Mux.v) · [PC_Adder.v](sources_1/new/PC_Adder.v) · [PC_MUX.v](sources_1/new/PC_MUX.v) · [PC_Module.v](sources_1/new/PC_Module.v) · [Pipeline_top.v](sources_1/new/Pipeline_top.v) · [Register_File.v](sources_1/new/Register_File.v) · [Sign_Extend.v](sources_1/new/Sign_Extend.v) · [Writeback_Cycle.v](sources_1/new/Writeback_Cycle.v) · [fetch_cycle.v](sources_1/new/fetch_cycle.v) · [instruction_memory.v](sources_1/new/instruction_memory.v)

**Testbenches** · [sim_1](sim_1) · [new](sim_1/new) · [Decode_cycle_tb.v](sim_1/new/Decode_cycle_tb.v) · [fetch_cycle_tb.v](sim_1/new/fetch_cycle_tb.v) · [pipeline_top_tb.v](sim_1/new/pipeline_top_tb.v)

**Program** · [mem.mem](sources_1/new/mem.mem)

## Design captures

<details>
<summary>Decode waveform</summary>

![Five-stage RISC-V processor — Decode waveform](Decode_Cycle_simulation.png)

</details>

<details>
<summary>Execute waveform</summary>

![Five-stage RISC-V processor — Execute waveform](Execute_Cycle_simulation.png)

</details>

<details>
<summary>Fetch waveform</summary>

![Five-stage RISC-V processor — Fetch waveform](Fetch_Cycle_siumlation.png)

</details>

<details>
<summary>Memory waveform</summary>

![Five-stage RISC-V processor — Memory waveform](Memory_stage_simulation.png)

</details>

<details>
<summary>Writeback waveform</summary>

![Five-stage RISC-V processor — Writeback waveform](WriteBack_Cycle_simulation.png)

</details>

<details>
<summary>Schematic</summary>

![Five-stage RISC-V processor — Schematic](RISCV_pipeline_Schematic.png)

</details>
