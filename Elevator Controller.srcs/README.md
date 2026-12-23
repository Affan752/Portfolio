[← Portfolio](../README.md)

# Four-floor elevator controller

`ele_cont` selects one of four floors from a 4-bit request mask. The lowest asserted bit wins. With no requests, the target follows the current floor. Active-high asynchronous reset selects idle and floor 0.

## Microarchitecture

```mermaid
flowchart LR
R[floor_req] --> P[Priority encoder] --> N[Next state]
F[2-bit floor] --> P
F --> N
E[emergency_stop] --> N
N --> S[State register] --> F
S --> N
S --> O[Up and down outputs]
```

## State transitions

```mermaid
stateDiagram-v2
[*] --> idle
idle --> up : target higher
idle --> down : target lower
up --> idle : target reached
down --> idle : target reached
idle --> emergency : stop
up --> emergency : stop
down --> emergency : stop
emergency --> idle : stop released
```

Normal transitions assume emergency stop is low. The state holds when no transition applies. Direction outputs decode the registered state.

## Verification notes

`ele_cont_tb` requests floors 2 and 0, applies simultaneous requests for 1 and 3, then pulses emergency stop. Its monitor prints floor, requests and direction.

Trace the edge where the target equals the current floor. The floor counter still uses the previous direction on entry to idle or emergency, so it can step once more and wrap. A useful additional test is to assert stop during motion and check both the floor and the direction outputs.

## Source files

**RTL** · [ele_cont.v](sources_1/new/ele_cont.v)

**Testbenches** · [sim_1](sim_1) · [new](sim_1/new) · [ele_cont_tb.v](sim_1/new/ele_cont_tb.v)

## Design captures

<details>
<summary>Simulation waveform</summary>

![Four-floor elevator controller — Simulation waveform](Elevator_controller_simulation.png)

</details>

<details>
<summary>Schematic</summary>

![Four-floor elevator controller — Schematic](Elevator_controller_schematic.png)

</details>
