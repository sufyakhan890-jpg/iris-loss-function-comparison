# Iris Loss Function Comparison

A Jupyter notebook that compares how different **loss functions** affect a linear classifier on the classic **Iris** dataset, using scikit-learn.

## Overview

The same linear model (`SGDClassifier`) is trained with four different loss functions, and a plain `Perceptron` is added as a baseline. Test accuracy and a full classification report are produced for every model, so the effect of the loss function can be compared side by side.

| Model | Loss function |
|---|---|
| `SGDClassifier` | Hinge loss |
| `SGDClassifier` | Log loss (binary cross-entropy) |
| `SGDClassifier` | Squared error (MSE) |
| `SGDClassifier` | Perceptron loss (0-1 style) |
| `Perceptron` | Baseline without a custom loss |

## Workflow

1. Load the Iris dataset with seaborn and explore it with a pair plot
2. Encode the species labels
3. Split the data 80/20 with a stratified train/test split
4. Standardize the features with `StandardScaler`
5. Train all models
6. Compare test accuracy and print a classification report for each model

## Getting Started

```bash
git clone https://github.com/<your-username>/iris-loss-function-comparison.git
cd iris-loss-function-comparison
pip install numpy pandas seaborn matplotlib scikit-learn jupyter
jupyter notebook loss_function_comparison.ipynb
```

Run all cells from top to bottom. The accuracy table and classification reports are generated at the end of the notebook.

## Tech Stack

Python, scikit-learn, pandas, NumPy, seaborn, Matplotlib, Jupyter

## Author

Sufyan Akhter
