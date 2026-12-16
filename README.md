# Inventory Analysis and Safety Stock Modeling

## Project overview

This repository combines the work from OM 620 Assignments 1 and 2. The assignments were completed as a group. I organized the work into one notebook to explain the steps we followed and what I learned from the project.

We worked with 799,037 inventory transaction records. First, we cleaned the data and reviewed the SKUs, manufacturing sites, divisions, quantities, and sales values. Next, we filtered the data for make-to-stock (MTS) items and calculated safety stock at the 75%, 90%, and 95% service levels.

At the 95% service level, SKU `E46FB532` had the largest calculated safety stock at 365.25 units. The average across the 486 MTS SKUs was 119.85 units. The optional empirical-quantile calculation gave a lower average of 112.02 units.

[View the combined notebook](notebooks/om620_assignments.ipynb)

## Business question

MTS items are produced or purchased before the customer places an order. A company needs enough inventory to respond to changes in demand and lead time, but holding too much inventory also adds cost.

The main question for this project was:

> How much safety stock should be held for each MTS SKU based on historical order quantities and average lead time?

## Data used

The course provided two files:

- `transaction_data.csv` contains the inventory transactions.
- `meta_data.csv` explains the columns in the transaction data.

The transaction data includes SKU number, inventory type, stocking type, lead time, unit price, manufacturing site, division code, transaction date, and order quantity.

## Steps followed

1. Loaded the transaction and metadata files.
2. Renamed inconsistent columns.
3. Checked lead time, order quantity, and unit price for unusual values.
4. Applied the revised cleaning decisions used in Assignment 2.
5. Filled missing categorical values with `unknown`.
6. Created a country column from the manufacturing-site prefix.
7. Reviewed unique SKUs, sites, divisions, quantities, and sales values.
8. Filtered for known MTS SKUs.
9. Grouped the transactions by SKU.
10. Calculated the required quantity statistics and average lead time.
11. Calculated safety stock for three service levels.
12. Compared the normal-distribution result with the optional empirical-quantile result.

## Cleaning decisions

| Data issue | Number found | Decision used in Assignment 2 |
|---|---:|---|
| Lead time greater than 28 days | 10 | Divide the values from 2100–2800 by 100 |
| Negative order quantity | 40,853 | Convert to the absolute value |
| Negative unit price | 10 | Convert to the absolute value |
| Missing categorical values | Several columns | Fill with `unknown` |

In Assignment 1, rows with missing values were removed. Based on the feedback carried into Assignment 2, we kept more records by filling missing categorical values with `unknown`. We did not create replacement values for the numerical columns.

## SKU-level transformation

The transactions were filtered for known MTS SKUs and then grouped by `sku_number`. For each SKU, we calculated:

- minimum order quantity;
- maximum order quantity;
- average order quantity;
- median order quantity;
- variance of order quantity;
- standard deviation of order quantity; and
- average lead time.

The main grouping code was:

```python
sku_transformed_dataset = filtered_transaction_data_clean.groupby(
    "sku_number"
).agg(
    min_quantity=("order_quantity", "min"),
    max_quantity=("order_quantity", "max"),
    avg_quantity=("order_quantity", "mean"),
    median_quantity=("order_quantity", "median"),
    var_quantity=("order_quantity", "var"),
    std_quantity=("order_quantity", "std"),
    avg_lead_time=("lead_time", "mean")
).reset_index()
```

This is the split-apply-combine process discussed in class: split the data by SKU, apply the summary functions, and combine the results into one row for each SKU.

## Safety-stock calculation

Assignment 2 used this formula:

$$Safety\ Stock = z \times \sigma_D \times \sqrt{L}$$

where:

- $z$ is the service-level z-score;
- $\sigma_D$ is the standard deviation of order quantity; and
- $L$ is the average lead time.

We used z-scores of 0.6745, 1.2816, and 1.6449 for the 75%, 90%, and 95% service levels.

## Results at the 95% service level

### Five largest safety-stock values

| Rank | SKU | Safety stock |
|---:|---|---:|
| 1 | `E46FB532` | 365.25 |
| 2 | `C43531C9` | 361.46 |
| 3 | `59B67B69` | 360.22 |
| 4 | `86BD96E4` | 353.60 |
| 5 | `9DA377F4` | 348.11 |

### Five smallest safety-stock values

| Rank | SKU | Safety stock |
|---:|---|---:|
| 1 | `5971C01E` | 32.10 |
| 2 | `8A1798B9` | 32.39 |
| 3 | `4A6D52B8` | 32.45 |
| 4 | `01061156` | 32.78 |
| 5 | `B3F56820` | 32.91 |

The average 95% safety stock was 119.85 units.

## Optional empirical-quantile comparison

The normal formula assumes demand is normally distributed. For the Assignment 2 side quest, we also used the historical 95th percentile of each SKU's order quantities.

| Result | Normal method | Empirical method |
|---|---:|---:|
| Average safety stock | 119.85 | 112.02 |
| Largest safety stock | `E46FB532`: 365.25 | `E46FB532`: 301.54 |
| Smallest safety stock | `5971C01E`: 32.10 | `4A6D52B8`: 30.27 |

The empirical average was 7.82 units, or about 6.5%, lower than the normal-method average. This comparison showed me that the demand assumption can change the recommended safety stock.

### Visual comparison

![Bar chart comparing average safety stock at the 95% service level. The normal formula produced 119.85 units and the empirical quantile produced 112.02 units.](plots/om620_average_safety_stock_95.png)

*Figure 1. The empirical method produced a lower average safety-stock estimate than the normal formula, showing that the demand assumption can affect the recommendation.*

## What I learned

This project helped me connect the separate data-cleaning and data-transformation steps to a business calculation. I learned that the final formula is only one part of the analysis. The results also depend on how missing values, negative values, and unusual lead times are handled.

I also practiced filtering rows, creating a new column, grouping by SKU, applying several summary functions, sorting results, and explaining the assumptions behind the calculation.

## Repository structure

```text
OM-620/
├── data/
│   ├── meta_data.csv
│   └── transaction_data.csv
├── notebooks/
│   └── om620_assignments.ipynb
├── plots/
│   └── om620_average_safety_stock_95.png
├── LICENSE
└── README.md
```

## How to run the notebook

1. Clone or download this repository.
2. Open the repository folder in VS Code.
3. Open `notebooks/om620_assignments.ipynb`.
4. Select a Python environment with pandas, NumPy, and SciPy.
5. Run the notebook from the first cell to the last cell.

The notebook uses relative paths, so the `data` and `notebooks` folders should remain in the same locations.

## Limitations

- The normal method assumes normally distributed demand.
- The lead-time and negative-value corrections are based on the cleaning decisions used in Assignment 2, not verification from the original data source.
- Historical transactions may not represent future demand or supply problems.
- The calculated values would need business review before being used for an inventory decision.

## References

- [pandas `Series.str.startswith`](https://pandas.pydata.org/docs/reference/api/pandas.Series.str.startswith.html)
- [pandas `DataFrame.sort_values`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.sort_values.html)
- [Databricks: Safety Stock Analysis](https://www.databricks.com/blog/2020/04/22/how-a-fresh-approach-to-safety-stock-analysis-can-optimize-inventory.html)
- [SciPy `mquantiles`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.mstats.mquantiles.html)

## AI assistance disclosure

I used ChatGPT to organize the Markdown for this portfolio. The dataset, cleaning decisions, code, and calculations are from our Assignments 1 and 2.
