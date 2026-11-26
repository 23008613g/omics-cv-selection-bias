# Omics CV selection bias

**Code and derived records for:**

*Selecting omics features before cross-validation makes noise look like signal: evidence from over 1,000 public datasets*

Paired cross-validation audits for supervised feature selection and projection,
with code and derived records from a benchmark of 1,086 public omics datasets.
The software compares pre-split and fold-contained evaluation and tests each
protocol against its own full-pipeline permutation null.

Author: **Cheng Zhang**, School of Chinese Medicine, The University of Hong Kong.
Contact: zttzc@hku.hk.

Version 1.0.0 · Archived copy: [doi:10.5281/zenodo.24546019](https://doi.org/10.5281/zenodo.24546019) ·
[Citation](CITATION.cff)

## Install and run

Python 3.14.3 and the versions in `requirements-reproduction.txt` were used for
the recorded results and the release checks. From the repository root:

```sh
python -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements-reproduction.txt
python -m pip install --no-deps -e manuscript_B/patterns_submission/tool
python -m pytest manuscript_B/patterns_submission/tool/tests -q
python manuscript_B/patterns_submission/tool/examples/example_synthetic.py
python reproduce_summaries.py
```

The example generates simulated noise and weak-signal datasets.
`reproduce_summaries.py` rebuilds nine sets of numerical summaries from the
included records and compares them with the stored values at a tolerance of
1e-10. It works in a temporary copy, preserving the archived records.

## Contents

- `manuscript_B/patterns_submission/tool/`: installable software (presplit-audit), tests, a synthetic example and risk lookup data.
- `mtbls_screen/`: formal evaluator (`benchmark_v4/`) and source-repository loaders, with historical source hashes and release-path mappings.
- `manuscript_B/Formal_Public_Deposit_v3/tables/`: selected derived benchmark tables; the feature-stability CSV is gzip-compressed.
- `manuscript_B/patterns_submission/{analyses,validation,reserve,rereview}/`: analysis scripts and derived records.
- `manuscript_B/patterns_submission/figures/source_data/`: numerical source data for the figures.
- `manuscript_B/benchmark_analyses/control_arm/`: code and records for additional benchmark analyses.

Directory names are historical working names. They are kept so that the
recorded paths, source hashes and checks still apply.

The repository contains the code and the derived records needed to reproduce
the numerical summaries reported in the manuscript. The records include
dataset-level and sample-level derived records, including source-repository
sample identifiers used for duplicate grouping.

## Records not included

The per-dataset benchmark checkpoints (fold-level predictions and
per-permutation records) for the 1,102 qualifying datasets, 1,086 of which
entered the analysis, are not included. Two optional checks need them:
`reproduce_summaries.py --with-full-checkpoints`, which compares five and ten
outer folds across all analyzed datasets, and
`manuscript_B/patterns_submission/validation/validate_against_formal.py`, which
reruns the exact-reproduction check of presplit-audit. Both read the
checkpoints from the directory named in `PRESPLIT_FORMAL_DEPOSIT`. The
checkpoints are available from the author on request.

A new model-training run requires the source matrices and repository catalogue
caches under their original terms. These third-party matrices are obtained from
the source repositories. The optional Parquet aggregation path requires
`pyarrow`; release verification uses the CSV path. The default checks run
offline; `requests` is used by the loaders.

## Checks

These checks were run on release 1.0.0 with Python 3.14.3 and the pinned
versions, with `manuscript_B/patterns_submission/tool/src` and `mtbls_screen`
on `PYTHONPATH`:

- `python -m pytest manuscript_B/patterns_submission/tool/tests -q`: 21 passed.
- `python -m pytest tests/test_release_paths.py mtbls_screen/benchmark_v4/tests manuscript_B/patterns_submission/reserve/tests -q -k "not full_local_scaffold_has_exactly_one_row_per_benchmark_dataset and not generic_evaluator_reproduces_the_formal_values_on_a_real_dataset and not genus_counts_sum_the_named_otus"`:
  85 passed, 3 deselected. The three deselected tests need source matrices that are not distributed.
- `python reproduce_summaries.py`: all nine numerical summaries reproduced.

## Licence and citation

Software: BSD 3-Clause (`LICENSE`). Author-generated derived data and results:
CC BY 4.0 (`DATA_LICENSE`). Third-party source metadata retain their original
terms. Please cite the archived release:

Zhang C. Omics CV selection bias: code and derived records (version 1.0.0).
Zenodo, 2026. https://doi.org/10.5281/zenodo.24546019

`CITATION.cff` gives the same citation in machine-readable form.
