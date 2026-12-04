
# Retail Demand Forecasting & Inventory Optimization

An applied analytics project integrating deep learning-based sales forecasting with cost-sensitive inventory decisions using Walmart M5 sales data.

## Business Problem

Retailers face a trade-off between stockouts and excess inventory. This project investigates how improved demand forecasting, combined with inventory decision rules, can reduce simulated inventory costs.

## Dataset

- M5 Forecasting – Accuracy dataset
- 50 food products from Walmart store CA_1
- 1,941 days of historical sales
- Sales, selling prices, calendar events and product-level features
- Chronological training, validation and test splits

## Methodology

1. Exploratory data analysis and feature engineering
2. Benchmarking Seasonal Naive, MLP and LSTM models
3. Hyperparameter tuning and model selection
4. Out-of-sample forecasting evaluation
5. Newsvendor-based inventory simulation
6. Inventory cost sensitivity analysis

## Key Results

### Forecasting Performance

| Model | Test MAE | Test RMSE |
|---|---:|---:|
| Seasonal Naive | 1.5963 | 3.8947 |
| MLP | 1.3676 | 2.8956 |
| **LSTM** | **1.3124** | **2.8071** |

Compared with the Seasonal Naive baseline, the selected LSTM achieved:

- **17.79% reduction in MAE**
- **27.93% reduction in RMSE**

### Inventory Decision Performance

Under a simulated shortage-to-excess cost ratio of 5:1:

- **30.55% lower inventory cost** using LSTM with the newsvendor policy compared with Seasonal Naive point stocking.
- **14.23% lower inventory cost** compared with LSTM point stocking.
- Stockout rate decreased from **25.94% to 8.60%** when applying the newsvendor policy to LSTM forecasts.

## Business Implications

Forecasting accuracy alone does not guarantee better business outcomes. Integrating predictive models with cost-sensitive decision rules can improve inventory allocation and balance the trade-off between product availability and excess stock.

The reported cost reductions are simulation-based, not realized savings at Walmart.

## Technical Stack

- Python
- PyTorch
- Pandas & NumPy
- Scikit-learn
- Matplotlib

## Project Files

- `retail_demand_forecasting.ipynb` — Complete analysis and modeling workflow
- `report.pdf` — Detailed methodology, results and limitations
- `requirements.txt` — Python dependencies

## Reproducibility

Download the original dataset from [Kaggle – M5 Forecasting Accuracy](https://www.kaggle.com/competitions/m5-forecasting-accuracy/data).

Place the following files in a local `data/` directory:

- `calendar.csv`
- `sales_train_evaluation.csv`
- `sell_prices.csv`

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Open and run `retail_demand_forecasting.ipynb` in Jupyter Notebook.

## Limitations

The analysis focuses on one store and 50 products. Observed sales are used as a proxy for demand, and the inventory simulation assumes immediate availability, no inventory carryover and simplified shortage and excess costs.

## Project Background

Individual deep learning project completed as part of the Master of Management in Analytics program at McGill University.
