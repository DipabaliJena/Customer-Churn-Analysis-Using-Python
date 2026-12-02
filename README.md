# Customer Churn Analysis Using Python

Predicts customer churn and identifies key retention drivers using exploratory data analysis (EDA)  in Python.

## Key Findings
- **Top Churn Drivers:** Month-to-month contracts, higher monthly charges, and lower tenure correlate strongly with churn.
- **Model Performance:** Tuned **XGBoost / Random Forest** achieved **0.84 ROC-AUC** and **0.76 Recall** on the churn class (optimized for catching at-risk customers).
- **Business Takeaway:** Targeting long-term contract upgrades or onboarding check-ins for early-tenure customers offers high retention ROI.

## Dataset
- **Source:** Telco_Customer_Churn.csv
- **Size:** ~7,043 rows × 21 features
- **Target:** `Churn` (`Yes` / `No`)
-
## Project Structure
Customer-Churn-Analysis-Using-Python/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   ├── 01_eda.ipynb
├── reports/figures/
