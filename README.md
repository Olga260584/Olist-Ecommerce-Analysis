
# Olist E-Commerce Data Analysis

## Project Overview

This project analyzes the performance of Olist, a Brazilian e-commerce marketplace, focusing on sales, customer behavior, retention, delivery efficiency, and customer satisfaction.

The main objective is to identify business opportunities, operational challenges, and provide data-driven recommendations.

## Dataset

**Source:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

- Approximately 100,000 orders
- 9 interconnected datasets
- Period: 2016–2018
- Market: Brazil

The dataset includes information about customers, orders, products, sellers, payments, reviews, geolocation, and product categories.

## Tools & Technologies

- **Python:** Pandas, NumPy, Matplotlib, Seaborn, SciPy
- **Google Colab:** Data analysis and visualization
- **SQL / Google BigQuery:** Planned
- **Tableau:** Planned
- **GitHub:** Project documentation and version control

## Data Preparation

- Exploratory data analysis (EDA)
- Missing values and duplicate analysis
- Data type conversion
- Data cleaning and transformation
- Dataset integration
- Feature engineering
- KPI calculation

## Business Questions

- How do sales and orders change over time?
- Which product categories generate the highest sales?
- Which Brazilian states contribute the most to sales?
- What are the most popular payment methods?
- What percentage of customers make repeat purchases?
- How does customer retention change across monthly cohorts?
- How efficient is the delivery process?
- How are delivery delays associated with customer satisfaction?
- Which states have the highest late delivery rates?
- Which sellers are associated with the highest late delivery rates?

## Key Findings

| Metric | Result |
|---|---:|
| Unique customers with delivered orders | 93,358 |
| Repeat customers | 2,801 |
| Repeat customer rate | 3.00% |
| One-time customer rate | 97.00% |
| Average delivery time | 12.56 days |
| Median delivery time | 10.22 days |
| On-time delivery rate | 93.23% |
| Late delivery rate | 6.77% |
| Average review score — on-time orders | 4.29 / 5 |
| Average review score — late orders | 2.27 / 5 |

### Sales Performance

São Paulo is the leading state, generating approximately R$5.07 million in sales and accounting for 38.33% of total analyzed sales.

### Payment Preferences

Credit cards are the most frequently used payment method, representing 74.03% of analyzed payment records, followed by Boleto at 19.05%.

### Customer Retention

Only 3% of customers made repeat purchases during the observed period. Cohort analysis also indicates low monthly customer retention.

### Delivery Performance

Late orders took an average of 33.95 days to arrive, compared with 11 days for on-time orders.

Alagoas recorded the highest late delivery rate at 21.41%, compared with the overall rate of 6.77%.

### Customer Satisfaction

Delivery delays are strongly associated with lower customer ratings.

- Positive reviews for on-time orders: 82.64%
- Positive reviews for late orders: 26.74%
- Negative reviews for on-time orders: 9.23%
- Negative reviews for late orders: 62.36%

## Statistical Hypothesis Testing

An independent-samples t-test was conducted to evaluate the difference in average review scores between on-time and late orders.

- Null hypothesis: Average review scores are equal.
- Alternative hypothesis: Average review scores are different.
- Significance level: 0.05
- Mean difference: 2.0188 points
- T-statistic: 100.7444
- P-value: < 0.001

**Result:** The null hypothesis was rejected. The difference in average review scores is statistically significant.

## Business Recommendations

1. Improve logistics performance in regions with high late delivery rates.
2. Monitor seller-level delivery performance and investigate recurring delays.
3. Develop customer loyalty and repeat purchase strategies.
4. Introduce proactive communication about potential delivery delays.
5. Prioritize high-performing product categories and regional markets.
6. Maintain convenient payment options for customers.

## Limitations

- Historical data may not reflect current market conditions.
- Customer retention is limited to the available observation period.
- Seller-level delivery delays may also depend on logistics providers and other external factors.
- Statistical associations do not establish causality.
- Sales figures do not represent net profit.

## Project Structure

    Olist-Ecommerce-Analysis/
    ├── notebooks/
    │   └── Olist_Ecommerce_Analysis.ipynb
    └── README.md

## Project Files

- [Python Data Analysis Notebook](notebooks/Olist_Ecommerce_Analysis.ipynb)
- [Interactive Tableau Dashboard](https://public.tableau.com/app/profile/olga.borieish/viz/OlistE-CommerceAnalytics_17973621930640/Dashboard1)

## Project Status

- [x] Data exploration and cleaning
- [x] Python data analysis
- [x] Data visualization
- [x] Customer cohort analysis
- [x] Statistical hypothesis testing
- [x] Business conclusions and recommendations
- [x] SQL analysis in DuckDB
- [x] Interactive Tableau dashboard

## Author

Borieish Olga

Data Analytics Portfolio Project
