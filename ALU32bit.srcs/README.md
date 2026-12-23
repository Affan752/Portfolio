[← Portfolio](../README.md)

# 32-bit arithmetic logic unit

`ALU` combines a shared 32-bit adder with parallel logic paths. The interface is combinational, with two operands, a 3-bit selector and four status flags.

## Microarchitecture

```mermaid
flowchart LR
B --> X[Select B or inverted B]
X --> S[Adder]
A --> S
C["ctrl bit 0"] --> X
C -->|carry in| S
A --> L[AND and OR]
B --> L
S --> M[Result selector]
S --> T[Sign bit] --> M
L --> M
M --> Z[Zero and negative]
S --> V[Carry and overflow logic]
```

## Operation map

| ctrl | Result |
|---|---|
| 000 | A + B |
| 001 | A − B |
| 010 / 011 | Bitwise AND / OR |
| 101 | Bit 31 of A − B, zero-extended |
| Other | Zero |

`Z` and `N` describe the selected result. Carry and overflow come from the arithmetic path and are masked when control bit 1 is high.

## Verification notes

`ALU32bit_tb` drives two operand pairs and selects ADD, AND, OR and comparison. For a directed extension, check subtraction at equal operands and addition at `0xFFFFFFFF + 1`. Try `0x80000000 − 1` in comparison mode. The difference wraps to a positive value, so its sign alone cannot implement signed less-than across overflow.

## Source files

**RTL** · [ALU.v](sources_1/new/ALU.v)

**Testbenches** · [sim_1](sim_1) · [new](sim_1/new) · [ALU32bit_tb.v](sim_1/new/ALU32bit_tb.v)

## Design captures

<details>
<summary>Simulation waveform</summary>

![32-bit arithmetic logic unit — Simulation waveform](ALU32bit_simulation.png)

</details>

<details>
<summary>Schematic</summary>

![32-bit arithmetic logic unit — Schematic](ALU32bit_Schematic.png)

</details>
