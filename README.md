# B2B purchase-event forecasting

Research code and saved aggregate evidence for shared two-part probabilistic
forecasting of sparse industrial B2B purchase events at 30, 60 and 90 days.

## Download and run

The complete 148-file project is stored in
`b2b-purchase-event-forecasting-code.zip` with its original directory structure.
Download and extract the ZIP before running the code. Do not run scripts from
inside the ZIP. Read the extracted `README.md` for the full method and limits.

1. Extract the ZIP into a new folder.
2. Open a terminal in that folder and run `python verify_release.py`.
3. Install `requirements-analysis.txt` in a suitable Python environment.
4. Run `python reproduce_results.py --out reproduced`, or use the included
   `notebooks/Reproduce_saved_results.ipynb` in Colab on CPU.

This reconstructs saved aggregate results. It is not an independently validated
end-to-end training pipeline. The archival source notebook contains exploratory
and superseded cells: do not use Run all.

## Included

- Benchmark, evaluation and diagnostic source, and source-only notebooks.
- Frozen protocol, model/split configurations and environment records.
- Aggregate results for B2B and supplemental UCI Online Retail II comparisons.
- One unsuccessful additional calibration attempt, including its fixed plan.
- Paper figures, including colour Figures 8-10 generated in Colab.
- File manifest and an integrity-verification script.

Raw transactions, customer/item vocabularies, row-level predictions and trained
weights are not included. The target is recorded purchase-event count, not
physical quantity. Supplemental comparisons are post-hoc; the original frozen
B2B protocol remains unchanged. See the extracted documentation for limitations.

The repository is publicly accessible at
https://github.com/madankukunuri/b2b-purchase-event-forecasting .
The included ZIP was prepared before public release; any private-status notes
inside the archive describe its earlier preparation status.
No reuse licence has yet been selected.
