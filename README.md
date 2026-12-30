# Simulated Sensor Monitor Firmware

## Purpose
This project implements a local **simulated** sensor read and threshold-state workflow using fictional practice data. It does not connect to physical sensors, production systems, or real accounts.

## Files
- `simulator.py` — Python simulator source code.
- `input/practice-data.csv` — supplied 24-row synthetic practice input.
- `input/data-dictionary.csv` — field meanings and units/constraints.
- `output/sensor-simulation-output.csv` — generated working output.
- `validation/validation-template.csv` — completed expected/observed test record.
- `validation/empty-input.csv` — header-only empty-input test fixture.
- `validation/invalid-negative-value.csv` — clearly labeled synthetic constraint test.
- `evidence/validation-run.log` — captured console evidence.
- `workflow/original-to-output.md` — processing workflow.

## Logic and decisions
1. Read each CSV row as one simulated sensor sample.
2. Preserve all six original input fields.
3. Parse `value` and `threshold` as numeric values.
4. If `value > threshold`, set `threshold_state` to `ALERT`; otherwise set it to `NORMAL`.
5. Add `simulated_read`, `threshold_state`, and `threshold_message` to the output.
6. Reject missing required fields, invalid timestamps, non-numeric readings, negative values/thresholds, and unsupported status values.

The source `status` field is preserved as input metadata; it does not override the computed threshold state. Equality (`value == threshold`) is considered `NORMAL`.

## Setup and run
Requirement: Python 3.8 or newer. No third-party packages are required.

From the project folder, run:

```bash
python simulator.py
```

Optional paths:

```bash
python simulator.py --input input/practice-data.csv --output output/sensor-simulation-output.csv
```

## Validation summary
- T01 normal input: 24 records processed; ALERT=13, NORMAL=11.
- T02 empty input: handled with a `NO DATA` message and no output file.
- T03 negative value: rejected with a clear constraint error (exit code 2).

See `validation/validation-template.csv` and `evidence/validation-run.log`.

## Assumptions and limitations
- Practice values are fictional. The data dictionary does not provide physical units, so no unit is invented.
- `value` and `threshold` are expected to use the same unit for a given sample.
- Threshold comparison is strictly greater-than; equality is NORMAL.
- The simulator models CSV records, not real-time hardware sampling, timing, interrupts, calibration, sensor faults, or embedded-device behavior.
- The input `status` is preserved and validated against `open`, `pending`, and `closed`; it is not used to calculate ALERT/NORMAL.
