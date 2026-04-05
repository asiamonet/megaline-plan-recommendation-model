# Megaline Plan Recommendation Model

## Overview

Mobile carrier Megaline has identified that a significant portion of its subscriber
base remains on legacy plans. To modernize its offerings and improve customer
experience, Megaline wants to automatically recommend one of two newer plans —
**Smart** or **Ultra** — based on each subscriber's monthly usage behavior.

This project develops a binary classification model trained on behavioral data
from subscribers who have already transitioned to the new plans. The primary
objective is to achieve the highest possible accuracy, with a minimum threshold
of **0.75** on the test set.

> **Note:** Data preprocessing was completed in a prior phase of this project.
> This notebook begins directly at the modeling stage.

---

## Business Problem

Manually migrating subscribers to appropriate plans is time-consuming and
imprecise. An automated recommendation model allows Megaline to scale targeted
plan suggestions across its entire legacy subscriber base — improving customer
satisfaction while reducing churn risk from mismatched plans.

---

## Dataset

**Source:** `datasets/users_behavior.csv`

Each observation represents one user's monthly behavioral summary.

| Column | Description |
|---|---|
| `calls` | Number of calls made |
| `minutes` | Total call duration in minutes |
| `messages` | Number of text messages sent |
| `mb_used` | Internet traffic used in MB |
| `is_ultra` | **Target** — Current plan (1 = Ultra, 0 = Smart) |

---

## Project Workflow

### Step 1 — Data Inspection
- Load the dataset and review its structure, data types, and basic statistics
- Confirm no preprocessing is required before modeling

### Step 2 — Data Splitting
- Split the full dataset into three subsets:
  - **Training set** — used to fit the model
  - **Validation set** — used to tune hyperparameters and compare models
  - **Test set** — held out for final evaluation only
- Document and justify the chosen split ratios

### Step 3 — Model Investigation & Hyperparameter Tuning
- Train and evaluate multiple classification algorithms, including:
  - Decision Tree
  - Random Forest
  - Logistic Regression
- Vary key hyperparameters (e.g., tree depth, number of estimators) and
  measure validation accuracy for each configuration
- Summarize findings: which model and parameter set performed best, and why

### Step 4 — Final Testing
- Apply the best model to the **held-out test set**
- Report the final **accuracy score**
- Confirm the model meets or exceeds the **0.75 accuracy threshold**

### Step 5 — Sanity Check
- Verify the model outperforms a naive baseline (e.g., always predicting
  the majority class)
- Confirm the model is learning genuine patterns rather than defaulting to
  trivial predictions

---

## Performance Target

| Metric | Target |
|---|---|
| Accuracy (test set) | ≥ 0.75 |

---
