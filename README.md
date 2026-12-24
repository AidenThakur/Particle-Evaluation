# Particle Instability Prediction

Can we predict that a simulated particle will become unstable three time steps before it happens? Work in progress.

## Data

13 simulation runs of 10,000 particles each, about 59 million rows of position, velocity and a stability flag. Run `v2_2` is removed, as the project instructions required. The data came from a shared course drive and is **not included**, so the notebook cannot be run from a fresh clone.

## What the label looks like

In the saved results for run `v2_6`, the unstable rows number exactly 448 time steps x 10,000 particles: every particle is flagged from the same step onward. The flag therefore describes a run at a moment in time, not a single particle.

## Approach

- One row per run and time step, with features summarising all particles (velocity spread and size, how clumped the positions are, and how these changed over 3 steps)
- Label: the run becomes unstable within the next 3 steps
- Whole runs are held out for validation and testing
- Logistic regression, a decision tree and a random forest are compared with a time-only baseline, using average precision

## Status: not yet run on the data

The modelling code was rewritten in December 2026, with help from an AI coding assistant. It has been checked on synthetic data only, so there are **no results to report yet**.

The earlier version reported perfect scores. Those were invalid: it split rows of a single run at random and used time as a feature.

With few unstable runs and only 3 warning steps in each, expect very few positive examples and unstable scores.
