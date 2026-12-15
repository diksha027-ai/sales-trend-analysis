# E-commerce Sales Trend Analysis

A beginner-friendly notebook that studies monthly sales, category revenue, customer spending and a simple inactivity view, then suggests three actions for a business reader.

## Data note

This project uses **GENERATED, SIMULATED data** (seed 42), not real customer data. Dates and order amounts are random. Currency is assumed to be US dollars ($), and differences between months may partly be chance.

## Business questions

1. Which months earn the most, and how is revenue trending?
2. Which categories earn the most?
3. Who are our best customers, and does the 80/20 idea hold?
4. What should we do next?

## Key findings

- Total revenue was $2,404,233.29. February led at $232,027.20; August was lowest at $179,783.75. January-to-February growth was 20.0%, followed by a 19.0% July-to-August decline.
- Fashion led category revenue with $853,984.93 (35.5%); Electronics followed with $722,645.53 (30.1%).
- Top 10% of customers produced 18.9% of revenue and top 20% produced 33.9%; 190 customers (63.3%) were needed to reach 80%, so the usual 80/20 pattern did not hold.
- Under the assumed 90-day rule, 52 customers (17.3%) were inactive and contributed 13.0% of revenue; 2 were also top-10% spenders.

## Recommendations

1. Prioritize Fashion: it generated $853,984.93 (35.5% of revenue); review its inventory and campaign coverage before allocating the next promotion.
2. Create a retention test for the top 10% (30 customers), who generated 18.9% of revenue; track repeat orders and spend against a holdout group.
3. Run a re-engagement test for the 52 inactive customers (17.3% of customers); they represent 13.0% of revenue, including 2 top-10% spenders.

## Tools used

Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook and nbconvert.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook sales_trend_analysis.ipynb
```

## Files

- `sales_trend_analysis.ipynb` â€” analysis and explanations
- `sales_trend_analysis.html` â€” executed notebook export
- `business_brief.md` â€” one-page business summary
- `charts/` â€” saved chart images
- `requirements.txt` â€” Python packages
- `.gitignore` â€” ignored local files
- `README.md` â€” project guide

