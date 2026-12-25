SWYNEX VLSI Design Internship


Task 1: Specify Logic


1. Project Overview

This project specifies and verifies a simulated Digital Controller using Verilog HDL. The controller evaluates active-high reset, enable, and two single-bit digital inputs (input_a, input_b) on the rising edge of clk to generate expected_output.

2. Objective

To formally define the controller's truth table and hardware assumptions, prepare unmodified input datasets, and validate normal and edge-case behavior through behavioral simulation.

3. Input and Output Signals


Signal	Description	Values
clk
	Rising-edge clock signal	0 or 1
reset
	Active-high synchronous reset (highest priority)	0 or 1
enable
	Active-high controller enable	0 or 1
input_a
	First single-bit digital input	0 or 1
input_b
	Second single-bit digital input	0 or 1
expected_output
	Registered single-bit output	0 or 1

3. Input and Output SignalsExport to Sheets

4. Boolean Logic Expression

expected_output = (~reset) & enable & input_a & input_b
The output becomes HIGH (1) exclusively when reset is LOW (0) and enable, input_a, and input_b are all HIGH (1) (Case T08).

5. Design Operation & Assumptions

• Clocking: All output updates occur synchronously on the rising edge of clk.
• Reset Priority: When reset is HIGH (1), expected_output is forced LOW (0), overriding enable and data inputs.
• Enable Gating: When reset is LOW (0) and enable is LOW (0), expected_output remains LOW (0).
• Active Operation: When reset is LOW (0) and enable is HIGH (1), expected_output evaluates input_a & input_b.
• Missing / Unknown Values: Unknown (X) or high-impedance (Z) inputs are never silently replaced with 0 and propagate cleanly as X.

6. Repository Structure

• inputs/ – Unmodified practice-data.csv (16 combinations) and data-dictionary.csv.
• outputs/ – truth_table.csv (16-row specification) and validation_results.csv (18-case verification matrix).
• rtl/ – Synthesizable Verilog RTL source (digital_controller.v).
• testbench/ – Self-checking Verilog testbench (digital_controller_tb.v).
• evidence/ – Vivado simulation logs (simulation_log.txt) and waveform/console screenshots.

7. Simulation & Verification Summary

Simulation Tool: Xilinx Vivado 2026.1
Simulation Type: Behavioral Simulation

Verification Metric	Result
Total test cases
	18
Passed
	18
Failed
	0
Binary combinations (T01–T16)
	16/16 PASS
Unknown X input test (T17)
	PASS
High-impedance Z input test (T18)
	PASS

7. Simulation & Verification SummaryExport to Sheets

8. How to Reproduce

1. Create a new RTL project in Xilinx Vivado (or any IEEE 1364-2005 Verilog simulator such as Icarus Verilog / EDA Playground).
2. Add rtl/digital_controller.v as the design source and testbench/digital_controller_tb.v as the simulation source.
3. Run Behavioral Simulation for at least 200 ns.
4. Confirm the Tcl console prints TOTAL TESTS : 18 | PASSED : 18 | FAILED : 0 and compare against outputs/truth_table.csv and outputs/validation_results.csv.

9. Limitations

• 1-Bit Scalar Signals Only: Multi-bit data buses are not supported in this specification.
• Stateless Evaluation: Multi-state FSM transitions and physical gate-level propagation delays are out of scope for behavioral simulation in Task 1.
• Simulated Practice Dataset: All test cases use synthetic practice inputs rather than physical FPGA board hardware measurements.

10. Conclusion

The Digital Controller logic was formally specified and verified in Vivado 2026.1. All 18 test cases—including all 16 binary truth table states and X/Z edge cases—passed with zero failures.