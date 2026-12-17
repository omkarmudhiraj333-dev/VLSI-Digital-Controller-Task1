# VLSI Design Internship — Task 1: Specify Logic

## 1. Scope
This is a simulated digital-controller logic specification based on the supplied fictional practice dataset. It is not a physical chip/FPGA implementation and does not represent a real client system.

## 2. Supplied inputs
Files reviewed:
- `practice-data.csv`: 16 records and 6 fields.
- `data-dictionary.csv`: definitions for the six fields.
- `validation-template.csv`: three required validation categories.

The original source files are not modified in this package. `practice_data_checked.csv` is a separate derived working copy.

## 3. Derived Boolean logic
The 16 supplied rows support:

    Y = NOT(reset) AND enable AND input_a AND input_b

Output is 1 only for reset=0, enable=1, input_a=1, input_b=1. All other binary combinations produce 0.

## 4. Truth table
See `truth_table.csv`. It lists all 16 combinations of reset, enable, input_a and input_b.

## 5. Clock/reset assumptions
The source documents require clock/reset assumptions but do not specify their exact polarity or timing. The following are proposed design assumptions for a later sequential RTL implementation:
- `clk` is the system clock.
- State/output register updates on the rising edge (`posedge clk`).
- `reset` is active-high and synchronous.
- Reset has priority over enable.
- On a rising edge with reset=1, output register is cleared to 0.
- When reset=0, the registered output captures the Boolean function of enable, input_a and input_b.
- Inputs are assumed stable around the active clock edge (setup/hold requirement).

Important: The supplied CSV has no clock column and cannot prove clock timing or whether reset is synchronous/asynchronous. These are documented assumptions, not source-provided facts.

## 6. Validation
See `validation_results.csv`.
- V01 uses supplied normal case T08.
- V02 is a clearly labeled synthetic missing-input case.
- V03 is a clearly labeled synthetic constraint-violation case (`enable=2`).
- V04 uses supplied reset case T16.

Missing or non-binary inputs are rejected; they are not silently replaced with 0 or 1. The synthetic invalid-input tests validate this input-handling policy, not a physical RTL implementation.

## 7. Reproducibility
1. Keep the original supplied CSV files unchanged.
2. Open `truth_table.csv` and `practice_data_checked.csv` in Excel, LibreOffice Calc or Python.
3. Compare `expected_output` with `observed_output_from_rule` in `practice_data_checked.csv`.
4. Review `validation_results.csv` for expected/observed outcomes and evidence notes.

## 8. Tools and evidence limitations
The supplied records were checked using a deterministic Boolean-rule evaluation. No Verilog simulator, FPGA board or waveform capture was used for these results. Do not describe these results as RTL simulation or hardware testing. A later RTL implementation should be independently tested with a Verilog testbench.

## 9. Limitations
- The dataset only defines binary values for reset, enable, input_a and input_b.
- The dataset does not specify clock frequency, reset duration, setup/hold times, or synchronous versus asynchronous reset.
- The proposed clock/reset behavior must be confirmed against any later task instructions before treating it as a final implementation requirement.
