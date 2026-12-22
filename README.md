# Customer Churn Analysis (Python, SQL, Machine Learning)

## Business problem
A telecom company is losing customers. Who leaves, why, and whom should we contact first?

## Data
IBM sample Telco Customer Churn dataset: 7,043 customers, 21 columns.
Source: github.com/IBM/telco-customer-churn-on-icp4d

## How to run
    pip install -r requirements.txt
    jupyter notebook churn_analysis.ipynb

## Steps
Cleaning, KPIs, SQL analysis (SQLite), charts, logistic regression, at-risk customer list.

## Key findings
- Churn rate 26.5%; those churned customers made up 30.5% of monthly charges ($139,131).
- Month-to-month contracts churn at 42.7%, two-year contracts at 2.8%.
- First-year customers churn at 47.4%.
- Electronic check users churn at 45.3%, fiber optic users at 41.9%.
- Without tech support 41.6%, with it 15.2%.
- Model ROC-AUC 0.842; at a 0.5 threshold it catches 56% of churners.

## Recommendations (test before full rollout)
1. Offer a discount for moving from monthly to yearly contracts.
2. Run a first-year onboarding and check-in program.
3. Trial free tech support for high-risk customers.
4. Encourage automatic payment.

## Limitations
These are associations, not proof of cause. The data is a sample with no dates.
