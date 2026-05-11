# MRTB1123 2025/26 Semester 2

## Scope

This repository is a handover package for the CRISP-DM notebook workflow on the thyroid ANN dataset.

Included notebooks:

1. `notebooks/01_business_understanding.ipynb`
2. `notebooks/02_data_understanding.ipynb`
3. `notebooks/03_data_preparation.ipynb`
4. `notebooks/04_modeling.ipynb`

Notebook 4 currently contains the handover note and the modelling boundary from Phase 3. Team members should continue building the actual modelling steps from there.

Important handover rule:

- Phase 1 should be the single place where the dataset is acquired from the UCI source and checked.
- Phase 2, Phase 3, and later phases should reuse that loaded data or its persisted outputs rather than repeating the acquisition step.

## Expected Repository Structure

Use this structure after cloning the repository:

```text
MRTB1123_202526_2/
├── README.md
├── notebooks/
│   ├── 01_business_understanding.ipynb
│   ├── 02_data_understanding.ipynb
│   ├── 03_data_preparation.ipynb
│   └── 04_modeling.ipynb
└── thyroid+disease/
    └── generated or cached dataset assets from Phase 1
```

The `thyroid+disease` folder in this handover repo should be treated as the location where Phase 1 stores or refreshes reusable dataset assets after downloading from UCI.

## Environment

Recommended Python packages:

- `pandas`
- `scikit-learn`
- `matplotlib`
- `seaborn`
- `jupyter`

## How To Proceed

1. Clone the repository.
2. Run Notebook 1 first, because Phase 1 is the intended entry point for loading the thyroid data from the UCI source.
3. Make sure Phase 1 saves the reusable dataset artifacts needed by later phases.
4. Open the notebooks in order from Phase 2 to Phase 4.
5. Review Notebook 4 Cell 1 before adding any modelling code.
6. Continue Phase 4 by training models with `X_train_prepared`, `X_test_prepared`, `y_train`, and `y_test`.

## Current Phase Status

Phase 1:
Business understanding notebook prepared. In the handover design, this phase should also become the single place where the dataset is fetched from UCI and validated.

Phase 2:
Data understanding notebook prepared using the original UCI ANN split.

Phase 3:
Data preparation notebook prepared. It preserves the train-test boundary and produces both raw and standardized modelling inputs.

Phase 4:
Notebook created with handover notes only. Model training, tuning, comparison, and interpretation still need to be implemented.

## Phase 4 Rules

When continuing Notebook 4, keep these rules unchanged:

1. Do not recombine the original training and testing files for fitting.
2. Use `X_train_prepared` and `X_test_prepared` for KNN and SVM.
3. Do not fit preprocessing steps on the test set.
4. Use the test set only for final evaluation, not for tuning.

## Recommended Next Steps For The Team

1. Refactor Notebook 1 so it performs the UCI download and writes the reusable dataset assets for the later phases.
2. Align Notebook 2, Notebook 3, and Notebook 4 so they consume the persisted outputs from Phase 1 instead of repeating data acquisition.
3. In Notebook 4, load or recreate the prepared Phase 3 outputs in a controlled way before training models.
4. Implement KNN and SVM first, because the Phase 3 scaling step was prepared for those models.
5. Compare models using metrics beyond accuracy because the target classes are imbalanced.
6. Keep a short modelling summary in markdown after each major code block so the notebook remains presentation-ready.

## Suggested Ownership Handover

If another member continues the work, they should start from Notebook 4 and confirm four things first:

1. Phase 1 has already generated or verified the dataset assets needed by the later notebooks
2. the environment has the required packages installed
3. the train-test boundary from Phase 3 is preserved exactly
4. Phase 1 remains the only notebook responsible for UCI data acquisition

After that, the next implementation task is to build the Phase 4 setup cell and then train the first baseline model.