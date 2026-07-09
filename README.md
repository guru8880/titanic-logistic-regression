# Titanic Survival Prediction

A reproducible binary-classification notebook that predicts passenger survival with a scikit-learn preprocessing and Logistic Regression pipeline.

## Overview

The project uses the Kaggle Titanic dataset to demonstrate data exploration, missing-value handling, categorical encoding, feature scaling, model training, and evaluation.

## Pipeline

```mermaid
flowchart LR
    A[Passenger data] --> B[Impute missing values]
    B --> C[Encode and scale features]
    C --> D[Logistic Regression]
    D --> E[Accuracy and classification report]
    E --> F[Confusion matrix and ROC curve]
```

## Features

- numerical and categorical preprocessing with `ColumnTransformer`
- median and most-frequent imputation
- one-hot encoding
- numerical scaling
- Logistic Regression classification
- persisted end-to-end model pipeline

## Results

The saved notebook run reports:

| Metric | Value |
|---|---:|
| Test accuracy | 80.4% |
| ROC AUC | calculated in notebook |

The notebook also displays a classification report, confusion matrix, and ROC curve.

## Outputs

- `titanic_logreg.joblib`
- evaluation visualizations
- predictions from the fitted pipeline

## Tech Stack

- Python
- Pandas and NumPy
- scikit-learn
- Matplotlib and Seaborn
- Joblib
- JupyterLab

## Project Structure

```text
.
|-- titanic_logreg.ipynb
|-- data/
|   |-- train.csv
|   |-- test.csv
|   `-- gender_submission.csv
|-- requirements.txt
`-- README.md
```

## Installation and Usage

```bash
git clone https://github.com/guru8880/titanic-logistic-regression.git
cd titanic-logistic-regression
python -m venv venv
```

```bash
# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate
```

```bash
pip install -r requirements.txt
jupyter lab
```

Open `titanic_logreg.ipynb` and run all cells.

## Limitations

- The dataset is small and represents a historical event, not a deployable safety model.
- Accuracy alone can hide different error rates between passenger groups.
- Feature choices are intentionally simple for a baseline demonstration.

## Future Improvements

- add cross-validation and hyperparameter tuning
- compare tree-based and boosting models
- engineer family, title, cabin, and ticket-group features
- produce a reproducible Kaggle submission file
