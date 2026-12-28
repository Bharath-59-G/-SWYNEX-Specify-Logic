SWYNEX VLSI Design Internship – Task 2


Project Title

Digital Controller Design and Simulation Using Verilog HDL

1. Project Objective

The objective of this project is to design and simulate a synchronous digital controller using Verilog HDL. The controller evaluates active-high reset, enable, and two single-bit input signals (input_a, input_b) on the rising edge of clk to generate expected_output.

2. Tools Used

• Xilinx Vivado 2026.1
• Verilog HDL
• XSim Behavioral Simulator
• Windows 11

3. Input & Output Signals

• clk – Rising-edge clock signal (posedge clk)
• reset – Active-high synchronous reset (highest priority)
• enable – Active-high controller enable
• input_a – First single-bit digital input (0 or 1)
• input_b – Second single-bit digital input (0 or 1)
• expected_output – Registered single-bit controller output (0 or 1)

4. Design Functionality & Assumptions

• Clocking & Reset: All output updates occur synchronously on the rising edge of clk. When reset is HIGH (1), expected_output is forced LOW (0), overriding enable and data inputs.
• Active Logic: When reset is LOW (0) and enable is HIGH (1), expected_output evaluates input_a & input_b (asserting HIGH exclusively when all three are 1, matching Case T08). When enable is LOW (0), expected_output remains LOW (0).
• Missing / Invalid Inputs: Missing or non-binary inputs are flagged during validation without silent replacement with 0.

5. Original-to-Output Workflow

1. Preserved inputs/practice-data.csv, inputs/data-dictionary.csv, and inputs/validation-template.csv untouched, and saved a separate working copy in outputs/practice-data-working.csv.
2. Implemented the synthesizable RTL module in rtl/digital_controller.v and self-checking testbench in testbench/digital_controller_tb.v.
3. Executed behavioral simulation in Xilinx Vivado 2026.1 across all 16 binary combinations, recording 16/16 PASS results in evidence/simulation_log.txt, evidence/waveform_screenshot.png, and outputs/validation_results.csv.

6. Simulation and Testing Results

• Total test cases: 16
• Passed: 16
• Failed: 0
• Simulation status: SUCCESS

7. Project Folder Structure

• inputs/practice-data.csv – Supplied 16-row practice input data (unmodified).
• inputs/data-dictionary.csv – Supplied field descriptions and units (unmodified).
• inputs/validation-template.csv – Original validation template (unmodified).
• outputs/practice-data-working.csv – Separate working copy of the practice dataset.
• outputs/validation_results.csv – Completed validation results (T01–T03).
• rtl/digital_controller.v – Synthesizable Verilog RTL design module.
• testbench/digital_controller_tb.v – Self-checking Verilog testbench.
• evidence/simulation_log.txt – Vivado Tcl console simulation output log.
• evidence/waveform_screenshot.png – Vivado behavioral simulation waveform evidence.

8. How to Reproduce

1. Open Xilinx Vivado 2026.1 (or any IEEE 1364-2005 Verilog simulator) and create a new RTL project.
2. Add rtl/digital_controller.v as the design source and testbench/digital_controller_tb.v as the simulation source.
3. Run Behavioral Simulation for 200 ns and verify the Tcl console prints PASS: Test 1 through PASS: Test 16 followed by Simulation completed..

9. Limitations

• Simulation Only: This project is a behavioral simulation-based digital controller design; no physical FPGA board hardware testing was performed.
• 1-Bit Scalar Domain: All signals are restricted to single-bit binary values {0, 1} without multi-bit bus or multi-state FSM support.

10. Conclusion

The synchronous Digital Controller was successfully implemented using synthesizable Verilog HDL and verified using Vivado XSim behavioral simulation. All 16 test cases passed, confirming the expected functionality of the design.