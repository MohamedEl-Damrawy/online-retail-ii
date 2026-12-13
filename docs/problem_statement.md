# Problem Statement

## Context

The dataset comes from a UK-based online retailer that sells giftware and household products. Most revenue comes from repeat customers, but the business cannot tell which customers are likely to return or how much they are likely to spend in the near future.

The company wants to use its transaction history to support two customer-retention decisions:

1. Which customers should be prioritised for a retention campaign in the next 90 days?
2. What spending should be expected from the customer base over the same period?

## Prediction objectives

The project treats the problem as two customer-level tasks at a fixed snapshot date:

- **Classification:** Predict whether a customer will make at least one valid purchase in the 90 days after the snapshot.
- **Regression:** Predict the customer's total valid product revenue in those 90 days.

A valid purchase is a non-cancelled sale with positive quantity and price, linked to a known Customer ID, and using a product StockCode. Cancellations and returns are analysed separately and excluded from the gross revenue target.

## Evaluation design

The data is split chronologically:

- Training snapshots use monthly cutoffs whose 90-day targets finish before the validation cutoff.
- Validation uses the snapshot at `2011-06-01`.
- The final test snapshot is `2011-09-10`.

Snapshots whose target windows overlap another evaluation period are purged. Features use only transactions before the snapshot; targets use only transactions after the snapshot. This avoids random splitting of customers across time and prevents future information from entering the features.

Classification is assessed with ROC-AUC, PR-AUC, F1, Brier score, Precision@20%, Lift@20% and Captured Revenue@20%. Regression is assessed with MAE, RMSE and R². The business value is concentrated in the top-ranked customers, so ranking metrics matter as much as threshold-based accuracy.

## Scope and assumptions

The project uses transaction history only. It does not include marketing contacts, product margin, competitor activity, inventory constraints or external seasonality variables. The goal is a clear, reproducible baseline that a junior data scientist can explain and extend, not a production deployment.
