# SWYNEX - Task 3: Simulate Testbench (Digital Controller)

## Project Overview
Simulated and verified the combinational Digital Controller testbench against all 16 test cases from `practice-data (2).csv` using Icarus Verilog 12.0 on EDA Playground.

## Simulation Logic & Results
- **Logic:** `out = (~reset) & enable & input_a & input_b`
- **Results:** All 16 test cases (T01–T16) passed (`PASS`).
  - Only **T08** (`reset=0, enable=1, input_a=1, input_b=1`) outputs `1`.
  - All other 15 cases output `0` (including T09–T16 when `reset=1`).

## Assumptions & Limitations
- **Assumptions:** Purely combinational behavior modeled directly from the supplied 16-row synthetic dataset.
- **Limitations:** No clock, sequential registers, or propagation delay modeling included in the testbench.

## Validation & Evidence
- Simulation Log: `T01` to `T16` all `PASS`
- Waveform screenshot: EPWave showing `out=1` at `i=7` (T08, 70ns–80ns)
- Validation summary: `validation-template (2).csv`
