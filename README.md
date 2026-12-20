# Credit Risk and Banking Analysis Using Python

*An exploratory analysis of credit card customers, repayment behaviour and default risk*

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Pandas](https://img.shields.io/badge/Pandas-EDA-150458)
![Domain](https://img.shields.io/badge/Domain-BFSI%20%2F%20Credit%20Risk-green)

## Overview

A bank wants to understand its credit card portfolio: who the customers are, how they repay, and which groups show higher observed default rates. This project analyses 30,000 credit card customers from Taiwan (April to September 2005) using Python, Pandas, Matplotlib and Seaborn.

This is a **historical exploratory data analysis**. It does not build a predictive model, a credit score or an expected-loss estimate.

## Key findings

| Finding | Evidence |
|---|---|
| Overall default rate | **22.12%** (6,636 of 30,000 customers) |
| Repayment delay is the strongest signal | Default rate is 12.81% to 16.78% for customers with no delay recorded (status -2, -1 or 0), **33.95%** after a one-month delay and **69.14%** after a two-month delay |
| Lower credit limits default more | **31.79%** for limits up to NT$50,000, falling to **13.26%** above NT$300,000 |
| Defaulters pay far less | Average September payment NT$3,397 versus NT$6,307 for non-defaulters; 28.44% of defaulters paid nothing in September (14.39% of non-defaulters) |
| A delay flag alone misses many defaults | **48.33%** of all defaults came from customers with no delay recorded |
| Highest observed default-rate segment | 2+ months delay with a limit at or below the median: **69.80%** (2,341 customers) |
| Demographic differences are modest | Men 24.17% versus women 20.78%; high school 25.16% versus graduate school 19.23% |
| Exposure | September bills total NT$1.54 billion (30.58% of total limits). Customers who later defaulted held 20.95% of it. This is billed amount, **not** a loss |

## Business questions answered

- What does the customer base look like (age, sex, education, marital status)?
- How are credit limits distributed, and do defaulters differ?
- How does repayment behaviour over six months relate to default?
- How do bills and payments compare?
- Which customer segments show relatively higher observed default rates?
- What do outstanding bill amounts say about portfolio exposure?

## Dataset

- **Source:** [UCI Machine Learning Repository: Default of Credit Card Clients](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients)
- **Reference:** Yeh, I. C., & Lien, C. H. (2009). *Expert Systems with Applications*, 36(2), 2473-2480.
- **Size:** 30,000 customers, 25 columns, no missing values
- **Amounts:** New Taiwan dollars (NT$)
- **Target:** whether the customer defaulted on the next month's payment

| Column | Meaning |
|---|---|
| `LIMIT_BAL` | Credit limit |
| `SEX`, `EDUCATION`, `MARRIAGE`, `AGE` | Demographics (coded as per the dataset documentation) |
| `PAY_0`, `PAY_2` to `PAY_6` | Repayment status, September back to April 2005 (-1 = paid duly, 1 to 9 = months of delay) |
| `BILL_AMT1` to `BILL_AMT6` | Monthly bill amounts |
| `PAY_AMT1` to `PAY_AMT6` | Monthly payment amounts |
| `default payment next month` | 1 = default, 0 = no default |

## Notebook structure

| Section | Content |
|---|---|
| 1 | Project overview and business problem |
| 2 | Import libraries |
| 3 | Load banking dataset |
| 4 | Initial dataset inspection |
| 5 | Pandas Series practice |
| 6 | Data cleaning |
| 7 | Customer demographic analysis |
| 8 | Credit limit analysis |
| 9 | Repayment behaviour analysis |
| 10 | Default analysis |
| 11 | Customer risk segmentation (descriptive) |
| 12 | Financial exposure analysis |
| 13 | Matplotlib visualizations |
| 14 | Seaborn visualizations |
| 15 | Business insights and recommendations |

## Data cleaning decisions

- **Missing values:** none found.
- **Duplicates:** no exact duplicates. 35 records match another record on every column except `ID`; 60 of those 70 rows are inactive accounts with zero bills, so they were kept.
- **Negative bill amounts:** 590 to 688 customers per month. Most likely credit balances after overpayment, so they were kept.
- **Undocumented codes:** repayment codes -2 and 0, `EDUCATION` codes 0, 5 and 6, and `MARRIAGE` code 0 are not described in the dataset documentation. They are reported as they appear and no meaning is assumed.
- **Renaming:** `PAY_0` became `PAY_1` and `default payment next month` became `DEFAULT_NEXT_MONTH`.
- The original DataFrame is preserved. All changes are applied to a copy (`df_clean`).

## Skills demonstrated

- **Pandas:** Series and DataFrame operations, `groupby()`, `agg()`, `merge()`, `pd.crosstab()`, `pd.cut()`, `loc`, `iloc`
- **Visualization:** Matplotlib and Seaborn (bar, histogram, scatter, box plot, line, count plot, heatmap)
- **Data quality:** missing-value, duplicate, range and category checks, with documented decisions
- **BFSI domain:** default rate, utilisation, delinquency, exposure versus loss, portfolio segmentation

## How to run

**Local**

```bash
git clone <your-repository-url>
cd <repository-folder>
pip install pandas numpy matplotlib seaborn openpyxl jupyter
jupyter notebook Credit_Risk_and_Banking_Analysis.ipynb
```

Keep `credit_card_default_data.xlsx` in the same folder as the notebook.

**Google Colab**

Upload the notebook, run it, and upload `credit_card_default_data.xlsx` when prompted.

## Repository contents

```
.
├── Credit_Risk_and_Banking_Analysis.ipynb   # executed notebook with outputs
├── credit_card_default_data.xlsx            # dataset (Excel copy of the UCI file)
├── README.md
```

## Limitations

- Six months of data from 2005 for one set of customers in Taiwan; patterns may differ in other periods and markets.
- Descriptive only. Observed default rates describe historical groups and do not predict individual behaviour. Correlation does not prove cause.
- Some segments are small (for example age 60 and above, education "Others"), so their rates are uncertain.
- Bill amounts are exposure, not loss. The data has no information on interest, fees, recoveries or write-offs.
- The link between payments and specific bills is an approximation.
- The exact definition of default used by the bank is not given.
- Segments in Section 11 are descriptive groupings, not credit ratings.

## Possible next steps

- Add a second analysis with predictive modelling as a separate project, with proper validation.
- Test how stable the segment default rates are across different time periods, if more data is available.
- Build a dashboard (Power BI or Tableau) from the segment tables.

## Author

*Athiban Thangarasu* | *https://github.com/athiban1515* | *athiban1515@gmail.com*

## Data licence

The dataset is provided by the UCI Machine Learning Repository. Refer to the UCI page for its terms of use.
