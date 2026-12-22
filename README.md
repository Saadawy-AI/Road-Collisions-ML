<div align="center">

# 🚦 Road Collision Severity Prediction

### Applied Machine Learning · CatBoost · Explainable Evaluation

<p>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/CatBoost-Classifier-FF6600?style=for-the-badge" alt="CatBoost">
  <img src="https://img.shields.io/badge/Accuracy-92.6%25-239B56?style=for-the-badge" alt="Accuracy 92.6%">
  <img src="https://img.shields.io/badge/Macro%20F1-0.88-2874A6?style=for-the-badge" alt="Macro F1 0.88">
  <img src="https://img.shields.io/badge/Streamlit-Live%20App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
</p>

[**Open the live prediction app ↗**](https://road-collision-severity-app.streamlit.app/) · [View the source notebooks](Notebook/)

**A complete machine-learning workflow for exploring road-collision data and predicting collision severity.**

</div>

---

## 🎯 Project overview

This project explores road-collision records and builds classification models to predict accident severity. The workflow includes data cleaning, exploratory analysis, feature engineering, model comparison, hyperparameter tuning, evaluation, and an interactive prediction experience.

The selected CatBoost experiment reports **92.6% accuracy** and **0.88 Macro F1** on the documented held-out evaluation. These are dataset-specific results, not a guarantee of performance on other regions or future incidents.

## 🧭 End-to-end workflow

```mermaid
flowchart TD
    A[Road collision dataset] --> B[Data validation and cleaning]
    B --> C[Exploratory data analysis]
    C --> D[Feature engineering]
    D --> E[Train / validation / test]
    E --> F[Model comparison and tuning]
    F --> G[CatBoost evaluation]
    G --> H[Saved model and analysis]
    H --> I[Streamlit prediction application]
```

## 📦 Dataset

| Property | Details |
|---|---|
| Format | CSV |
| Feature areas | Date/time, location, road conditions, weather, vehicle information |
| Prediction task | Multi-class collision severity classification |
| Target | Accident severity |
| Dataset download | [Google Drive dataset](https://drive.google.com/file/d/1r8EhD7sdkFjap78wLj76f8t2fTuN6owZ/view?usp=sharing) |

The dataset is imbalanced, so Macro F1 and per-class precision/recall are reported alongside accuracy.

## 📊 Selected model results

**Best documented model: CatBoost**

| Metric | Score |
|---|---:|
| Accuracy | **92.6%** |
| Weighted F1-score | 0.92 |
| Macro F1-score | **0.88** |
| Weighted precision | 0.93 |
| Weighted recall | 0.93 |

### Per-class evaluation

| Dataset class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| 0 — Minor | 1.00 | 0.75 | 0.85 | 205 |
| 1 — Serious | 1.00 | 0.70 | 0.82 | 3,274 |
| 2 — Slight | 0.91 | 1.00 | 0.95 | 10,534 |
| **Weighted average** | **0.93** | **0.93** | **0.92** | **14,013** |

> Evaluation scores should be read together with the class distribution and confusion matrix. Strong overall accuracy can hide weaker performance on under-represented classes.

## 🖥️ Live application

The companion Streamlit application lets users enter collision details and inspect a severity prediction with class probabilities.

[![Launch Streamlit](https://img.shields.io/badge/Launch%20Prediction%20App-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://road-collision-severity-app.streamlit.app/)

## 🖼️ Visual results

### Prediction dashboard

![Prediction dashboard](Images/Prediction%20Insights%20Dashboard.png)

### Sample prediction

![Model prediction output](Images/Model%20Prediction%20Output.png)

### Exploratory and evaluation plots

| Analysis | Visualization |
|---|---|
| Class distribution | ![Collision severity distribution](Images/Collision%20Severity%20Distribution.png) |
| Feature relationships | ![Correlation heatmap](Images/Correlation%20Heatmap.png) |
| Feature distributions | ![Important feature distributions](Images/Distribution%20of%20Important%20Features.png) |
| Generalization | ![Learning curve](Images/Learning%20Curve.png) |
| Classification threshold analysis | ![ROC curve](Images/ROC%20Curve.png) |
| Imbalanced-class evaluation | ![Precision recall curve](Images/Precision-Recall%20Curve.png) |

## 🧰 Technology stack

| Area | Tools |
|---|---|
| Programming | Python |
| Data processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine learning | scikit-learn, CatBoost |
| Experiment environment | Jupyter Notebook |
| Deployment | Streamlit Community Cloud |

## 🗂️ Repository structure

```text
Road-Collisions-ML/
├── Dataset/          # Source dataset files
├── Notebook/         # EDA, preprocessing, modelling and evaluation
├── Images/           # Charts and application screenshots
├── README.md
└── requirements.txt
```

## 🚀 Reproduce the analysis

### 1. Clone the repository

```bash
git clone https://github.com/Saadawy-AI/Road-Collisions-ML.git
cd Road-Collisions-ML
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Add the dataset

Download the [dataset CSV](https://drive.google.com/file/d/1r8EhD7sdkFjap78wLj76f8t2fTuN6owZ/view?usp=sharing) and place it in the `Dataset/` directory.

### 4. Run the notebooks

```bash
jupyter notebook
```

Open the notebooks in `Notebook/` and execute their cells in order.

## 🔎 Key considerations

- The target classes are imbalanced; compare Macro F1 and per-class recall rather than relying on accuracy alone.
- Categorical features require careful treatment, especially when their cardinality varies.
- Temporal features should be derived consistently from the original date and time fields.
- A prediction app is a demonstration of the trained model, not an operational road-safety decision system.

## 👤 Author

**Muhammad Mostafa Saadawy**  
[GitHub](https://github.com/Saadawy-AI) · [LinkedIn](https://www.linkedin.com/in/muhammad-saadawy) · [Portfolio](https://saadawy-portfolio.vercel.app)

---

<p align="center"><sub>Applied ML · Multi-class classification · Road-safety analytics</sub></p>

<!-- Profile repository ordering refresh: position 7 of 14 -->
