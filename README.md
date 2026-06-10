# Network Intrusion Detection System

A machine learning project to classify network traffic as normal or malicious using the **UNSW-NB15** dataset.

## Overview

This project builds and compares binary classification models to detect cyber attacks in network traffic data. It covers the full ML pipeline — from data preprocessing to model evaluation.

## Dataset

[UNSW-NB15](https://research.unsw.edu.au/projects/unsw-nb15-dataset) — a network intrusion dataset containing both normal traffic and various attack categories.

## Pipeline

1. **Data Loading & Cleaning** — merge train/test splits, drop nulls and duplicates
2. **Preprocessing** — label encoding for categorical features, standard scaling
3. **Feature Selection** — variance threshold filtering + correlation heatmap
4. **Modeling** — Logistic Regression and Random Forest (with GridSearchCV tuning)
5. **Evaluation** — accuracy, F1-score, classification report, confusion matrix

## Models & Results

| Model | Metric |
|---|---|
| Logistic Regression | Accuracy |
| Random Forest | F1-Score (best model) |

Random Forest was selected as the final model based on F1-score performance.

## Requirements

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Usage

1. Download the UNSW-NB15 dataset and place `UNSW_NB15_training-set.csv` and `UNSW_NB15_testing-set.csv` in the project root.
2. Open and run `Ai_Engineer.ipynb` in Jupyter.

## Tech Stack

Python · Pandas · Scikit-learn · Matplotlib · Seaborn
