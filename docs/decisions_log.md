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

## 6. Models and selection

- Classification: recency business rule, DummyClassifier, Logistic Regression, Random Forest, HistGradientBoosting.
- Regression: DummyRegressor, Ridge, Random Forest, HistGradientBoosting.
- Scaling is applied inside Scikit-learn pipelines and fitted on training data only. There are no missing feature values, so no imputer is needed.
- Model selection uses validation data only. Logistic Regression had the best validation PR-AUC; Ridge had the best validation MAE.
- The classification threshold was selected on validation by maximising F1, then applied once to the test set.
- The test set was not used to choose models, features or thresholds.
- No extensive hyperparameter tuning was performed; the objective was a clear, reproducible baseline.

## 7. Deliberate exclusions

- No `src/` package, CLI, API, dashboard, CI/CD or deployment layer: the project is intentionally notebook-centric.
- No customer segmentation or SHAP analysis: neither was necessary to answer the two prediction questions.
- No model artifacts were committed; the notebook reproduces the models and figures.
