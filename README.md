# OCTDL DME-vs-Normal Baseline

A small learning project: baseline classification of retinal OCT B-scans (diabetic macular edema vs normal) using the public OCTDL dataset, with patient-level data splitting.

**Author:** Zainab Jaber Hasan Alfdhala

## Important note
This is an image-classification learning exercise. It is **not** a model for predicting treatment response and is **not** a clinical tool. It is a first step toward my planned research on OCT-based prediction of response to subthreshold micropulse laser in DME.

## Data
- Dataset: OCTDL (Kulyabin et al., 2024), CC BY 4.0. Images are not included in this repository.
- Used here via a Kaggle copy of the dataset (uploaded by user Orvile).
- Classes used: DME (147 images, 107 patients) and Normal (332 images, 110 patients).

## Method
- Images converted to grayscale and resized to 64x64.
- 70/30 train/test split **by patient** (GroupShuffleSplit, random_state=42), so no patient appears in both sets. Train: 335 images (151 patients). Test: 144 images (66 patients; 39 DME images).
- Models: Logistic Regression and Random Forest (scikit-learn), with balanced class weights.

## Results (single test split)
| Model | Accuracy | Sensitivity | Specificity | AUC |
|---|---|---|---|---|
| Logistic Regression | 0.764 | 0.590 | 0.829 | 0.731 |
| Random Forest | 0.771 | 0.538 | 0.857 | 0.859 |

## Limitations
- Small sample (66 test patients, 39 DME test images); results are approximate and the difference between models may not be reliable.
- Single split, no cross-validation, no hyperparameter tuning.
- Low-resolution (64x64) images with simple models; sensitivity for DME is modest.
- Dataset is a public convenience collection, not a clinical cohort.

## Planned next steps
- Patient-level cross-validation.
- Higher-resolution images and simple CNN baselines.
- Report confidence intervals.

## Reference
Kulyabin M, Zhdanov A, Nikiforova A, et al. OCTDL: Optical Coherence Tomography Dataset for Image-Based Deep Learning Methods. Scientific Data. 2024;11:365. https://doi.org/10.1038/s41597-024-03182-7

Notebook: `octdl_dme_baseline.ipynb`
