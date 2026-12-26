
# Exploratory Analysis: Credit Card Fraud

## Project Overview

How can a financial institution detect more credit card fraud while handling the cost of reviewing false alerts?

This project uses a dataset of approximately 285,000 transactions, with 492 labeled as fraud, to explore and visualize the answers to this question.

I first examine several metrics, including how fraud rate, case count, and total fraudulent transaction value compare across transaction amount ranges. I then compare class-weighted and unweighted logistic regression and random forest models on the same 80/20 train-test split.

The comparison looks at how much fraud each model is able to detect, how many legitimate transactions are incorrectly flagged, and how changes in the cost of reviewing a false alert impact which model is recommended.

## Dataset

[Kaggle Credit Card Fraud Detection Dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

| Dataset Metric | Value |
|---|---:|
| Total transactions | 284,807 |
| Legitimate transactions | 284,315 |
| Fraudulent transactions | 492 |
| Fraud rate | 0.173% |
| Total fraudulent transaction value | $60,127.97 |

The significant class imbalance demonstrates why accuracy cannot be the only metric used to evaluate model performance. A model that classifies every transaction as legitimate could achieve approximately 99.8% accuracy while failing to identify any fraudulent transactions.

## Business Questions

- Do fraudulent transactions tend to have higher transaction amounts than legitimate transactions?
- How does fraud vary by transaction amount?
- How does class weighting influence fraud detection performance?
- Which predictive model provides the lowest estimated financial cost?
- How do false-alert investigation costs influence model selection?

## Key Findings: Transaction Analysis

The mean fraudulent transaction amount, $122.21, is approximately $33.92 greater than the mean value of legitimate transactions, $88.29. Yet, the median value of legitimate transactions sits at $22.00 against the median value of fraudulent transactions at $9.25.

This suggests that fraudulent activity is not limited to high-value transactions.

- The $0–$10 range recorded the highest number of fraudulent transactions with 249 cases.
- The $500–$1,000 range recorded the highest observed fraud rate at 0.42%.
- The $100–$500 range accumulated the largest total fraudulent transaction value at $21,913.81.

These findings demonstrate that evaluating transaction categories solely by fraud rate could potentially overlook other transaction categories with greater aggregate fraudulent transaction value.

Financial institutions may need to consider fraud frequency, fraud rate, and transaction value when determining potential financial exposure and deciding on fraud monitoring priorities.

## Final Model Comparison

| Model | Precision | Recall | F1-score | Fraud Cases Caught | False Alerts | Missed Fraud Value | Estimated Total Cost |
|---|---:|---:|---:|---:|---:|---:|---:|
| Class-Weighted Logistic Regression | 6.10% | **91.84%** | 11.44% | **90 of 98** | 1,386 | **$658.61** | $4,816.61 |
| Unweighted Logistic Regression | 82.67% | 63.27% | 71.68% | 62 of 98 | 13 | $6,283.44 | $6,322.44 |
| Class-Weighted Random Forest | 67.20% | 85.71% | 75.34% | 84 of 98 | 41 | $2,018.55 | **$2,141.55** |
| Unweighted Random Forest | **94.12%** | 81.63% | **87.43%** | 80 of 98 | **5** | $2,194.93 | $2,209.93 |

**Assumptions:** Each false alert costs $3 to investigate, and missed fraudulent transaction values are treated as potential financial losses.

These results demonstrate that the model with the highest recall, precision, or F1-score does not necessarily produce the lowest financial cost. A model should be selected based on its classification performance and the financial consequences of incorrect predictions.

## Financial and Operational Trade-Offs

The break-even analysis demonstrates how changes in false-alert investigation costs can affect model recommendations.

| Investigation Cost per False Alert | Lowest-Cost Model |
|---|---|
| Below approximately $1.01 | Class-Weighted Logistic Regression |
| Between approximately $1.01 and $4.90 | Class-Weighted Random Forest |
| Above approximately $4.90 | Unweighted Random Forest |

These findings demonstrate the need to incorporate operational expenses when evaluating predictive models rather than relying solely on performance metrics.

## Business Recommendations

Based on the hypothetical investigation cost of $3 per false alert, the class-weighted random forest model is recommended. The model provides the lowest estimated total cost while maintaining strong fraud detection performance and minimizing unnecessary investigations.

Its unweighted counterpart represents a valid alternative for financial institutions with limited fraud investigation resources or a greater focus on reducing false alerts. The model reduces false alerts by 87.80% while costing only $68.38 more than the class-weighted model.

Prior to implementing a model, further analysis should include:

- Incorporating actual false-alert investigation costs and fraud recovery rates.
- Evaluating alternative classification thresholds.
- Validating models with additional and more recent transaction data.
- Monitoring models over time as fraudulent transaction patterns change.

## Conclusion

Based on the project's findings, effectively detecting fraudulent transactions must be viewed as both a business decision and a predictive modeling problem.

While predictive models can improve fraud detection, their true value is measured by their ability to minimize operational costs, financial exposure, and disruption to legitimate customers.

By combining exploratory data analysis, classification metrics, financial cost analysis, and break-even analysis, this project establishes a foundation for evaluating predictive models based on the financial and operational priorities of a financial institution.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

## Project Notebook

[View the Complete Credit Card Fraud Analysis](notebooks/credit_card_fraud_analysis.ipynb)
