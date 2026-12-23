[← Portfolio](../README.md)

# 8 × 8 synchronous RAM

`ram8x8` models eight 8-bit locations with rising-edge writes and a registered read output. The interface exposes two 3-bit addresses. Both active paths use `wr_addr`.

## Microarchitecture

```mermaid
flowchart LR
A[wr_addr] --> M[8 x 8 array]
D[d_in] --> M
C[Reset and write control] --> M
C -->|read when write disabled and reset low| Q[Output register]
M --> Q --> O[d_out]
```

## Clock-edge behavior

| Condition in priority order | Memory | d_out |
|---|---|---|
| Reset high | Clear all eight bytes | Hold |
| Write enabled | Update selected byte | Hold |
| Write disabled | Hold | Capture memory at wr_addr |

## Verification notes

`ram8x8_tb` writes 5 at address 4 and 14 at address 5. It then toggles `rd_addr` while leaving `wr_addr` at 5. The RTL ignores both `rd_addr` and `rd_enb`, so the expected read value from this code stays 14. To isolate address selection, vary each address independently and sample after the rising edge.

## Source files

**RTL** · [ram8x8.v](sources_1/new/ram8x8.v)

**Testbenches** · [sim_1](sim_1) · [new](sim_1/new) · [ram8x8_tb.v](sim_1/new/ram8x8_tb.v)

## Design captures

<details>
<summary>Simulation waveform</summary>

![8 × 8 synchronous RAM — Simulation waveform](RAM_8x8_Simulation.png)

</details>

<details>
<summary>Schematic</summary>

![8 × 8 synchronous RAM — Schematic](RAM_8x8_Schematic.png)

</details>
