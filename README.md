# Bayesian medical classification under limited data

How does the amount of labelled training data affect uncertainty in a classifier's estimated probability of malignancy?

This notebook compares regularized logistic regression with Bayesian logistic regression on the Wisconsin Diagnostic Breast Cancer dataset. Across training sizes, mean epistemic variance declined by **81.0%** on a fixed validation set.

## Study design

- **Data** — 569 observations, 30 measurements, malignant encoded as 1. The audit found no missing values, duplicate feature vectors or conflicting labels.
- **Split** — 341 training, 114 validation and 114 held-out test observations. Stratified with seed 42. Each scaler was fitted on its own training subset.
- **Bayesian model** — Bernoulli likelihood with a logit link. Independent zero-centred Gaussian priors with standard deviations 1.5 for the intercept and 0.5 for each coefficient.
- **Sampling** — Four NUTS chains, each with 2,000 tuning steps and 1,000 retained draws. The full training fit had maximum R-hat 1.003, minimum bulk ESS about 4,399 and zero divergences.

## Validation results

The interval column gives the mean width of the 95% equal-tail credible interval for each estimated probability.

| Training rows | Epistemic variance | Interval width | Bayesian log loss | Baseline log loss |
|---:|---:|---:|---:|---:|
| 34 | 0.02522 | 0.45066 | 0.18633 | 0.14178 |
| 86 | 0.01104 | 0.25924 | 0.11872 | 0.08715 |
| 171 | 0.00736 | 0.18873 | 0.10007 | 0.07576 |
| 255 | 0.00619 | 0.16965 | 0.09997 | 0.08013 |
| 341 | 0.00480 | 0.14330 | 0.08908 | 0.07196 |

## Held-out results

| Metric | Logistic regression | Bayesian logistic regression |
|---|---:|---:|
| Accuracy | 97.37% | 98.25% |
| ROC-AUC | 0.99537 | 0.99702 |
| Average precision | 0.99356 | 0.99562 |
| Brier score ↓ | 0.02146 | 0.02218 |
| Log loss ↓ | 0.07904 | 0.08926 |

## Findings

Across five training sizes, mean epistemic variance on the fixed validation set fell from 0.02522 at 34 training examples to 0.00480 at 341, an **81.0% reduction**. The mean width of the 95% credible interval for the estimated probability of malignancy fell from 0.45066 to 0.14330. The largest decrease in epistemic variance occurred between 34 and 86 examples.

On the 114 held-out cases, Bayesian logistic regression classified 112 correctly and conventional logistic regression classified 111 correctly at the 0.5 threshold. The Bayesian model also ranked cases slightly better by ROC-AUC and average precision. Conventional logistic regression achieved lower log loss and Brier score, consistent with its lower validation log loss at every training size. These scores evaluate the predicted probabilities across all cases, so a model can make fewer thresholded errors and still score worse.

Mean posterior variance in the estimated probability was 0.00512 on the test set. The mean conditional Bernoulli variance was 0.04117. The latter accounted for about 89% of total predictive variance under the fitted model.

## Limitations

The experiment uses one dataset and one stratified split. Each reduced training size averages three nested subset sequences, all sharing the same full-data fit. The results describe this split, and a one-case difference in accuracy offers limited evidence of a general advantage. The uncertainty estimates depend on the linear model and chosen priors. The comparison also uses different regularization settings, so it cannot isolate the effect of Bayesian inference alone. External replication and prior sensitivity remain open questions.

## Conclusion

For these validation cases, the Bayesian model became less uncertain about its estimated probabilities as more labelled examples became available. Conventional logistic regression produced better probability scores on the held-out set. Together, these results show why it is useful to measure both posterior uncertainty and predictive performance.

## Reproduce the experiment

1. Open the notebook containing Sections 01–16 in Kaggle and attach the [Wisconsin Diagnostic CSV](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data).
2. Use Python with NumPy, pandas, SciPy, scikit-learn, Matplotlib, PyMC, PyTensor and ArviZ. The sampling run used PyMC 5.25.1 and ArviZ 0.21.0.
3. Run the cells in order. Check convergence before interpreting posterior draws. Section 12 uses seeds 42, 73 and 101 for nested stratified subsets. Section 13 evaluates both fixed models on the held-out set.

## Data attribution

Wolberg, Mangasarian, Street and Street (1993). [Breast Cancer Wisconsin (Diagnostic)](https://doi.org/10.24432/C5DW2B). UCI Machine Learning Repository, CC BY 4.0.
# Bayesian medical classification under limited data

How does the amount of labelled training data affect uncertainty in a classifier's estimated probability of malignancy?

This notebook compares regularized logistic regression with Bayesian logistic regression on the Wisconsin Diagnostic Breast Cancer dataset. Across training sizes, mean epistemic variance declined by **81.0%** on a fixed validation set.

## Study design

- **Data** — 569 observations, 30 measurements, malignant encoded as 1. The audit found no missing values, duplicate feature vectors or conflicting labels.
- **Split** — 341 training, 114 validation and 114 held-out test observations. Stratified with seed 42. Each scaler was fitted on its own training subset.
- **Bayesian model** — Bernoulli likelihood with a logit link. Independent zero-centred Gaussian priors with standard deviations 1.5 for the intercept and 0.5 for each coefficient.
- **Sampling** — Four NUTS chains, each with 2,000 tuning steps and 1,000 retained draws. The full training fit had maximum R-hat 1.003, minimum bulk ESS about 4,399 and zero divergences.

## Validation results

The interval column gives the mean width of the 95% equal-tail credible interval for each estimated probability.

| Training rows | Epistemic variance | Interval width | Bayesian log loss | Baseline log loss |
|---:|---:|---:|---:|---:|
| 34 | 0.02522 | 0.45066 | 0.18633 | 0.14178 |
| 86 | 0.01104 | 0.25924 | 0.11872 | 0.08715 |
| 171 | 0.00736 | 0.18873 | 0.10007 | 0.07576 |
| 255 | 0.00619 | 0.16965 | 0.09997 | 0.08013 |
| 341 | 0.00480 | 0.14330 | 0.08908 | 0.07196 |

## Held-out results

| Metric | Logistic regression | Bayesian logistic regression |
|---|---:|---:|
| Accuracy | 97.37% | 98.25% |
| ROC-AUC | 0.99537 | 0.99702 |
| Average precision | 0.99356 | 0.99562 |
| Brier score ↓ | 0.02146 | 0.02218 |
| Log loss ↓ | 0.07904 | 0.08926 |

## Findings

Across five training sizes, mean epistemic variance on the fixed validation set fell from 0.02522 at 34 training examples to 0.00480 at 341, an **81.0% reduction**. The mean width of the 95% credible interval for the estimated probability of malignancy fell from 0.45066 to 0.14330. The largest decrease in epistemic variance occurred between 34 and 86 examples.

On the 114 held-out cases, Bayesian logistic regression classified 112 correctly and conventional logistic regression classified 111 correctly at the 0.5 threshold. The Bayesian model also ranked cases slightly better by ROC-AUC and average precision. Conventional logistic regression achieved lower log loss and Brier score, consistent with its lower validation log loss at every training size. These scores evaluate the predicted probabilities across all cases, so a model can make fewer thresholded errors and still score worse.

Mean posterior variance in the estimated probability was 0.00512 on the test set. The mean conditional Bernoulli variance was 0.04117. The latter accounted for about 89% of total predictive variance under the fitted model.

## Limitations

The experiment uses one dataset and one stratified split. Each reduced training size averages three nested subset sequences, all sharing the same full-data fit. The results describe this split, and a one-case difference in accuracy offers limited evidence of a general advantage. The uncertainty estimates depend on the linear model and chosen priors. The comparison also uses different regularization settings, so it cannot isolate the effect of Bayesian inference alone. External replication and prior sensitivity remain open questions.

## Conclusion

For these validation cases, the Bayesian model became less uncertain about its estimated probabilities as more labelled examples became available. Conventional logistic regression produced better probability scores on the held-out set. Together, these results show why it is useful to measure both posterior uncertainty and predictive performance.

## Reproduce the experiment

1. Open the notebook containing Sections 01–16 in Kaggle and attach the [Wisconsin Diagnostic CSV](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data).
2. Use Python with NumPy, pandas, SciPy, scikit-learn, Matplotlib, PyMC, PyTensor and ArviZ. The sampling run used PyMC 5.25.1 and ArviZ 0.21.0.
3. Run the cells in order. Check convergence before interpreting posterior draws. Section 12 uses seeds 42, 73 and 101 for nested stratified subsets. Section 13 evaluates both fixed models on the held-out set.

## Data attribution

Wolberg, Mangasarian, Street and Street (1993). [Breast Cancer Wisconsin (Diagnostic)](https://doi.org/10.24432/C5DW2B). UCI Machine Learning Repository, CC BY 4.0.
