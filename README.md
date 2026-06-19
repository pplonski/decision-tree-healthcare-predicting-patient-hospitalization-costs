
# Decision Tree for Healthcare: Predicting Insurance Costs

This repository contains the code and data for a tutorial on training an explainable decision tree model to predict medical insurance charges.

📖 Full tutorial: [mljar.com/tutorials/decision-tree-healthcare](https://mljar.com/tutorials/decision-tree-healthcare/)

<img width="1673" height="1214" alt="image" src="https://github.com/user-attachments/assets/b7071667-5a11-459b-9eb2-96fd94683ce5" />

## What's Inside

- `data/train.csv` – training data
- `data/test.csv` – test data, used to evaluate the model on unseen examples
- a Jupyter notebook with the full code: loading data, encoding features, training a `DecisionTreeRegressor` from [scikit-learn](https://scikit-learn.org), evaluating predictions, and visualizing the tree with [supertree](https://github.com/mljar/supertree)

## About the Data

Each row describes one person. The goal is to predict `charges` — their medical insurance cost — based on the other columns.

| Column | Description |
|---|---|
| `age` | Age of the person |
| `sex` | Gender |
| `bmi` | Body mass index |
| `children` | Number of children or dependents |
| `smoker` | Smoking status |
| `region` | Residential region |
| `charges` | Medical insurance charges (target) |

## What the Notebook Covers

- encoding categorical columns for scikit-learn
- training a small, easy-to-read `DecisionTreeRegressor`
- visualizing the tree interactively with `supertree`
- evaluating predictions with MAE, RMSE, and R²
- inspecting feature importance and relationships in the data


## A Note on Use

This project is for learning and demonstration. It is not built for real healthcare or insurance decision-making — a real-world model would need much more validation, fairness checks, and expert review before deployment.

## Tools Used

This notebook was built in [MLJAR Studio](https://mljar.com/), and the tree was visualized with [supertree](https://github.com/mljar/supertree), both open-source/free tools from [MLJAR](https://mljar.com/).
