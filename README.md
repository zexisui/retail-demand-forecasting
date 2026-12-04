
# Retail Demand Forecasting & Inventory Optimization

**From Predictive Analytics to Business Decisions**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

---

## 📊 Project Highlights

| Forecast Accuracy | Forecast Error | Business Impact |
| :---: | :---: | :---: |
| **17.79%** | **27.93%** | **30.55%** |
| Lower MAE | Lower RMSE | Lower Simulated Inventory Cost |

Forecasting improvements are measured against the Seasonal Naive baseline. Inventory cost reduction compares LSTM with newsvendor stocking against Seasonal Naive with point stocking.

## 🎯 Business Objective

Retailers face a fundamental trade-off between product availability and excess inventory. Underestimating demand can result in stockouts and lost sales, while overestimating demand can increase inventory costs and waste.

This project investigates how deep learning-based demand forecasting can be integrated with cost-sensitive inventory policies to support better operational decisions.

## 📁 Dataset

The project uses the [M5 Forecasting – Accuracy Dataset](https://www.kaggle.com/competitions/m5-forecasting-accuracy/data).

| Data Scope | Description |
|---|---|
| Retailer | Walmart |
| Store | CA_1 |
| Product Category | FOODS |
| Selected Products | 50 |
| Historical Period | 1,941 days |
| Product-Day Observations | 97,050 |
| Input Features | 58 |
| Test Observations | 14,600 |

The selected products represent low-, medium-, and high-volume sales groups.

## ⚙️ Analytical Framework

```mermaid
flowchart TD
    A[Walmart M5 Dataset] --> B[Data Processing and Feature Engineering]
    B --> C[Predictive Analytics]
    C --> D[Seasonal Naive]
    C --> E[MLP]
    C --> F[LSTM]
    D --> G[Model Evaluation and Selection]
    E --> G
    F --> G
    G --> H[Newsvendor Inventory Simulation]
    H --> I[Cost and Sensitivity Analysis]
    I --> J[Business Decision Support]
```

### Model Development

- Exploratory data analysis and feature engineering
- Chronological training, validation and test splits
- Benchmarking Seasonal Naive, MLP and LSTM models
- Lookback window and hidden-size experiments
- Validation-based model selection
- Out-of-sample forecasting evaluation

### Selected LSTM Architecture

| Hyperparameter | Configuration |
|---|---|
| Lookback Window | 7 days |
| Input Features | 58 |
| Hidden Units | 32 |
| Recurrent Layers | 1 |
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Batch Size | 256 |
| Epochs | 15 |
| Loss Function | MSE |

## 📈 Forecasting Performance

| Model | Test MAE | Test RMSE |
|---|---:|---:|
| Seasonal Naive | 1.5963 | 3.8947 |
| MLP | 1.3676 | 2.8956 |
| **LSTM** | **1.3124** | **2.8071** |

![Model Performance](./model_performance.png)

The selected LSTM outperformed both benchmarks on the held-out test period, achieving a 17.79% reduction in MAE and a 27.93% reduction in RMSE relative to Seasonal Naive.

### Actual vs. Predicted Sales

![Demand Forecast](./demand_forecast.png)

The LSTM captures general sales patterns across different product groups but tends to smooth sudden demand peaks.

## 💡 From Forecasting to Inventory Decisions

A newsvendor-style inventory simulation translates sales forecasts into stocking decisions by accounting for asymmetric shortage and excess inventory costs.

### Base Scenario

| Parameter | Value |
|---|---:|
| Underage Cost | 5 |
| Overage Cost | 1 |
| Critical Ratio | 83.33% |

### Simulated Inventory Cost

| Forecasting Model | Point Stocking | Newsvendor |
|---|---:|---:|
| Seasonal Naive | 69,662 | 57,962 |
| MLP | 56,777 | 50,757 |
| LSTM | 56,410 | **48,383** |

![Inventory Cost](./inventory_cost.png)

### Business Impact

- **30.55% lower simulated inventory cost** compared with Seasonal Naive point stocking.
- **14.23% lower simulated inventory cost** compared with LSTM point stocking.
- **Stockout rate reduced from 25.94% to 8.60%** when applying the newsvendor policy to LSTM forecasts.

### Cost Sensitivity Analysis

![Cost Sensitivity](./cost_sensitivity.png)

The preferred inventory policy depends on the relative costs of shortages and excess inventory.

Cost-sensitive stocking becomes particularly valuable when shortages are substantially more expensive than excess inventory.

## 🔍 Key Business Takeaways

- **Forecasting Accuracy:** Better forecasting accuracy can support better inventory decisions.
- **Uncertainty Management:** Forecast uncertainty matters when shortage and excess costs are asymmetric.
- **Cost Optimization:** Inventory policies should reflect the underlying business cost structure.
- **Decision Analytics:** Predictive analytics creates business value when integrated with decision-making.

## Limitations

- The analysis focuses on one store and 50 selected products.
- Observed sales are used as a proxy for demand.
- The inventory simulation assumes immediate availability, no inventory carryover and simplified cost structures.
- Reported cost reductions are simulated outcomes, not realized savings at Walmart.

## 🚀 Getting Started

### 1. Download the Dataset

Download the original dataset from [Kaggle – M5 Forecasting Accuracy](https://www.kaggle.com/competitions/m5-forecasting-accuracy/data).

Place the following files in a local `data/` directory:

- `calendar.csv`
- `sales_train_evaluation.csv`
- `sell_prices.csv`

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Notebook

Open `retail_demand_forecasting.ipynb` in Jupyter Notebook and run the analysis.

## 📂 Repository Structure

```text
retail-demand-forecasting/
├── README.md
├── retail_demand_forecasting.ipynb
├── requirements.txt
├── .gitignore
├── model_performance.png
├── demand_forecast.png
├── inventory_cost.png
├── cost_sensitivity.png
└── data/                     # Download separately
```

---

**Individual Analytics Project**

Master of Management in Analytics  
Desautels Faculty of Management, McGill University

