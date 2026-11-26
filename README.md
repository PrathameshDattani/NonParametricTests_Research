# A Machine Learning Framework for Automated Classification and Execution of Non-Parametric Hypothesis Tests

**Kruskal–Wallis · Friedman · Spearman's Rank Correlation**

**Authors:** Prathamesh Dattani, Abhijit Joshi
**Affiliation:** Dwarkadas J. Sanghvi College, India

> 📢 Accepted and presented at the **5th World Conference on Information Systems for Business Management (ISBM 2026)**, 17–19 September 2026, Bangkok, Thailand. Publication partner: **Springer Nature**.

---

## Overview

Choosing the correct non-parametric test is a common stumbling block for students and analysts. This project takes a natural-language statistics problem, **predicts which test it needs**, and then **solves it end to end**: it ranks the data, computes the test statistic, looks up the critical value, and states the conclusion.

The three supported tests are:

| Label | Test | Typical use |
|-------|------|-------------|
| `KW` | **Kruskal–Wallis H test** | Comparing 3 or more *independent* groups |
| `FR` | **Friedman test** | Comparing treatments across *matched blocks* or repeated measures |
| `SR` | **Spearman's rank correlation** | Measuring the monotonic *association* between two variables |

---

## System Architecture

![System Architecture](assets/architecture_diagram.png)

**Pipeline:**

1. **Curated dataset:** 85 textbook-style problems (30 KW, 30 FR, 25 SR), each with its question text, data table and significance level (α).
2. **Data preprocessing:** the question text and its label are extracted from the Excel source into a training CSV.
3. **TF-IDF vectorization:** unigrams and bigrams with English stop-words removed. Bigrams pick up the phrases that separate the tests, for example *"independent groups"* (KW), *"matched blocks"* (FR) and *"rank correlation"* (SR).
4. **Model training:** four classifiers are trained and compared: SVM, Logistic Regression, Decision Tree and Random Forest.
5. **Best model selection:** chosen using 5-fold stratified cross-validation.
6. **Prediction with confidence gating:** if the model's confidence is **≥ 0.50**, the problem goes to the matching solver. Otherwise the input is **rejected** and flagged for manual review.
7. **Problem solving:** the KW, Friedman or Spearman engine computes the result and prints a step-by-step report.

---

## Results

### Hold-out test set (80/20 stratified split, n = 17)

| Model | KW F1 | FR F1 | SR F1 | Accuracy |
|-------|:-----:|:-----:|:-----:|:--------:|
| Decision Tree | 0.91 | 0.83 | 0.91 | 0.88 |
| Random Forest | 0.91 | 0.92 | 1.00 | 0.94 |
| SVM | 0.91 | 0.92 | 1.00 | 0.94 |
| Logistic Regression | 1.00 | 1.00 | 1.00 | 1.00 |

### 5-fold stratified cross-validation

| Model | Mean accuracy | Std |
|-------|:-------------:|:---:|
| Decision Tree | 0.8706 | 0.0440 |
| **Random Forest** | **0.9176** | **0.0288** |
| SVM | 0.8471 | 0.0798 |
| Logistic Regression | 0.8941 | 0.0440 |

**Random Forest** is used as the deployed classifier. Logistic Regression scored 100% on the small hold-out set, but Random Forest had the highest mean accuracy and the lowest variance across folds, which makes it the more reliable choice.

---

## Solver Engines

### Kruskal–Wallis
- Treats every numeric column as an independent group.
- Ranks all observations together, assigning average ranks to ties.
- Computes the H statistic with df = k − 1 and compares it with the χ² critical value.

### Friedman
- Detects the table layout automatically: blocks as rows, or the transposed layout with treatments as rows (detected from `Block` column headers).
- Ranks values within each block and computes the Friedman χ²ᵣ statistic.

### Spearman's Rank Correlation
Handles the edge cases found in the dataset:
- **Ties:** average ranks are assigned.
- **Already-ranked data:** detected per column and not re-ranked.
- **Mixed input:** one raw column and one ranked column.
- **ID or index columns:** sequential `1..n` columns are skipped automatically.

### Shared utilities
- A hard-coded **χ² critical value table** for α ∈ {0.10, 0.05, 0.01} and df 1–15, with a `scipy.stats.chi2` fallback for anything outside it.
- α defaults to **0.05** when the problem doesn't give one.

---

## Getting Started

### Requirements
```bash
pip install pandas numpy scipy scikit-learn openpyxl
```

### Running the notebook
1. Open [`NonParametricTests_RP.ipynb`](NonParametricTests_RP.ipynb) in Jupyter or Google Colab.
2. Upload the dataset (`Final Stats Paper Dataset.xlsx`) and set `EXCEL_PATH` / `FILE_PATH` to where you put it (defaults to `/content/`).
3. Run all cells.
4. **Interactive mode:** enter a question's serial number (`SR NO`, 1–85). The system predicts the test and solves the problem.
5. **Batch mode:** the last cell solves all 85 questions and writes one report per question to `test_results/SR_<n>_Results.txt`.

---

## Repository Structure

```
NonParametricTests_Research/
├── NonParametricTests_RP.ipynb   # Full pipeline: classifier + solver engines
├── assets/
│   ├── architecture_diagram.png
│   └── ISBM2026_Conference_Certificate.jpg
└── README.md
```

---

## Conference Presentation

This work was accepted for presentation at **ISBM Bangkok 2026**, the 5th World Conference on Information Systems for Business Management, organized by GR Conferences with IADDM as local organizing partner and **Springer Nature** as publication partner.

![ISBM 2026 Conference Certificate](assets/ISBM2026_Conference_Certificate.jpg)

---

## Citation

If you use this work, please cite:

```
P. Dattani and A. Joshi, "A Machine Learning Framework for Automated Classification
and Execution of Non-Parametric Hypothesis Tests: Kruskal Wallis, Friedman, and
Spearman's Rank Correlation," in Proc. 5th World Conference on Information Systems
for Business Management (ISBM 2026), Bangkok, Thailand, Sept. 2026. Springer Nature.
```
