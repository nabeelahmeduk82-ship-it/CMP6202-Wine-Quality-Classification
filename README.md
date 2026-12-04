# White Wine Quality Classification

## Project Overview

This project investigates the use of supervised machine learning to classify white wine quality based on physicochemical characteristics.

Module: CMP6202 – Artificial Intelligence and Machine Learning

University: Birmingham City University

## Dataset

The dataset was obtained from the UCI Machine Learning Repository.

- Original observations: 4,898
- Observations after preprocessing: 3,961
- Input features: 11
- Classification type: Binary classification
- Licence: CC BY 4.0

Dataset source: https://archive.ics.uci.edu/dataset/186/wine+quality

## Machine Learning Models

- Dummy Classifier (baseline)
- Logistic Regression
- Random Forest

Model optimisation was performed using GridSearchCV and stratified five-fold cross-validation.

## Final Results

The optimised Random Forest achieved the following results on unseen test data:

| Metric | Result |
|---|---:|
| Accuracy | 80.96% |
| Precision | 53.15% |
| Recall | 71.52% |
| F1-score | 0.6098 |
| ROC-AUC | 0.8554 |

## Running the Project

1. Download or clone this repository.
2. Install the required Python libraries using `pip install -r requirements.txt`.
3. Open `Wine_Quality_Classification.ipynb` using Jupyter Notebook or Google Colab.
4. Ensure the datasets folder is available in the working directory.
5. Execute all notebook cells sequentially.

## Dataset Attribution

Cortez, P., Cerdeira, A., Almeida, F., Matos, T. and Reis, J. (2009). Wine Quality. UCI Machine Learning Repository.

https://doi.org/10.24432/C56S3T

## AI Assistance

ChatGPT was used to assist with Python code development, troubleshooting and notebook documentation. Further details and attribution are provided within the notebook.
