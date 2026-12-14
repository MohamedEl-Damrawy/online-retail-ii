# Decisions Log

Only decisions that materially affect the analysis are recorded here.

## 1. Data cleaning

| Decision | Rationale | Impact |
|---|---|---|
| Deduplicate on the eight business columns, ignoring the added sheet name | The two annual sheets overlap in December 2010, and exact duplicate lines also occur within sheets | 34,335 duplicate rows removed, leaving 1,033,036 |
| Keep cancellations in a separate table but exclude them from modeling | Cancellations are returns, not purchases; they are useful for descriptive return analysis | 19,104 cancellation lines; -£1.46M cancellation value |
| Remove rows with a missing Customer ID from customer-level work | A transaction cannot be assigned to a customer without an ID | 234,437 additional lines removed; guest rows remain in the descriptive sales table |
| Remove non-positive quantity and price rows | These are adjustments, stock corrections, write-offs or invalid prices, not valid sales | After the customer filter, 0 negative-quantity rows and 70 non-positive-price rows remained |
| Remove non-product StockCodes | Postage, manual adjustments, bank charges, fees, samples and gift vouchers are not product demand | 5,820 lines flagged; 2,846 remained after the other filters |
| Use gross product revenue (`Quantity × Price`) | The target is customer spending, not accounting profit; returns are analysed separately | Customer-linked sales: 776,579 lines, £17.07M |

## 2. Target definition

- **Classification target:** `purchased = 1` if the customer has at least one valid sale in `(cutoff, cutoff + 90 days]`.
- **Regression target:** total valid product revenue in the same window. Customers with no future purchase receive a target of zero.
- Returns and cancellations are excluded from both targets.
- The future window is fully observed for every evaluated snapshot. The final test window ends at midnight on `2011-12-09`; transactions later that day are outside the 90-day horizon.

## 3. Snapshot design

- Lookback: 180 days.
- Horizon: 90 days.
- Candidate cutoffs: monthly from `2010-06-01` to `2011-09-01`, plus the final test cutoff `2011-09-10`.
- Features use transactions with `InvoiceDate < cutoff`.
- Targets use transactions with `cutoff < InvoiceDate <= cutoff + 90 days`.

## 4. Temporal split and leakage prevention

| Period | Cutoff(s) | Rule |
|---|---|---|
| Training | 2010-06-01 to 2011-03-01 (10 monthly snapshots) | 90-day target ends on or before `2011-06-01` |
| Validation | 2011-06-01 | Target ends `2011-08-30`, before the test cutoff |
| Test | 2011-09-10 | Target ends `2011-12-09`, inside the data range |

Snapshots at `2011-04-01`, `2011-05-01`, `2011-07-01`, `2011-08-01` and `2011-09-01` were purged because their target windows crossed a validation or test boundary. The notebook contains assertions for feature dates, target dates, split boundaries, lookback support and feature-column exclusions; all pass.

## 5. Features

Features are customer-level aggregates from the lookback and prior history:

- Recency, frequency, monetary value, total quantity.
- Average order value, average basket size, average unit price.
- Unique products, unique products per order, active months.
- Customer tenure since first observed purchase.
- Historical cancellation invoices and cancellation rate.
- UK indicator.

Cancellation behaviour is allowed as a feature because it is known before the cutoff. It is not part of the revenue target.

## 6. Temporal cross-validation

- Four expanding-window folds with validation cutoffs `2010-12-01`, `2011-01-01`, `2011-02-01`, `2011-03-01`.
- For each fold, training uses only snapshots whose 90-day target window ends on or before the fold's validation cutoff (purging). Validation uses exactly that cutoff's snapshot.
- All preprocessing (scalers, feature selectors) sits inside pipelines and is fitted per fold on that fold's training data only.
- Classification is tuned on Average Precision; regression on MAE.
- Only four folds are used: the two-year span plus the purge rule leave too few matured snapshots for earlier folds to be informative.
- CV scores are reported as the mean across folds with the fold standard deviation.

## 7. Models and selection

- Classification: DummyClassifier (prior), Logistic Regression, Decision Tree classifier, Random Forest classifier, HistGradientBoosting classifier, plus recency, frequency, 180-day and lifetime Monetary, simple RFM, and always-positive/always-negative rules.
- Regression: DummyRegressor (mean and median), zero prediction, Ridge, Decision Tree regressor, Random Forest regressor, HistGradientBoosting regressor.
- Hyperparameter tuning via GridSearchCV / RandomizedSearchCV over the temporal folds, with modest search spaces.
- Final selection on the `2011-06-01` validation snapshot: highest validation Average Precision for classification, lowest validation MAE for regression.
- Selected: the **HistGradientBoosting classifier** (validation AP 0.786) and the **Ridge regressor** (validation MAE £415.8). Logistic Regression is a near-tie (0.780) and better calibrated, and is reported as the interpretable alternative.
- The classification threshold is chosen on validation F1 (0.34) and applied once to test.
- PR-AUC is `average_precision_score` (step-wise Average Precision, not trapezoidal integration).

## 8. Target transformation and two-stage experiment

- A `log1p` target was tested and rejected: it degraded MAE and R² for every model (Ridge R² fell to −34) because the inverse transform under-predicts the tail.
- A two-stage hurdle model (classifier probability × conditional spend trained on positives) was tested. Validation MAE £419 / R² 0.66; test MAE £683 / R² 0.40. It did not beat direct Ridge, so direct regression is kept.

## 9. Feature analysis

- Permutation importance on validation plus standardised Logistic/Ridge coefficients.
- Repurchase is driven by active months, frequency, recency and unique products; spending by monetary value, quantity and frequency.
- Frequency, monetary, cancelled invoices and active months are collinear (0.5–0.7); regularisation handles this.
- SelectKBest was tested inside temporal CV. It left classifier AP unchanged and lowered Ridge CV MAE (k=6) but not validation MAE, so the full feature set is kept.

## 10. Evaluation caveats

- The test set was inspected in a prior audit; it is a locked reference rather than a pristine hold-out. New choices were made on CV/validation only.
- The test snapshot's repurchase rate (61.8%) matches the prior-year September window, so the higher test prevalence is seasonal. AP is always reported next to prevalence.
- On test the always-positive rule's F1 (0.764) slightly exceeds the tuned model (0.75), and lifetime Monetary beats the classifiers on top-20% revenue capture. This is reported honestly rather than hidden.
- Tenure shifts between training and test (left-censoring), a known limitation.

## 11. Deliberate exclusions

- No `src/` package, CLI, API, dashboard, CI/CD or deployment layer: the project is intentionally notebook-centric.
- No customer segmentation or SHAP analysis: neither was necessary to answer the two prediction questions.
- No model artifacts were committed; the notebook reproduces the models and figures.
