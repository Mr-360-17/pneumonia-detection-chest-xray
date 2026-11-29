# Titanic EDA

Exploratory Data Analysis of the Titanic passenger dataset — a reproducible notebook showing who survived and why.

## What I Did

Loaded the public Titanic dataset (sourced directly via URL, no local CSV needed), cleaned missing values with documented reasoning, and produced a focused set of visualisations answering the survival question across passenger class, sex, age, and fare.

## Key Findings

- **Sex** is the strongest single predictor: women survived at ~74 % vs ~19 % for men.
- **Class** amplifies the pattern: 1st-class women survived at ~97 %; 3rd-class men at ~14 %.
- **Age** matters most at the extremes — children (< 10) were prioritised; elderly men had the lowest survival rates of all.
- **Fare** correlates with survival but largely proxies class rather than adding independent signal.

## What I'd Do Next

- Engineer features (title extraction from Name, family-size grouping) and run a logistic regression baseline.
- Investigate the 77 % missing Cabin data — is it structurally related to class/survival?
- Build a proper train/validation split and track a simple benchmark score.

## How to Run

```bash
git clone https://github.com/<your-username>/titanic-eda.git
cd titanic-eda
pip install -r requirements.txt
jupyter notebook titanic_eda.ipynb
```

Then: **Kernel → Restart & Run All**. The notebook fetches the dataset from a public URL, so no local CSV is required.

## Tech

Python · Pandas · NumPy · Matplotlib · Seaborn · Jupyter
