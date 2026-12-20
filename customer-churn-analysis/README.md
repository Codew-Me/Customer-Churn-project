# Customer Churn Analysis and Prediction

Telecom customer churn analysis in Python (Pandas, Matplotlib, scikit-learn). The first notebook explores *who* churns. The second builds models that predict *which customers* are likely to churn.

- `churn_analysis.ipynb`: data cleaning and exploratory analysis
- `churn_prediction.ipynb`: Logistic Regression and Random Forest churn models
- `cross_sell_analysis.ipynb`: which add-on services go together, and which customers to offer them to

## Key Findings (exploratory analysis)

1. **Overall churn rate is 26.5%** – about 1 in 4 customers left.
2. **Contract type matters most:** month-to-month customers churn at 42.7%, compared with 11.3% for one-year and only 2.8% for two-year contracts.
3. **New customers are the highest risk:** 47.4% of customers in their first 12 months churned, compared with 9.5% of customers who stayed 49–72 months.
4. **Fiber optic customers churn at 41.9%**, about twice the DSL rate (19.0%).
5. **Electronic check payers churn at 45.3%**, about three times the rate for automatic credit card (15.2%) or bank transfer (16.7%) payments.
6. **Senior citizens churn at 41.7%**, compared with 23.6% for other customers.

![Churn by contract](images/churn_by_contract.png)
![Churn by tenure](images/churn_by_tenure.png)

## Churn Prediction Model

I trained a Logistic Regression (baseline) and a Random Forest (tuned with 5-fold cross-validation) on 80% of the customers and tested them on the remaining 20% (1,409 customers the models had never seen). Both models use `class_weight="balanced"` because only about 1 in 4 customers churn.

| Model | AUC | Recall | Precision | F1 |
|---|---|---|---|---|
| Logistic Regression | 0.842 | 0.783 | 0.504 | 0.614 |
| Random Forest | 0.843 | 0.794 | 0.522 | 0.630 |

Cross-validated AUC on the training data: 0.848 (Random Forest), 0.846 (Logistic Regression).

1. **The Random Forest caught 297 of the 374 customers who churned (79%)**, with 272 false alarms.
2. **Contract type is the strongest factor**, followed by tenure, internet service type and total charges. This matches the findings above.
3. **Product-wise churn:** internet customers without Online Security or Tech Support churn at about 42%, versus about 15% for those with them. Streaming services show a gap of only 3–4 points.
4. **The risk score works:** customers scored as high risk (over 60%) actually churned 58.6% of the time, versus 24.1% for medium risk and 5.0% for low risk.

![ROC curve](images/roc_curve.png)
![Feature importance](images/feature_importance.png)
![Churn by service](images/churn_by_service.png)
![Risk bands](images/risk_bands.png)

## Cross-Sell Opportunities

1. **Online Security and Tech Support go together most:** customers have both 1.47 times as often as expected by chance.
2. **1,458 current customers have only one of the two:** 724 have security but not support, and 734 have support but not security. They are the first group to contact.
3. **Churn is 9.0% for customers with both services**, 21.8% with one and 49.0% with neither (internet customers only).

![Churn by security and support](images/cross_sell_churn.png)

## Recommendations

- Offer discounts to move month-to-month customers onto one- or two-year contracts.
- Focus retention efforts on the first 12 months, for example through onboarding and check-in calls.
- Review fiber optic pricing and service quality, as these customers churn twice as often as DSL users.
- Encourage customers to switch to automatic payment methods.
- Use the model's risk score to decide which customers to contact first, and consider bundling Online Security and Tech Support into offers.

## Limitations

- The analysis shows which groups churn more, not why. Some factors overlap (for example, many new customers are also on month-to-month contracts).
- The Random Forest is only slightly better than Logistic Regression, so a simple model is almost as good on this dataset.
- At the default 0.5 cut-off about half of the flagged customers do not churn. A retention team would choose the cut-off based on the cost of an offer versus the value of a saved customer.
- Results are associations, not causes: customers with Online Security churn less, but that does not prove that adding it will stop a customer leaving.
- The data is a single snapshot with no dates, so the model predicts who is at risk, not when they will leave.
