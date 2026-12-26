# Online Retail Customer Analytics

RFM segmentation and churn prediction on two years of UK online retail transactions.

## Business question
Who are the retailer's best customers, who is likely to leave, and what should the business do about each group?

## Data
[Online Retail II](https://archive.ics.uci.edu/ml/datasets/online+retail+II) from the UCI Machine Learning Repository: 1,067,371 transactions from December 2009 to December 2011 for a UK-based gift-ware retailer. The data file is not included in this repository because of its size. Download it from the link above and place it next to the notebook.

## Method
1. **Cleaning:** removed duplicates, cancellations, zero or negative prices and quantities, and non-product rows (postage, manual entries, bank charges, adjustments and test items). Rows without a Customer ID were kept for revenue analysis but excluded from customer analysis.
2. **Exploration:** revenue by month, country and product.
3. **RFM segmentation:** calculated Recency, Frequency and Monetary values for 5,853 customers, scored each from 1 to 5, and grouped customers into five segments (champion, loyal, potential, at risk, lost). The score cut-offs are my own choice.
4. **Churn prediction:** a customer counts as churned if they bought before 9 September 2011 and did not buy in the last three months of the data. Features were calculated only from data before the cutoff to avoid data leakage. Model: logistic regression, trained on 80% of the customers and tested on 20%.

## Key findings

### Customer segments
![Segments](Visualisations/segments.png)

- Champions are 22% of customers but 72% of revenue.
- Champions and Loyal customers together are 45% of customers and about 90% of revenue.
- At Risk and Lost customers together are 30% of customers but only about 3% of revenue.

### Sales patterns
![Monthly revenue](Visualisations/monthly_revenue.png)

- Revenue peaks in the autumn of both years, ahead of Christmas. December 2011 is incomplete in the data.
- The UK accounts for about 83.7% of revenue. Ireland, the Netherlands, Germany and France are the main export markets (the country chart below excludes the UK).

![Country share](Visualisations/country_share .png)

- The top product is the Regency Cakestand 3 Tier, followed by the White Hanging Heart T-Light Holder.

![Top products](Visualisations/top_products.png)

### Churn model
- Of 5,253 customers who bought before the cutoff, 56% did not buy again in the following three months.
- The model reached 73.1% accuracy on the test set, against a 56.3% baseline for always guessing "churned".
- It caught 80% of the customers who really left (recall), and 74% of the customers it flagged did leave (precision).
- Customers who have not bought recently are more likely to leave, and every extra past order lowers the risk. Total spend added very little once frequency was included.

### Priority customer lists
Combining spend with churn probability gives lists of valuable customers to contact first:

| Rule | Customers flagged | Really churned |
|---|---|---|
| Spent over 1,000 and churn probability above 60% | 84 | 62 (74%) |
| Spent over 2,000 and churn probability above 70% | 11 | 10 (91%) |

The second list is very small, so treat its hit rate with caution. Both lists are in the `outputs/` folder.

## Recommendations
- Reward Champions with low-cost recognition, such as early access to new stock, to keep them loyal.
- Contact high-value customers with a high churn probability first.
- Test a cheap win-back email on At Risk customers and measure whether they return before spending more.
- Plan stock and marketing ahead of the autumn peak.
- The business depends heavily on the UK, so growing the European markets would reduce that risk.

## Limitations
- Cancelled orders were removed but not matched to the original sales they cancelled, so some customers' spending may be overstated.
- Churn is defined as no purchase in the last three months of the data. Customers who buy only once or twice a year may be wrongly labelled as churned.
- The model uses only three features (Recency, Frequency, Monetary) and a single train/test split.
- The priority lists come from the test set only, which is 20% of the customers.

## Repository structure
- `notebooks/`: the analysis notebook
- `visualisations/`: charts used in this README
- `outputs/`: priority customer lists (CSV)

## Tools
Python, pandas, matplotlib, scikit-learn, Jupyter
