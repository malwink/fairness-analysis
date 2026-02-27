# Fairness in Credit Scoring

This repository presents a structured analysis of how a rule-based
credit scoring system can generate measurable differences in approval
rates across demographic groups under varying decision thresholds.

The notebook constructs an interpretable creditworthiness score, selects
a threshold using a simplified utility (profit) model, and evaluates
group-level fairness metrics including:

-   **Disparate Impact (DI)**
-   **Statistical Parity Difference (SPD)**

The objective is to illustrate how threshold-based decision policies
influence both economic outcomes and distributional effects.

------------------------------------------------------------------------

## Repository Structure

    .
    ├── fairness_analysis.ipynb
    ├── requirements.txt
    └── README.md

------------------------------------------------------------------------

## Setup Instructions

### 1. Create a Virtual Environment

**macOS / Linux**

``` bash
python3 -m venv venv
source venv/bin/activate
```

**Windows**

``` bash
python -m venv venv
venv\Scripts\activate
```

------------------------------------------------------------------------

### 2. Install Dependencies

``` bash
pip install -r requirements.txt
```

------------------------------------------------------------------------

### 3. Launch Jupyter

``` bash
jupyter lab
```

or

``` bash
jupyter notebook
```

Then open:

    fairness_analysis.ipynb

------------------------------------------------------------------------

## Method Overview

The notebook follows this workflow:

1.  Dataset overview
2.  Feature engineering and score construction
3.  Threshold selection using a utility-based decision rule
4.  Evaluation of approval rates and economic outcomes
5.  Group-level fairness analysis

The dataset is derived from the UCI *Default of Credit Card Clients*
dataset (Yeh & Lien, 2009), a widely used benchmark in credit risk
modeling.

------------------------------------------------------------------------

## Notes

This repository is intended as an example analytical demonstration
and is not a production credit model.