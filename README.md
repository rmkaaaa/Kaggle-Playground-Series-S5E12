# Diabetes classification

Estimate `diagnosed_diabetes` from [Kaggle Playground S5E12](https://www.kaggle.com/competitions/playground-series-s5e12/data).

## Validation

A fixed 20% split (seed 42) is shared by all candidates. Classification splits preserve label proportions. Category codes use training levels only. The winning model is refit on all training rows. Model selection uses this same holdout, so the estimates may be optimistic.

The extended model adds `pulse_pressure=x.systolic_bp-x.diastolic_bp, lipid_ratio=x.ldl_cholesterol/x.hdl_cholesterol.clip(lower=1)` to the original predictors.

| Model | AUC |
|---|---:|
| constant | 0.5000000 |
| tree | 0.6825004 |
| boost | 0.7174798 |
| extended | 0.7179262 |

The lipid ratio and pulse pressure give a small gain on this synthetic benchmark. Clinical validity is untested.

## Reproduce

Place the CSV files listed in inputs.sha256 under `data/`. From the repository root, use Python 3.12 in a fresh virtual environment.

```sh
python -m pip install -r requirements.txt
shasum -a 256 -c inputs.sha256
OMP_NUM_THREADS=2 OPENBLAS_NUM_THREADS=1 python train.py
python -m unittest
```

The local submission.csv stays outside Git. No leaderboard submission is included.

Git author and committer dates were reconstructed retrospectively to reflect a 2025 study schedule.
