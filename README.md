# VLSI · RTL Design & Design Verification

Eight Verilog projects explore how data moves through processors, memories and control logic. Each guide pairs the implementation with a signal-level walkthrough, testbench notes and the original design captures.

## Flagship · [Five-stage RISC-V processor](RISCV_pipeline.srcs/README.md)

**32-bit datapath** · **IF → ID → EX → MEM → WB** · **Dual-operand forwarding**

How does an ADD use two results that have yet to reach the register file? The first three instructions in the supplied program put one producer in writeback and the other in memory. Follow both values into execute, then trace the result back to x7.

[Architecture and trace](RISCV_pipeline.srcs/README.md) · [Top-level RTL](RISCV_pipeline.srcs/sources_1/new/Pipeline_top.v) · [Hazard unit](RISCV_pipeline.srcs/sources_1/new/Hazard_unit.v) · [Testbench](RISCV_pipeline.srcs/sim_1/new/pipeline_top_tb.v) · [Schematic](RISCV_pipeline.srcs/RISCV_pipeline_Schematic.png)

```mermaid
flowchart LR
    F[Fetch] --> D[Decode] --> E[Execute] --> M[Memory] --> W[Writeback]
    M -->|ALU bypass| E
    W -->|Result bypass| E
    W -->|Register write| D
    E -->|PC redirect| F
    classDef focus fill:#10365c,color:#fff,stroke:#38bdf8
    class E focus
```

## Project index

| Project | Design focus | Verification question |
|---|---|---|
| [Five-stage RISC-V processor](RISCV_pipeline.srcs/README.md) | Pipeline dependencies | Which bypass wins when both destinations match? |
| [RISC-V datapath study](RISC%20V%20Project.srcs/README.md) | Fetch, control and register transfers | Which results reach the register file? |
| [Four-stage processor](4%20stage%20Pipelined%20processor.srcs/README.md) | Custom 16-bit instructions | Do the initialized words match the decoder fields? |
| [32-bit arithmetic logic unit](ALU32bit.srcs/README.md) | Shared adder and flags | How does overflow affect comparison? |
| [Synchronous FIFO and stream wrapper](FIFO_project.srcs/README.md) | Circular buffering | What happens at the full and empty boundaries? |
| [8 × 8 synchronous RAM](RAM_Project.srcs/README.md) | Registered memory reads | Which address selects the output? |
| [Four-floor elevator controller](Elevator%20Controller.srcs/README.md) | Request priority and motion control | When does the floor counter stop? |
| [Non-overlapping 1010 detector](Finite_State_Machine.srcs/README.md) | Mealy sequence recognition | Can adjacent matches share input bits? |

## Exploring the designs

1. Open a guide and follow the diagram to its linked Verilog modules.
2. Simulate **one project at a time**. Add its `sources_1/new` files as design sources and select a bench from `sim_1/new` as the simulation top. Some projects reuse module names.
3. Compare the bench stimulus with the suggested signal checks. Expand **Design captures** in each guide for the original waveforms and available schematics.

The verification notes distinguish existing stimulus from proposed tests. The screenshots document individual captures. The repository does not establish coverage, timing closure, area or power figures.
