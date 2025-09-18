Lead Scoring with Logistic Regression

This Python script implements a lead scoring model using logistic regression. It predicts the probability of winning a sales lead based on historical lead data and weighted features. Ideal for sales teams, business analysts, and CRM managers who want to prioritize high-potential leads.

---

## ⚙️ What the Script Does

- Loads a historical leads dataset:
  - `historical_leads.csv` — contains past leads with columns like `budget_category`, `purchase_time_category`, `lead_source`, `outcome`

- Maps categorical features to numeric scores using predefined weights:
  - **Budget Category**: `0-10M`, `10-30M`, `30-50M`, `50-200M`, `200M+`, `Other`
  - **Purchase Time Category**: `0-1 month`, `3-9 month`, `9+ month`, `Other`
  - **Lead Source**: `Tender portal`, `Referral Employee`, `Referral External`, `Partner`, `LinkedIn`, `Web`, `Seminar`, `Word of Mouth`, `Ads`, `PR`, `Other`

- Prepares features (`budget_score`, `purchase_score`, `lead_source_score`) and target variable (`outcome` → 0/1)

- Splits data into training and test sets

- Trains a logistic regression model to predict lead outcomes

- Evaluates model performance using:
  - **Accuracy** — percentage of correctly predicted leads
  - **ROC AUC** — model’s ability to distinguish won vs. lost leads

- Calculates adjusted feature weights from the model coefficients

- Scores all leads with predicted probability (`lead_score`) of being won

- Saves the scored leads to a new Excel file:
  - `historical_leads_scored.xlsx`

---

## 📦 Requirements

Make sure the following Python packages are installed:

```bash
pip install pandas scikit-learn openpyxl
