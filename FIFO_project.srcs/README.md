[← Portfolio](../README.md)

# Synchronous FIFO and stream wrapper

`fifo_8x8` stores bytes in a circular array. `fifo_top` adds a registered producer and a three-state consumer on the same clock. Eight physical slots provide **seven usable entries** because one slot distinguishes full from empty.

## Microarchitecture

```mermaid
flowchart LR
A[mod_a] -->|byte and write enable| W[Write gate]
W --> M[8 x 8 array] --> R[Registered read]
R --> B[mod_b]
B -->|read enable| R
W --> P[3-bit pointers]
R --> P
P -->|full| W
P -->|empty| R
```

## State transitions

```mermaid
stateDiagram-v2
[*] --> idle
idle --> s1
s1 --> data_phase
data_phase --> idle
```

The diagram shows the consumer in `mod_b`. After synchronous reset, `mod_a` requests a write every cycle. The consumer requests a read in data_phase. Neither endpoint sees the flags, so a full FIFO can discard incoming samples.

## Verification notes

- `fifo_8x8_tb` offers 7 and 12, then holds read enable high. Compare accepted reads against those two bytes and check that the pointer stops when empty.
- `fifo_top_tb` drives 7, 12, 8 and 14. Inspect the timing of the registered FIFO output against the consumer’s data phase.

The pointers initialize at declaration. Reset clears only locations 0–6 and does not reset pointers or inhibit transfers. Test reset while occupied, simultaneous requests at both boundaries and pointer wrap. Incomplete assignments in `mod_b` can retain previous output values.

## Source files

**RTL** · [fifo_8x8.v](sources_1/new/fifo_8x8.v) · [fifo_top.v](sources_1/new/fifo_top.v) · [mod_a.v](sources_1/new/mod_a.v) · [mod_b.v](sources_1/new/mod_b.v)

**Testbenches** · [sim_1](sim_1) · [new](sim_1/new) · [fifo_8x8_tb.v](sim_1/new/fifo_8x8_tb.v) · [fifo_top_tb.v](sim_1/new/fifo_top_tb.v)

## Design captures

<details>
<summary>Simulation waveform</summary>

![Synchronous FIFO and stream wrapper — Simulation waveform](FIFO_simulation.png)

</details>

<details>
<summary>Schematic</summary>

![Synchronous FIFO and stream wrapper — Schematic](FIFO_Schematic.png)

</details>
