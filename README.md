# Airline Passenger Satisfaction Prediction

## Project objective

Use passenger and flight-experience data to explore and predict airline satisfaction. The repository contains separate notebooks for exploratory analysis and model development.

## Workflow

- Inspect feature distributions, class balance, and relationships with satisfaction.
- Prepare delay-related features and handle missing values as documented in the EDA notebook.
- Train classification pipelines with a stratified holdout, compare models, and use randomized hyperparameter search.
- Generate class probabilities and evaluate discrimination with ROC-AUC.

## Data and files

- `notebook/EDA1.ipynb` — data exploration and preparation notes
- `notebook/model1.ipynb` and `notebook/model2.ipynb` — model experiments
- The notebooks expect `../data/train.csv` and `../data/test.csv`; the dataset is not included in this repository.

No performance score is claimed in this overview. Review the saved notebook outputs and evaluation procedure before comparing experiments.
