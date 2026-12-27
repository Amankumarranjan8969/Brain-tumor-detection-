# QNeuroNet — Brain MRI classification research

**Project author: Aman Kumar Ranjan**

This folder contains the audited research notebook and report for four-class brain MRI image classification. Classes are glioma, meningioma, no tumor and pituitary tumor. The work is for research and education and has not been validated for clinical use.

## What is included

- `QNeuroNet_final.ipynb` contains the audit, methods, comparisons, diagrams and plots. Some historical experiments are archived in the notebook and are disabled by default.
- `QNeuroNet_Research_Report.pdf` summarizes the data audit, evaluation, circuit checks and limitations.
- `CHANGES.md` describes the new work and the measured results.

## Main findings

The revised four-qubit variational quantum classifier ensemble classified 241 of 248 reserved images correctly (97.18%). The matched classical ensemble made the same class predictions. The earlier QNeuroNet patch-fusion model classified 216 of 248 correctly (87.10%). The revised result does not establish a quantum accuracy advantage. All circuits were simulated. Patient identifiers were unavailable, so image-level separation cannot establish patient-level independence.

## Running the notebook

Use Python 3.10 or a compatible environment with Jupyter, NumPy, pandas, matplotlib, seaborn, scikit-learn, SciPy, PyTorch, torchvision and PennyLane. Inspect the configuration and data paths in the notebook before running. The MRI dataset, cached features and model checkpoints are excluded from this publication. Obtain the dataset under its applicable terms and configure local paths to reproduce training. Some historical replay cells require additional local checkpoints. Embedded outputs show the recorded experiment and do not imply a fresh run.

## Existing project files

The original dashboard, notebook and repository license remain in the repository root. The audited work is organized in this folder to keep the earlier project available.
