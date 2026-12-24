<div align="center">

# Road Collision Severity Prediction

### CatBoost · Leakage-Aware Evaluation · Imbalanced Classification

<p>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/CatBoost-Classifier-FF6600?style=for-the-badge" alt="CatBoost">
  <img src="https://img.shields.io/badge/Evaluation-Revalidated-F2B84B?style=for-the-badge" alt="Evaluation revalidated">
</p>

[View the source notebook](Notebook/road_collisions_model.ipynb) · [Dataset source](https://drive.google.com/file/d/1r8EhD7sdkFjap78wLj76f8t2fTuN6owZ/view?usp=sharing)

**A machine-learning study of UK road-collision severity using pre-event road, environment, location, and time features.**

</div>

---

## Project overview

This project explores UK road-collision records and trains a multi-class CatBoost classifier for collision severity. The workflow covers data validation, exploratory analysis, feature engineering, model training, validation, and held-out evaluation.

A review identified a target-derived feature, `enhanced_severity_collision`, that must not be available to the model. The model was retrained without that field. The revised experiment also excludes post-event information such as casualty count and police attendance, and keeps the test partition out of early stopping.

## Target definition

The source uses the UK STATS19 severity coding:

| Target value | Meaning |
|---:|---|
| 1 | Fatal |
| 2 | Serious |
| 3 | Slight |

These are the labels used in the retrained model and all metrics below. The former README description of class 0 as "Minor" was incorrect.

## Dataset and split

| Property | Value |
|---|---:|
| Valid labelled records | 46,707 |
| Fatal (1) | 685 |
| Serious (2) | 10,912 |
| Slight (3) | 35,110 |
| Training rows | 32,694 (70%) |
| Validation rows | 7,006 (15%) |
| Held-out test rows | 7,007 (15%) |
| Random seed | 42 |

The majority class is **Slight**. A simple baseline that always predicts Slight therefore achieves **75.17% test accuracy**. This baseline is important context: accuracy alone is not sufficient for this imbalanced problem.

## Leakage controls

The model feature set excludes:

- `enhanced_severity_collision` — an alternative severity measure derived from the same collision outcome.
- `number_of_casualties` and `did_police_officer_attend_scene_of_collision` — post-event information that would not be available for a pre-event / scene-level risk estimate.
- Record identifiers and unused location/status fields.

Date and time are converted into calendar features. CatBoost receives categorical fields natively. No scaler is fitted before the train/validation/test split. The validation set is used for early stopping; the test set is used only for the final evaluation.

## Retrained model

**CatBoostClassifier**

| Setting | Value |
|---|---:|
| Configured iterations | 1,200 |
| Best iteration | 200 |
| Learning rate | 0.04 |
| Depth | 7 |
| Class weighting | Balanced |
| Early stopping | 120 rounds |
| Feature columns | 26 |

## Held-out test results


| Metric | Always predict Slight baseline | Retrained CatBoost |
|---|---:|---:|
| Accuracy | **75.17%** | **51.78%** |
| Macro F1 | 28.61% | **36.90%** |
| Weighted F1 | **64.51%** | 58.42% |

The classifier improves Macro F1 over the majority-class baseline, but its accuracy and Weighted F1 are lower. Fatal-class precision is particularly weak. **This model is an experimental baseline, not a validated road-safety decision system and not ready for operational use.**

### Per-class metrics

| Class | Precision | Recall | F1 | Test support |
|---|---:|---:|---:|---:|
| Fatal (1) | 4.09% | 55.34% | 7.62% | 103 |
| Serious (2) | 31.98% | 43.92% | 37.01% | 1,637 |
| Slight (3) | 84.73% | 54.15% | 66.07% | 5,267 |

### Confusion matrix

Rows are actual classes; columns are predicted classes. Ordering is Fatal, Serious, Slight.

| Actual \ Predicted | Fatal | Serious | Slight |
|---|---:|---:|---:|
| Fatal | 57 | 31 | 15 |
| Serious | 419 | 719 | 499 |
| Slight | 917 | 1,498 | 2,852 |

## Reproduce the analysis

```bash
git clone https://github.com/Saadawy-AI/Road-Collisions-ML.git
cd Road-Collisions-ML
pip install -r requirements.txt
```

Download the [dataset CSV](https://drive.google.com/file/d/1r8EhD7sdkFjap78wLj76f8t2fTuN6owZ/view?usp=sharing), place it in the notebook's expected data location, and run the cells in `Notebook/road_collisions_model.ipynb` from top to bottom.

## Deployment status

The previously published Streamlit demo has **not** been confirmed as rebuilt with this leakage-free model, so it is intentionally not linked as a current prediction service. The repository publishes the corrected experiment and its honest test results; a new app release should follow only after a fresh model artifact and UI validation.

## Technology

Python · Pandas · NumPy · CatBoost · scikit-learn · Matplotlib · Seaborn · Jupyter Notebook

## Author

**Muhammad Mostafa Saadawy**  
[GitHub](https://github.com/Saadawy-AI) · [LinkedIn](https://www.linkedin.com/in/muhammad-saadawy/) · [Portfolio](https://saadawy-portfolio.vercel.app/)
