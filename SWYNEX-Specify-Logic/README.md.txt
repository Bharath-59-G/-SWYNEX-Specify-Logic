# SWYNEX VLSI Design Internship
## Task 01: Specify Logic

### 1. Project Overview

This project specifies and verifies a simulated Digital Controller using Verilog HDL. The controller evaluates an active-high reset, enable signal, and two single-bit digital inputs (`input_a` and `input_b`) on the rising edge of the clock to generate `expected_output`.

### 2. Objective

To formally define the controller's logic and truth table, prepare the input datasets, document hardware assumptions, and verify normal and edge-case behavior through behavioral simulation.

### 3. Input and Output Signals

| Signal | Description | Values |
|---|---|---|
| clk | Rising-edge clock signal | 0 or 1 |
| reset | Active-high synchronous reset with highest priority | 0 or 1 |
| enable | Active-high controller enable | 0 or 1 |
| input_a | First single-bit digital input | 0 or 1 |
| input_b | Second single-bit digital input | 0 or 1 |
| expected_output | Registered single-bit output | 0 or 1 |

### 4. Boolean Logic Expression

```verilog
expected_output = (~reset) & enable & input_a & input_b;
```

The output becomes HIGH (1) only when reset is LOW (0), and enable, input_a, and input_b are all HIGH (1). This condition is represented by test case T08.

The expression represents the value captured by the output register at the rising edge of the clock.

### 5. Design Operation and Assumptions

- **Clocking:** All output updates occur synchronously on the rising edge of `clk`.
- **Reset Priority:** When reset is HIGH (1), `expected_output` is forced LOW (0), overriding enable and data inputs.
- **Enable Gating:** When reset is LOW (0) and enable is LOW (0), the output becomes LOW (0).
- **Active Operation:** When reset is LOW (0) and enable is HIGH (1), the output is determined by the AND operation of `input_a` and `input_b`.
- **Unknown and High-Impedance Inputs:** When reset is LOW and enable is HIGH, an unknown (X) or high-impedance (Z) data input propagates as X through the AND operation in simulation.

### 6. Repository Structure

```text
SWYNEX-Specify-Logic/
│
├── inputs/
│   ├── practice-data.csv
│   └── data-dictionary.csv
│
├── outputs/
│   ├── truth_table.csv
│   └── validation_results.csv
│
├── rtl/
│   └── digital_controller.v
│
├── testbench/
│   └── digital_controller_tb.v
│
├── evidence/
│   ├── simulation_log.txt
│   ├── additional_verification.txt
│   └── waveform_screenshot.png
│
└── README.md
```

### 7. Simulation and Verification Summary

**Simulation Tool:** Xilinx Vivado 2026.1  
**Simulation Type:** Behavioral Simulation  
**Design Language:** Verilog HDL

| Verification Metric | Result |
|---|---:|
| Total test cases | 18 |
| Passed test cases | 18 |
| Failed test cases | 0 |
| Binary combinations (T01–T16) | 16/16 PASS |
| Unknown X input test (T17) | PASS |
| High-impedance Z input test (T18) | PASS |

**Overall Simulation Result: PASS**

All 18 test cases passed in the recorded Vivado simulation without functional failures.

### 8. How to Reproduce

1. Open Xilinx Vivado 2026.1 or another compatible Verilog simulator.
2. Create a new RTL project.
3. Add `rtl/digital_controller.v` as the design source.
4. Add `testbench/digital_controller_tb.v` as the simulation source.
5. Set `digital_controller_tb` as the simulation top module.
6. Run behavioral simulation until the testbench completes at approximately 186 ns.
7. Check the simulation console for the following summary:

```text
TOTAL TESTS : 18
PASSED      : 18
FAILED      : 0
```

8. Compare the observed results with `outputs/truth_table.csv` and `outputs/validation_results.csv`.

### 9. Limitations

- **Single-Bit Signals:** The design supports only single-bit digital inputs and outputs.
- **No Multi-State FSM:** Multi-state finite-state machine operations are outside the scope of this task.
- **Behavioral Simulation:** Physical FPGA hardware measurements and hardware testing are not included.
- **Synthetic Practice Dataset:** All test cases use prepared practice inputs rather than measurements from physical hardware.
- **Input Domain Validation:** Missing CSV values and invalid numeric values are not checked by the current Verilog RTL or the 18-test simulation.

### 10. Conclusion

The Digital Controller was successfully specified and implemented using Verilog HDL and verified through behavioral simulation in Xilinx Vivado 2026.1. All 18 test cases, including the 16 binary input combinations and X/Z edge cases, passed with zero functional failures. The implementation satisfies the defined logic requirements.

---

**Project:** Digital Controller (Simulated)  
**Internship:** SWYNEX VLSI Design Internship  
**Task:** 01 – Specify Logic  
**Simulation Status:** Successfully Verified