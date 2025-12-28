# Diabetes classification

Estimate `diagnosed_diabetes` from [Kaggle Playground S5E12](https://www.kaggle.com/competitions/playground-series-s5e12/data).

## Validation

A fixed 20% split (seed 42) is shared by all candidates. Classification splits preserve label proportions. Category codes use training levels only. The winning model is refit on all training rows. Model selection uses this same holdout, so the estimates may be optimistic.

The extended model adds `pulse_pressure=x.systolic_bp-x.diastolic_bp, lipid_ratio=x.ldl_cholesterol/x.hdl_cholesterol.clip(lower=1)` to the original predictors.

Git author and committer dates were reconstructed retrospectively to reflect a 2025 study schedule.
