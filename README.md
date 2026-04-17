# 💤 Sleep Quality Prediction & Health Analysis

> A comprehensive Machine Learning pipeline to analyze and predict sleep quality based on lifestyle habits and health metrics — from deep Exploratory Data Analysis to advanced preprocessing and predictive modeling.

---

## 📂 Project Structure

```
sleep-quality-prediction/
│
├── dataset/
│   ├── Sleep_health_and_lifestyle_dataset.csv   # Original Dataset
│   └── cleaned_sleep_dataset.csv                # Processed & Encoded Data
│
├── notebooks/
│   ├── stage2_eda.ipynb                         # Statistical Analysis & Visuals
│   └── stage3_modeling.ipynb                    # ML Models (In Progress)
│
├── images/                                      # Exported EDA Plots
│   ├── heatmap.png
│   ├── pair_plot.png
│   ├── count_plot.png
│   └── histogram.png
│
└── README.md
```

---

## 📊 Project Overview & Objectives

Poor sleep quality is a modern-day epidemic affecting productivity and mental health. This project leverages the **Sleep Health and Lifestyle Dataset** to:

- 🔍 **Identify Core Drivers** — Determine how stress, physical activity, and BMI impact sleep duration.
- 🧼 **Ensure Data Integrity** — Perform rigorous cleaning and handle categorical variables for ML readiness.
- 🤖 **Build Predictive Models** — Compare classification algorithms to accurately predict sleep quality scores.

---

## 🧹 Data Preprocessing & Feature Engineering

To ensure high model performance, the following steps were meticulously implemented:

| Step | Description |
|------|-------------|
| **Encoding** | One-Hot & Label Encoding for `Occupation`, `BMI Category`, and `Gender` |
| **Normalization** | Min-Max scaling for `Heart Rate` and `Daily Steps` |
| **Outlier Management** | Statistical filtering to ensure robustness against extreme values |

---

## 📈 Exploratory Data Analysis (EDA) Highlights

Visualizations were built using **Seaborn** and **Matplotlib** to extract meaningful insights:

| Analysis Type | Visual Asset | Key Insight |
|---------------|--------------|-------------|
| Feature Correlation | `heatmap.png` | Strong inverse relationship between **Stress Level** and **Sleep Quality** |
| Occupational Impact | `count_plot.png` | Nurses vs. Engineers show distinct sleep disorder patterns |
| Distribution Analysis | `histogram.png` | Age distribution and its effect on sleep consistency |
| Multivariate Analysis | `pair_plot.png` | 3-way interaction between Activity, Daily Steps, and Sleep Duration |

> 📁 All visual assets can be found in the `/images` directory.

---

## 🤖 Machine Learning Roadmap

The project is transitioning from EDA to the full modeling phase. Planned algorithms:

| Status | Model |
|--------|-------|
| ✅ Done | Logistic Regression *(Baseline)* |
| ⏳ Planned | Random Forest Classifier |
| ⏳ Planned | Support Vector Machine (SVM) |
| ⏳ Planned | K-Nearest Neighbors (KNN) |
| ⏳ Planned | Decision Tree Classifier |

> 📏 **Evaluation Metrics:** F1-Score and Precision — chosen to account for potential class imbalance.

---

## 🚀 Tech Stack

| Category | Tools |
|----------|-------|
| **Language** | Python 3.x |
| **Data Manipulation** | Pandas, NumPy |
| **Visualization** | Matplotlib, Seaborn |
| **Machine Learning** | Scikit-Learn |
| **Environment** | Jupyter Notebook, Git |

