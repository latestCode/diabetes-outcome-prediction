# Diabetes Outcome Prediction

A binary classification project exploring clinical variables and evaluating a logistic regression baseline.

## Dataset
The original notebook recorded 768 rows, with 500 negative and 268 positive outcomes. Supply the original `data/diabetes.csv` (not included); verify its source and license before sharing. Required columns: Pregnancies, Glucose, BloodPressure, SkinThickness, Insulin, BMI, DiabetesPedigreeFunction, Age, Outcome (0/1).

## Approach
- Inspect distributions and correlations; handle implausible zero measurements.
- Train a logistic regression pipeline with median imputation and standardization.
- Compare against a majority-class baseline using stratified cross-validation and holdout metrics.
- Interpret standardized coefficients (associations, not causal effects).

## Original results and limitations
Original notebook: 66.23% holdout accuracy versus a 65% training majority-class baseline, using three VIF-selected predictors. These are historical results, not results from the revised pipeline. The revised notebook has not been evaluated on the original CSV. Educational only; not a diagnostic tool.

## Run locally
```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter notebook analysis.ipynb
```
On Windows activate with `.venv\Scripts\activate`. Run cells from top to bottom.
