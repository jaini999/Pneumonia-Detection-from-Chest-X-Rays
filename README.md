# DAViT: Domain-Adapted Vision Transformer for Pediatric Pneumonia Detection

This repository contains our Computer Vision course project on automated pediatric pneumonia detection from chest X-ray images using a hybrid **DINOv2 + CNN** architecture with **EMA stabilization** and a **freeze-unfreeze training schedule**.

## Authors
- Rishabh Jaini
- Sanav Philip Mathew

## Project Highlights
- Hybrid architecture combining transformer-level global context with CNN-based local refinement.
- Two-phase optimization (frozen backbone, then selective unfreezing) for stable fine-tuning.
- Exponential Moving Average (EMA) model tracking for more reliable validation/test performance.
- Explainability through Grad-CAM overlays for clinical interpretability.

## Dataset
- **Source**: [Chest X-Ray Images (Pneumonia) - Kaggle](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia)
- **Total images**: 5,856 pediatric chest X-rays
- **Evaluation split used in experiments**:
  - Train: 4,695
  - Validation: 521
  - Test: 624

## Proposed Pipeline
1. Radiology-informed preprocessing (normalization, CLAHE, controlled augmentation).
2. DINOv2 feature extraction for global semantic context.
3. CNN refinement block for localized texture cues.
4. Fusion head and binary classification output.
5. EMA-based checkpointing and staged training for stability.

## Final Test Performance
| Metric | Value |
|---|---:|
| Accuracy | **95.83%** |
| AUC-ROC | **0.9896** |
| F1-score | **0.9671** |
| Precision (Pneumonia) | **0.95** |
| Recall (Pneumonia) | **0.98** |
| False Positives | 19 |
| False Negatives | 7 |
| ECE | 0.021 |
| Brier Score | 0.032 |

## Graphs and Visual Results
### Confusion Matrix
![Confusion Matrix](CV_project/cm.png)

### ROC Curve
![ROC Curve](CV_project/roc.png)

### Precision-Recall Curve
![Precision-Recall Curve](CV_project/precision.png)

### Training Curves
![Training vs Validation Loss](CV_project/trainingvsval.png)
![Training Accuracy](CV_project/train_acc.png)
![Training AUC](CV_project/train_auc.png)

### Calibration / Reliability
![Calibration Diagram](CV_project/cal.png)

### Explainability (Grad-CAM)
![Grad-CAM](CV_project/gradcam.png)

### Error Taxonomy Visualization
![Error Map](CV_project/errormap.png)

## Repository Structure
- `cv_final_3.ipynb`: Main experimentation notebook (sanitized outputs).
- `CV_ResearchPprFinal.pdf`: Final research report.
- `CV_project/main.tex`: LaTeX source of report.
- `CV_project/references.bib`: Bibliography file.
- `CV_project/*.png`: Graphs and analysis figures used in the report.

## Reproducibility
The notebook includes code to:
- install dependencies,
- download data from Kaggle,
- train the hybrid model,
- evaluate metrics,
- generate plots and Grad-CAM visualizations.

> Note: You must configure your own Kaggle API credentials locally before dataset download.

## Citation
If you use this project, please cite/report:
- `CV_ResearchPprFinal.pdf`
- DINOv2 and related baseline papers listed in `CV_project/references.bib`.
