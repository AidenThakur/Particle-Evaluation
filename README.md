# Particle Instability Prediction

Can we predict that a simulated particle will become unstable three time steps before it happens? Work in progress.

## Data

13 simulation runs of 10,000 particles each, about 59 million rows of position, velocity and a stability flag. Run `v2_2` is removed, as the project instructions required. The data came from a shared course drive and is **not included**, so the notebook cannot be run from a fresh clone.

## Approach

- Label each row with the stability flag three steps ahead
- Features: position, velocity, time since start, change in velocity
- Model: depth-4 decision tree on one run (`v2_6`)

## Results are not yet valid

The notebook reports perfect scores. Do not rely on them:

- Rows from the same particles and run are split at random into train and test, so information leaks between them.
- Time since start is a feature and may give the answer away.
- The hard-coded run list contains `v1_6`, which is not among the runs, and leaves out `v0_8`.
- The ROC cell uses `y_proba` but defines `y_pr`.
- The aggregated confusion matrix is three times the test set, and the code that builds it is not in the notebook.

## Next steps

1. Hold out whole runs for testing
2. Compare against a baseline that uses only time
3. Report precision and recall on the held-out runs
