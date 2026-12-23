[← Portfolio](../README.md)

# Non-overlapping 1010 detector

`fsm_1010_nov` recognizes a serial 1010 pattern using four prefix states and a combinational Mealy output. Active-high synchronous reset returns the 2-bit state register to idle.

## Microarchitecture

```mermaid
flowchart LR
I[d_in] --> L[Prefix and match logic]
S[State register] --> L
L -->|ns| S
L --> D[detected]
```

## State transitions

```mermaid
stateDiagram-v2
[*] --> idle
idle --> idle : 0
idle --> s1 : 1
s1 --> s1 : 1
s1 --> s2 : 0
s2 --> idle : 0
s2 --> s3 : 1
s3 --> s1 : 1
s3 --> idle : 0 / detected = 1
```

Each edge is labeled with the input bit. The states s1, s2 and s3 represent prefixes 1, 10 and 101. Only the final zero in s3 asserts `detected`. Returning to idle consumes the complete match.

## Verification notes

`fsm_1010_nov_tb` drives one 1010 sequence. Run for 60 ns in a simulator with a time limit because the clock continues indefinitely. Inspect the output **before** the state update on the final zero.

| Additional input | Expected matches from the state graph |
|---|---|
| 101010 | One, because overlap is disabled |
| 10101010 | Two consecutive matches |
| 111010 | One after repeated leading ones |

## Source files

**RTL** · [fsm_1010_nov.v](sources_1/new/fsm_1010_nov.v)

**Testbenches** · [sim_1](sim_1) · [new](sim_1/new) · [fsm_1010_nov_tb.v](sim_1/new/fsm_1010_nov_tb.v)

## Design captures

<details>
<summary>Simulation waveform</summary>

![Non-overlapping 1010 detector — Simulation waveform](Sequence_detector_1010_simulation.png)

</details>

<details>
<summary>Schematic</summary>

![Non-overlapping 1010 detector — Schematic](Sequence_detector_1010_schematic.png)

</details>
