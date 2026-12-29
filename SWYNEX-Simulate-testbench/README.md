# SWYNEX VLSI Design Internship – Task 03: Simulate Testbench

## 1. Project Overview

This repository contains the Verilog design, self-checking testbench, simulation logs, waveform captures, and validation files developed for Task 03 of the SWYNEX VLSI Design Internship.

The project implements and verifies a simulated **Digital Controller** using Verilog HDL and Xilinx Vivado 2026.1. The testbench checks all 16 possible binary input combinations and additional unknown (`X`) and high-impedance (`Z`) input conditions.

The main objective is to verify the Digital Controller's functionality through automated simulation and compare the observed outputs against the expected logic behavior.

## 2. Repository Structure

```text
SWYNEX-Simulate-testbench/
│
├── inputs/
│   ├── practice-data.csv
│   ├── data-dictionary.csv
│   └── validation-template.csv
│
├── rtl/
│   └── digital_controller.v
│
├── testbench/
│   └── digital_controller_tb.v
│
├── outputs/
│   ├── practice-data-working.csv
│   └── validation_results.csv
│
├── evidence/
│   ├── simulation_log.txt
│   └── waveform_screenshot.png
│
└── README.md
```

### Folder Description

- **inputs/** – Original supplied datasets and validation template.
- **rtl/** – Synthesizable Verilog Digital Controller design (DUT).
- **testbench/** – Self-checking Verilog testbench.
- **outputs/** – Working copy of the practice dataset and validation results.
- **evidence/** – Simulation console log and waveform screenshot.
- **README.md** – Project documentation and reproduction instructions.

## 3. Design Functionality

The Digital Controller uses five input signals and one registered output:

| Signal | Description |
|---|---|
| `clk` | Clock input |
| `reset` | Synchronous active-high reset |
| `enable` | Enables the controller operation |
| `input_a` | First logic input |
| `input_b` | Second logic input |
| `expected_output` | Registered output |

### Boolean Logic

The controller follows this behavior:

- When `reset = 1`, the output becomes `0`.
- When `reset = 0` and `enable = 0`, the output becomes `0`.
- When `reset = 0` and `enable = 1`, the output follows the AND operation of `input_a` and `input_b`.

The output updates on the rising edge of the clock.

**Golden reference expression:**

```verilog
expected_value = (~reset) & enable & input_a & input_b;
```

## 4. Testbench Architecture and Comparison Logic

The self-checking testbench verifies the DUT automatically.

### Clock Generation

A 10 ns clock period (100 MHz) is generated using:

```verilog
initial begin
    clk = 0;
    forever #5 clk = ~clk;
end
```

### Input Stimulus

- Input combinations are applied at the falling edge of the clock using `@(negedge clk)`.
- The output is checked 1 ns after the rising edge using `@(posedge clk)` followed by `#1`.
- This allows the registered output to update before comparison.

### Automated Output Comparison

The testbench compares the expected output with the observed DUT output using case equality (`===`).

- `PASS` – Expected and observed outputs match.
- `FAIL` – Expected and observed outputs do not match.

The simulation console displays individual test results and the final pass/fail summary.

## 5. Simulation and Validation Summary

**Simulation Tool:** Xilinx Vivado 2026.1 – XSim Behavioral Simulator

### Simulation Results

| Test Category | Description | Result |
|---|---|---|
| T01–T16 | All 16 binary input combinations | 16 Passed |
| T17 | Unknown (`X`) input condition | Passed |
| T18 | High-impedance (`Z`) input condition | Passed |

### Final Simulation Summary

```text
TOTAL TESTS : 18
PASSED      : 18
FAILED      : 0
```

**Simulation Status:** All 18 implemented simulation tests passed.

### Additional Domain Validation

T19 is a separate data-validation case for a non-binary value (`reset = 2`).

Since the RTL reset signal is a single-bit input, this invalid value must be checked in the CSV validation process rather than treated as an additional Verilog simulation test.

Expected validation behavior: flag or reject values outside the permitted `{0, 1}` domain.

Record the actual result in `outputs/validation_results.csv`.

## 6. Original-to-Output Workflow

1. Preserved the supplied `practice-data.csv`, `data-dictionary.csv`, and `validation-template.csv` in the `inputs/` folder.
2. Created a separate working copy named `practice-data-working.csv` in the `outputs/` folder.
3. Added the Digital Controller RTL design to the Vivado project.
4. Connected the RTL design with the self-checking testbench.
5. Configured `digital_controller_tb` as the simulation top module.
6. Executed behavioral simulation using XSim.
7. Verified all 18 simulation tests and recorded the results.
8. Saved the simulation log and waveform screenshot in the `evidence/` folder.
9. Prepared the validation results separately from the original input datasets.

## 7. Design Assumptions and Limitations

### Design Assumptions

- The controller uses a synchronous, active-high reset.
- Reset has the highest priority.
- The output updates only on the rising edge of the clock.
- The design uses single-bit input and output signals.
- Valid binary input values are restricted to `0` and `1`.

### Limitations

- The project uses behavioral simulation only.
- Physical FPGA hardware testing is not included.
- Gate-level post-implementation timing analysis is not included.
- Multi-bit data buses and complex finite-state machine operations are outside the scope of this project.
- Unknown and high-impedance input conditions are examined through simulation, not treated as valid binary operating values.

## 8. Tools and Technologies Used

- **Hardware Description Language:** Verilog HDL
- **Simulation Environment:** Xilinx Vivado 2026.1
- **Simulation Engine:** XSim
- **Data Validation:** CSV and spreadsheet tools
- **Version Control:** Git and GitHub

## 9. How to Reproduce the Simulation

1. Open Xilinx Vivado 2026.1.
2. Create a new RTL project.
3. Add `rtl/digital_controller.v` as a Design Source.
4. Add `testbench/digital_controller_tb.v` as a Simulation Source.
5. Set `digital_controller_tb` as the simulation top module.
6. Open **Flow Navigator → Simulation → Run Simulation → Run Behavioral Simulation**.
7. Allow the testbench to execute until it finishes.
8. Check the Tcl Console for the final summary:

```text
TOTAL TESTS : 18
PASSED      : 18
FAILED      : 0
```

9. Open the waveform window and verify the clock, input signals, and registered output.
10. Refer to the `evidence/` folder for the saved simulation log and waveform screenshot.

## 10. Conclusion

The Digital Controller was implemented and verified using Verilog HDL and Xilinx Vivado 2026.1. The self-checking testbench successfully tested all 16 binary input combinations, along with unknown and high-impedance input conditions.

All 18 implemented simulation tests passed with zero failures. The project demonstrates RTL verification, testbench development, automated output comparison, behavioral simulation, and validation documentation as part of the SWYNEX VLSI Design Internship – Task 03.
