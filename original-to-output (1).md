# Original-to-output workflow

1. Start with `input/practice-data.csv` (24 synthetic records and six original fields).
2. Read the field definitions in `input/data-dictionary.csv`.
3. Run `simulator.py` locally with Python 3.
4. Validate required fields, ISO timestamps, numeric values, non-negative constraints, and allowed status values.
5. Calculate threshold state for each row: `value > threshold` gives `ALERT`; otherwise `NORMAL`.
6. Preserve the six original fields and append `simulated_read`, `threshold_state`, and `threshold_message`.
7. Save the result as `output/sensor-simulation-output.csv`.
8. Run the normal, empty-input, and negative-value test cases. Record expected and observed results in `validation/validation-template.csv`; console evidence is in `evidence/validation-run.log`.

No supplied input fields are silently replaced. The two extra test fixtures are synthetic and clearly labeled.
