# Eniac | Discount strategy

WBS Coding School · Data Science & AI · Group case study

**Should Eniac continue broad discounts?** Test targeted offers first. Most retained lines sold below catalogue price, but seasonal demand and product mix make it difficult to isolate the effect of discounts.

[Explore the notebook and four charts](analysis.ipynb)

## Results
The input contained 226,909 order records. Of these, 46,605 were completed. The filtered analysis covers 46,105 distinct orders and €15.44 million in retained merchandise lines. This figure excludes discarded lines and is not the sum of all customer payments.

- 5,746 of 5,937 distinct products in the sample sold below their reference price at least once.
- 93.1% of retained lines met the notebook’s discount rule (difference over €0.01).
- A catalogue snapshot may differ from the price at checkout. These are estimated discounts.

## Method and limits
The notebook normalises malformed prices, removes duplicates, keeps the lowest listed price for repeated SKUs, and matches lines to completed orders. It accepts a gap up to €50 between reported payments and matched line totals. The final filter retains positive prices and percentage gaps between −50% and 95%. These choices affect coverage. Product categories use keyword rules.

The original team presentation used different totals. This AI-assisted portfolio revision reports only results reproduced from the supplied course notebook and CSV files. Paths and outputs were cleaned, and the conclusion was revised to distinguish association from causation.

## Reproduce
Use Python 3.12 and run `python -m pip install -r requirements.txt`. Place the authorised files `orders.csv`, `orderlines.csv`, `products.csv` and `brands.csv` in a local `data/` folder beside the notebook. Open it in Jupyter and run all cells. Raw course files are excluded.
