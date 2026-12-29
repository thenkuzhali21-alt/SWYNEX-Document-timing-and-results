# Timing Assumptions – Task 04

## 1. Circuit Description
The digital controller is implemented as combinational logic using Verilog HDL.

## 2. Clock Assumption
The design does not require a clock because its output depends directly on the current input conditions.

## 3. Reset Assumption
Reset is active HIGH. When reset is asserted, the output is LOW.

## 4. Simulation Timing
- Simulation timescale: 1 ns / 1 ps.
- Testbench input interval: 10 ns.
- Inputs are changed by the testbench.
- Outputs are observed after the simulator has settled following each input change.

## 5. Expected Output Behaviour
The output becomes HIGH only when reset is LOW and enable, input_a and input_b are HIGH.

For all other valid binary input combinations, the output is LOW.

## 6. Timing Limitations
The simulation demonstrates logical signal behaviour over simulation time. No physical propagation delay, setup time, hold time, routing delay or timing closure analysis has been performed.

The 10 ns testbench interval is a stimulus interval and must not be interpreted as the actual hardware propagation delay.

## 7. Verification Method
Waveforms are generated using Icarus Verilog and inspected using EPWave.

The simulation results are documented as functional verification evidence, not physical timing signoff.
