# Preprocessing event-based learning analytics for MOOC dropout detection (OULAD)

Code for manuscript JCOMSS-2026-0169.

## Run
1. Download OULAD from https://analyse.kmi.open.ac.uk/open-dataset (the data is not redistributed here).
2. `pip install -r requirements.txt` (tested with Python 3.13; newer scikit-learn releases give slightly different random-forest results).
3. `OULAD_DIR=/path/to/csv jupyter nbconvert --to notebook --execute OULAD_preprocessing_experiments.ipynb`

The notebook runs top to bottom (about 25 minutes on 2 CPU cores) and writes tables and figures to `results/`.

## Imputation
`IMPUTER` selects `median` (used for all reported results), `knn` or `missforest` (MissForest-style iterative random-forest imputation). The day-28 feature matrix has no missing values.

## Contents
Day-28 cohort, duplicate removal and canonical event table, 18 and 26 feature sets, 22 validation checks, configurations A0-A5 with fold-level results, main experiment, Figs. 3-5, and event/graph exports. Run times depend on hardware.
