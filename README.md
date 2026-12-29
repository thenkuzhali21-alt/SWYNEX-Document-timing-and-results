# SWYNEX-Document-timing-and-results
# VLSI Internship – Task 04: Document Timing and Results

## Project Overview
This task focuses on documenting the simulation behaviour, waveform results and timing assumptions of a digital controller implemented using Verilog HDL.

## Objective
To simulate the digital controller, observe signal transitions over time, document timing assumptions and present functional verification evidence without performing physical timing signoff.

## Design Description
The project uses a combinational digital controller with the following Boolean expression:

`output_y = (~reset) & enable & input_a & input_b`

The output becomes HIGH only when reset is LOW and all other inputs are HIGH.

## Tools Used
- Verilog HDL
- EDA Playground
- Icarus Verilog
- EPWave
- GitHub

## Simulation and Verification
- Simulated the Verilog design using Icarus Verilog.
- Generated waveform data using VCD output.
- Observed input and output signal transitions using EPWave.
- Documented simulation timing assumptions.
- Performed normal, missing-input and constraint-violation validation.

## Timing Assumptions
- The design is combinational and does not require a clock.
- Reset is active HIGH.
- Testbench input vectors are applied at 10 ns intervals.
- Outputs are observed after simulator settling.
- No physical propagation delay or timing closure is claimed.

## Project Files
- `logic_specification.v` – Verilog design.
- `logic_specification_tb.v` – Simulation testbench.
- `practice-data.csv` – Original supplied practice input.
- `data-dictionary.csv` – Input field definitions.
- `validation-template.csv` – Supplied validation template.
- `validation_results.csv` – Validation observations.
- `timing_assumptions.md` – Timing assumptions and limitations.
- `simulation_report.pdf` – Main task deliverable.
- `evidence/` – Waveform and simulation screenshots.

## Limitations
This project demonstrates RTL functional simulation only. Physical implementation, cell-level delay analysis, routing analysis and physical timing signoff are outside the scope of this task.

## Learning Outcomes
Developed practical understanding of RTL simulation, waveform interpretation, timing documentation, functional verification and technical reporting.

## Reproduction Steps
1. Open the Verilog design and testbench files.
2. Select Icarus Verilog in a compatible simulator.
3. Run the simulation.
4. Inspect the generated waveform using EPWave or another VCD-compatible viewer.
5. Compare the observed results with the documented expected results.
6. Refer to the simulation report and validation evidence.
