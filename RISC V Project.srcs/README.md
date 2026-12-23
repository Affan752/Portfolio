[← Portfolio](../README.md)

# RISC-V datapath study

`RISCV_top` brings together a 32-bit program counter, byte-organized instruction storage, a control decoder and a register-based datapath. This project focuses on how instruction fields drive control and PC selection.

## Microarchitecture

```mermaid
flowchart LR
F[Fetch unit] -->|PC| I[109-byte instruction memory]
I --> C[Control unit] --> A[ALU]
I --> R[32 x 32 register file] --> A
A --> B[Branch predicates] --> F
C --> B
C -->|jump| F
I --> E[Immediate fields] --> F
E -->|low five bits| M[32-byte data memory]
R -->|store| M -->|load| R
E -->|LUI path| R
```

## Datapath details

- Fetch assembles four adjacent bytes with the lowest address in the least significant byte. The PC advances by four or adds a branch or jump offset.
- A 6-bit ALU control selects arithmetic, logic, shifts and comparisons. Branch decisions combine the ALU result with the corresponding control bit.
- The register file accepts load data and the upper-immediate path. There is no ALU-result writeback connection. The memory array stores only the low byte of a 32-bit store input.

## Verification notes

`top_tb` releases reset after 100 ns and seeds registers 1 and 2 with 10 and 20. Use a bounded run because the clock continues. Trace `pc`, `instruction_out`, `dpu.write_data_alu` and the selected register side by side.

Review repeated ALU case labels, immediate bit placement and branch offsets against individual instruction encodings before drawing conclusions about ISA support.

## Source files

**RTL** · [RISCV_top.v](sources_1/new/RISCV_top.v) · [alu.v](sources_1/new/alu.v) · [control_unit.v](sources_1/new/control_unit.v) · [data_memory.v](sources_1/new/data_memory.v) · [data_path.v](sources_1/new/data_path.v) · [instruction_fetch_unit.v](sources_1/new/instruction_fetch_unit.v) · [instruction_memory.v](sources_1/new/instruction_memory.v) · [register_file.v](sources_1/new/register_file.v)

**Testbenches** · [sim_1](sim_1) · [new](sim_1/new) · [top_tb.v](sim_1/new/top_tb.v)

## Design captures

<details>
<summary>Simulation waveform</summary>

![RISC-V datapath study — Simulation waveform](RISCV_simulation.png)

</details>

<details>
<summary>Schematic</summary>

![RISC-V datapath study — Schematic](RISCV_schematic.png)

</details>
