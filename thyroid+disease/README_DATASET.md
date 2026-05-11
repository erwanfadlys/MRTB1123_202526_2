# Dataset Handover Note

Target workflow for this repository:

1. Phase 1 downloads the thyroid ANN dataset from the UCI source.
2. Phase 1 validates the required files or tables.
3. Phase 1 stores reusable dataset assets in this folder if local persistence is needed.
4. Phase 2, Phase 3, and Phase 4 reuse those saved assets instead of repeating the download step.

If the team keeps the original ANN file structure, the key files to preserve here are:

1. `ann-train.data`
2. `ann-test.data`
3. `ann-thyroid.names`
4. `ann-Readme`
5. `thyroid.theory`

Recommended implementation rule:

Keep UCI acquisition in Phase 1 only. Later notebooks should read the persisted data produced or verified by Phase 1.