# AI for Medicine Specialization

This repository tracks my end-to-end journey through the *AI for Medicine* specialization. Each course folder will collect Coursera notebooks, helper utilities, tests, and personal notes that document what I practiced and built.

## Course Progress

### Course 1 – AI for Medical Diagnosis

| Assignment focus | Notebook | Highlights |
| --- | --- | --- |
| Chest X-ray classification | `Diagnosis/W1A1/C1_W1_Assignment.ipynb` | Built data pipelines, addressed class imbalance, fine-tuned a pre-trained CNN, and interpreted predictions with class activation maps. |
| Diagnostic metrics deep dive | `Diagnosis/W2A1/C1_W2_Assignment.ipynb` | Computed a full suite of metrics, explored prevalence effects, generated ROC and PR curves, and calibrated probabilistic outputs. |
| 3D brain tumor segmentation | `Diagnosis/W3A1/C1_W3_Assignment.ipynb` | Processed MRI volumes, implemented Dice-based metrics and loss, trained a 3D U-Net on tumor patches, and assessed segmentation quality. |

**Key learnings**
- Data diligence: Checked for leakage, inspected label balance, and applied class weighting to stabilize training.
- Metric literacy: Implemented sensitivity, specificity, PPV/NPV, F1, ROC AUC, precision-recall curves, and confidence intervals to understand diagnostic trade-offs.
- Volumetric vision: Loaded 3D MRI volumes with NiBabel, engineered tumor patches, and optimized Dice-based objectives for segmentation.
- Clinical interpretability: Paired quantitative metrics with CAMs and overlayed segmentations to communicate model behavior.

### Course 2 – AI for Medical Prognosis *(up next)*
- Build survival models and risk scores.
- Explore Cox proportional hazards, Kaplan-Meier analysis, and calibration for longitudinal outcomes.
- Draft notebooks will live in a future `Prognosis/` directory.

### Course 3 – AI for Medical Treatment *(up next)*
- Develop treatment effect estimators and reinforcement learning policies for personalized care.
- Plan to consolidate experiments under a `Treatment/` directory.

## Certificates

- [x] AI for Medical Diagnosis – `Diagnosis/AI for Medical Diagnosis - Mbebo.pdf`
- [ ] AI for Medical Prognosis (pending)
- [ ] AI for Medical Treatment (pending)

## Repository Roadmap

1. Stand up Prognosis notebooks, utilities, and evaluation scripts once Course 2 begins.
2. Promote shared helpers (data loading, metrics) into a common `lib/` package for reuse across courses.
3. Expand documentation with reflections, experiment logs, and links to blog posts once more artifacts accumulate.
