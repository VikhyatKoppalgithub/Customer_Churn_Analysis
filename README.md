# Churn Analysis and Customer Intelligence

An end-to-end churn analysis of an OTT subscription business using Python and SQL. The project pulls customer, subscription and support data from a SQLite database, cleans and engineers features with pandas, and turns the results into churn, revenue and risk insights.

## Business problem

In a crowded streaming market, keeping subscribers matters more than acquiring them. The goal is to find **who** churns, **why** they leave, and **when** they enter the danger zone, so the business can act before it loses them.

## Tech stack

- **Python:** pandas, numpy, matplotlib, seaborn, scikit-learn
- **SQL:** SQLite, queried from Python with `sqlite3`
- **Excel:** raw source data

## Data

The `customer_churn` database has three tables, joined on `customerid`:

| Table | Contents |
|---|---|
| `db_customer` | name, country, state, gender, date of birth, interests, pincode |
| `db_subscription` | start date, subscription and plan type, contract type, renewal and cancellation dates, cancellation reason, monthly charges, CLTV, churn score |
| `db_support` | complaint date, escalations, CSAT score, comments |

## Approach

1. Load the Excel data into SQLite, then query it into pandas
2. Clean the data: data types, renamed columns, missing values, quality checks
3. Engineer features: tenure, churn flag, customer age, calculated metrics
4. Run exploratory analysis with group-bys and pivot tables
5. Visualise the results with matplotlib and seaborn
6. Turn the findings into insights and action items
7. Build a churn prediction model (see below)

## Key metrics

Churn rate, retention rate, churn by plan type and by state, ARPU, average tenure, revenue at risk (churn score > 70), escalation rate, complaints per customer, and churn rate for customers with escalations.

## Key insights

- **Churn rate is 28.6%** (retention 71.4%).
- **Monthly-contract customers churn at 55.6%**, against 8.3% for annual contracts, which is 6.7 times higher.
- Most churn comes from the Basic plan, so the impact on revenue is limited.
- Churn peaked in **September 2024**, and **Karnataka** is the most affected state.
- Average tenure is 1,451 days, and ARPU is Rs 18.8.
- Churn costs about **18% of revenue** and Rs 2,047 in lost CLTV.

## Churn prediction model

The notebook's section 5 adds a logistic regression model that predicts churn from information known before a customer cancels.

- **Avoiding leakage:** columns that reveal the outcome are excluded, namely cancellation date and reason, tenure measured to cancellation, and CLTV. The existing `churn_score` is used as a benchmark rather than a feature.
- **Validation:** leave-one-out cross-validation, because the dataset has only 21 customers.
- **Results:** ROC AUC of 1.0, with all 6 churners caught and 1 false alarm. Without complaint data, plan, contract and sign-up details alone still reach an AUC of 0.84.
- **Main drivers:** complaint history and escalations (every churner complained 0 to 39 days before cancelling), monthly contracts and referral sign-ups.
- **Use:** active customers are ranked by predicted churn probability, so the retention team knows whom to contact first.

With this little data the scores are optimistic. Treat the model as a demonstration of the method until it is validated on a larger dataset.

## Recommendations

- Find out what happened in Karnataka in September, such as price changes, complaints or technical issues.
- Check whether Basic plan pricing changed recently.
- Watch competitor activity in the regions where customers are leaving.
- Give priority to high and medium churn-risk customers by LTV, and contact them early by email, SMS or phone.
- Encourage customers to move from monthly to annual contracts.
- Send every new complaint, especially escalated ones, to a retention workflow within two weeks.

## Repository contents

| File | Description |
|---|---|
| `churn_analysis.ipynb` | Full analysis notebook |
| `customer_churn.db` | SQLite database |
| `customer_churn_data_raw.xlsx` | Raw source data |

## Run it

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
jupyter notebook churn_analysis.ipynb
```

If `customer_churn.db` won't load, the first code cell in the notebook rebuilds it from the Excel file.

## Credits

Adapted from a data analytics tutorial project, used with the original author's permission.

Maintained by **Vikhyat Koppal**.
