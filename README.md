# Credit Risk Classification Model

### Problem Statement & Project Impact
**The Problem: Financial Risk and Default Uncertainty**
In the banking industry, determining the creditworthiness of a borrower is a critical challenge. Incorrectly predicting a borrower's ability to repay a loan can lead to significant financial losses for institutions (defaults) or unfair loan denials for qualified individuals. This "credit risk" is often difficult to quantify without analyzing historical financial behavior.

**The Solution: Predictive Credit Scoring**
This project develops a Machine Learning classification solution to address this risk. By leveraging the **credit_scoring_sample.csv** dataset, the model identifies key financial indicators—such as Debt Ratio, Monthly Income, and past due frequencies—that predict the likelihood of a borrower experiencing "Serious Delinquency" within two years. This provides a data-driven tool for more accurate and fair credit scoring.

### Dataset Overview
The dataset contains historical data on borrowers with the following key features:
* **SeriousDlqin2yrs (Target)**: Whether the person experienced 90 days past due delinquency or worse.
* **RevolvingUtilizationOfUnsecuredLines**: Total balance on credit cards divided by the sum of credit limits.
* **Age**: Age of borrower in years.
* **DebtRatio**: Monthly debt payments divided by monthly gross income.
* **MonthlyIncome**: Monthly income of the borrower.
* **NumberOfOpenCreditLinesAndLoans**: Number of open loans (installments) and lines of credit.
  
### Key Insights
* **Delinquency Indicators**: Frequent "30-59 days past due" events are among the strongest predictors of future serious delinquency.
* **Income vs. Debt**: The relationship between Monthly Income and Debt Ratio provides a clear threshold for financial stability.
* **Age Factor**: Analysis shows distinct risk profiles across different age demographics.
