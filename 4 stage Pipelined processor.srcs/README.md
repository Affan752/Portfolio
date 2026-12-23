[← Portfolio](../README.md)

# Four-stage processor

`Proc_design` separates fetch, operand read, execution and register writeback. A 3-bit PC indexes eight 16-bit instruction slots. The datapath has eight 8-bit registers and 16 bytes of data memory.

## Microarchitecture

```mermaid
flowchart LR
PC --> IM[Instruction memory] --> F[IF_ID_instr]
F --> D[Decode and register read] --> E[Operand registers]
E --> A[ADD or SUB] --> W[wb_result]
E --> M[LOAD via ex_val1] --> W
W -->|wb_rd| D
```

## Instruction format

| Bits | 15–12 | 11–9 | 8–6 | 5–3 | 2–0 |
|---|---|---|---|---|---|
| Field | Opcode | Destination | Source 1 | Source 2 | Unused |

The execution case selects ADD (1), SUB (2) or LOAD (3). The initial block clears the register file and sets data memory location 3 to 32.

## Verification notes

`Proc_design_tb` applies reset for 200 ns and clocks the design for another 1,000 ns. Start by comparing `IF_ID_instr[15:12]` with the intended opcodes. The three initializers concatenate only 13 bits, so zero extension shifts the fields relative to the decoder. Slots 3–7 are uninitialized.

Two processes assign the PC, including an unconditional increment during reset. Inspect PC startup before tracing the dependent ADD and SUB. There is no bypass or stall logic.

## Source files

**RTL** · [Proc_design.v](sources_1/new/Proc_design.v)

**Testbenches** · [sim_1](sim_1) · [new](sim_1/new) · [Proc_design_tb.v](sim_1/new/Proc_design_tb.v)

## Design captures

<details>
<summary>Simulation waveform</summary>

![Four-stage processor — Simulation waveform](Proc_design_simulation.png)

</details>
