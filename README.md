# FSM Traffic Light Controller (Verilog RTL)

A parameterized, 4-state Moore Finite State Machine (FSM) traffic light controller for a two-way intersection (Main Road and Side Road) with a side-road vehicle sensor, active-low synchronous reset, and configurable phase cycle counts.

## Features & Architecture
- **States (`{Red, Yellow, Green}` encoded as `3'b100`, `3'b010`, `3'b001`):**
  - `S_MAIN_GREEN`: Keeps Main Road green for at least `MAIN_GREEN_CYCLES` and transitions to `S_MAIN_YELLOW` when `side_sensor` is asserted.
  - `S_MAIN_YELLOW`: Holds Main Road yellow for `YELLOW_CYCLES`, then moves to `S_SIDE_GREEN`.
  - `S_SIDE_GREEN`: Keeps Side Road green up to `SIDE_GREEN_CYCLES` (or yields early if `side_sensor` clears), then transitions to `S_SIDE_YELLOW`.
  - `S_SIDE_YELLOW`: Holds Side Road yellow for `YELLOW_CYCLES`, then returns to `S_MAIN_GREEN`.
- **Coding Style:** Separated sequential state/timer register and combinational next-state and Moore output logic for clear synthesis and timing behavior.
- **Verification:** Simulated with a Verilog testbench (`tb_traffic_light_controller.v`) and verified via waveform analysis (`docs/waveform.png`) across reset, main-road priority, sensor-triggered transitions, and full phase cycling.

## Simulation & Waveform
1. Compile and run with Icarus Verilog:
   ```bash
   iverilog -o sim.out rtl/traffic_light_controller.v tb/tb_traffic_light_controller.v
   vvp sim.out
