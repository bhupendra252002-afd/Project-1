# Heart Failure 30-Day Readmission Prediction

## Project Overview

This project uses machine learning classification techniques to predict whether a heart failure patient is likely to be readmitted to the hospital within 30 days.

The objective is to explore patient-related features, preprocess the dataset, train multiple classification models, compare their performance, and identify the best-performing model.

This project was developed as part of the **3Skill Internship – Month 1 Project**.

## Objectives

- Explore and understand the heart failure patient dataset.
- Perform data cleaning and preprocessing.
- Identify relevant numerical and categorical features.
- Train and evaluate three machine learning classification algorithms.
- Compare model performance using multiple evaluation metrics.
- Perform hyperparameter tuning using GridSearchCV.
- Select the best-performing model based on evaluation results.

## Dataset Information

- **Dataset file:** `dataset_12000_records.csv`
- **Total records:** 12,000
- **Original columns:** 38
- **Predictor features used:** 34
- **Target variable:** `Readmitted_30_Days`

### Target Variable Distribution

| Class | Description | Records | Percentage |
|---|---|---:|---:|
| 0 | Not Readmitted | 8,400 | 70% |
| 1 | Readmitted | 3,600 | 30% |

The target variable represents whether a patient was readmitted within 30 days.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Visual Studio Code
- Git and GitHub

## Machine Learning Models

Three classification algorithms were implemented:

1. **Logistic Regression** – A supervised classification algorithm used as a baseline model.
2. **K-Nearest Neighbors (KNN)** – A distance-based classification algorithm.
3. **Decision Tree Classifier** – A tree-based classification algorithm.

### Data Preprocessing

The following preprocessing techniques were applied:

- Removed irrelevant identifier and derived columns.
- Identified numerical and categorical features.
- Applied StandardScaler to numerical features for Logistic Regression and KNN.
- Applied OneHotEncoder to categorical features.
- Used an 80:20 stratified train-test split.
- Implemented preprocessing through Scikit-learn pipelines to prevent data leakage.

## Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix
- ROC Curve

### Baseline Model Performance

| Evaluation Metric | Logistic Regression | KNN | Decision Tree |
|---|---:|---:|---:|
| Accuracy | 89.50% | 84.17% | 83.75% |
| Precision | 85.24% | 82.32% | 75.86% |
| Recall | 78.61% | 60.14% | 67.22% |
| F1-score | 81.79% | 69.50% | 71.28% |
| ROC-AUC | 95.62% | 88.78% | 87.81% |

### Hyperparameter Tuning

GridSearchCV with 5-fold cross-validation was used to tune Logistic Regression and KNN.

- **Logistic Regression:** Best regularization parameter C = 0.1.
- **KNN:** Best number of neighbors K = 15.

The tuned KNN model improved its ROC-AUC from 88.78% to 91.78%. However, Logistic Regression maintained the strongest overall test performance.

## Final Model Selection

**Selected Model: Logistic Regression (Baseline)**

The baseline Logistic Regression model achieved the best overall performance among the evaluated models.

| Metric | Result |
|---|---:|
| Accuracy | 89.50% |
| Precision | 85.24% |
| Recall | 78.61% |
| F1-score | 81.79% |
| ROC-AUC | 95.62% |

The model was selected because it achieved the highest results across all five baseline evaluation metrics and showed consistent training and testing accuracy.

## Project Structure

```text
Project 1/
│
├── data/
│   └── dataset_12000_records.csv
│
├── notebook/
│   └── heart_failure_analysis.ipynb
│
├── .venv/
│
├── requirements.txt
│
└── README.md
```

## How to Run the Project

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

### 2. Navigate to the project folder

```bash
cd "Project 1"
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the virtual environment

Windows:

```bash
.venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Open the project in VS Code

```bash
code .
```

Open `notebook/heart_failure_analysis.ipynb`, select the project's Python virtual environment as the Jupyter kernel, and run all cells.

## Key Findings

- Logistic Regression achieved the highest baseline test accuracy and ROC-AUC.
- KNN performance improved after hyperparameter tuning, particularly in precision and ROC-AUC.
- Decision Tree showed a larger training-testing performance gap than the other baseline models.
- Recall is an important metric for this healthcare prediction problem because false negatives may result in high-risk patients not being identified.

## Limitations

- The model has been evaluated using a single dataset and requires independent validation.
- False positives and false negatives may have significant practical consequences.
- Feature availability must be checked against the intended prediction time to avoid data leakage.
- The model should not replace professional medical judgement.

## Future Improvements

- Validate the models using independent hospital datasets.
- Experiment with additional classification algorithms.
- Perform further feature selection and engineering.
- Investigate classification threshold optimization to improve recall.
- Evaluate model calibration and practical clinical usefulness.

## Disclaimer

This project is an educational machine learning research project. Its predictions are not intended for medical diagnosis, treatment decisions, or replacement of healthcare professionals.

---

**Project:** Heart Failure 30-Day Readmission Prediction  
**Internship:** 3Skill – Month 1  
**Primary Language:** Python
