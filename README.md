# VLSI Design Internship – Task 01: Specify Logic

## 1. Purpose
Specify and validate a fictional digital controller using the supplied synthetic practice data. This is a learning exercise, not a real client or production design.

## 2. Inputs and field meanings
Source: `original_practice-data.csv` (16 records, six fields).
- `case_id`: synthetic identifier; preserve as text.
- `reset`: active-high reset input, binary 0/1.
- `enable`: enable input, binary 0/1.
- `input_a`, `input_b`: binary data inputs, 0/1.
- `expected_output`: supplied expected output, binary 0/1.
The field descriptions are taken from `original_data-dictionary.csv`. No physical units are specified.

## 3. Derived logic
The 16 supplied rows support the Boolean function:
`Y = NOT(reset) AND enable AND input_a AND input_b`
Equivalent: `Y = ~reset · enable · A · B`.
The output is 1 only for reset=0, enable=1, A=1, B=1; otherwise 0.
`truth_table.csv` retains all supplied cases and adds `observed_output` and `validation`.

## 4. Clock/reset assumptions
- Clock is assumed to be a single rising-edge clock.
- Reset is assumed synchronous and active HIGH.
- At a rising edge with reset=1, output is cleared to 0.
- At a rising edge with reset=0, output is assigned `enable AND input_a AND input_b`.
- Inputs are assumed stable around the active clock edge (setup/hold requirements are outside this exercise).
- This is an inferred specification; the CSV does not itself define clock polarity, timing, reset synchrony, or electrical characteristics. Confirm these assumptions with the reviewer before implementation.
- Signals are one-bit binary values. Missing or non-binary values are invalid, not silently converted.

## 5. Validation
See `validation_results.csv`.
- V01: supplied normal case T08; expected 1, observed 1.
- V02: synthetic missing `input_b`; rejected, no output evaluated.
- V03: synthetic out-of-range `input_a=2`; rejected, no output evaluated.
- V04: supplied reset case T16; expected 0, observed 0.
Observed results are from a local software reference model/input validator, not from simulated HDL or physical hardware. Evidence references the row-level results in `truth_table.csv` and documented synthetic validation outcomes.

## 6. Original-to-output workflow
1. Keep the supplied files unchanged as `original_*.csv`.
2. Read the six input fields and their definitions from the data dictionary.
3. Infer the Boolean rule by comparing the 16 supplied input combinations with `expected_output`.
4. Generate `truth_table.csv`, calculate `observed_output`, and compare it against `expected_output`.
5. Run normal, missing-input, and invalid-value validation cases; record expected, observed, pass/fail, and evidence in `validation_results.csv`.
6. Review all outputs and assumptions before any HDL implementation.

## 7. Reproduction
Requirements: Python 3 and pandas.
Run from the folder containing the CSV files:
```python
import pandas as pd
df = pd.read_csv("original_practice-data.csv")
df["observed_output"] = (
    (df["reset"] == 0) &
    (df["enable"] == 1) &
    (df["input_a"] == 1) &
    (df["input_b"] == 1)
).astype(int)
df["validation"] = (df["observed_output"] == df["expected_output"]).map(
    {True: "PASS", False: "FAIL"}
)
df.to_csv("truth_table_reproduced.csv", index=False)
```

## 8. Limitations
- No HDL (Verilog/VHDL), synthesis, timing simulation, FPGA, or silicon validation is included.
- Clock/reset behavior is an explicit design assumption because the supplied CSV contains no clock field or timing specification.
- Synthetic invalid-input tests are added only to demonstrate validation behavior.
- No physical units or electrical limits are provided.
